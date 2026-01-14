# Data Boundaries & PHI Isolation

How to architect systems with strict data isolation requirements using bounded contexts, schema separation, and PostgreSQL Row-Level Security (RLS).

Based on production healthcare EHR system managing HIPAA-compliant PHI data.

---

## The Problem

**Mixed sensitivity data:**
- PHI (Protected Health Information): Patient names, DOB, SSN, medical records
- PII (Personally Identifiable Information): Email, phone, address
- Operational data: Appointments, billing, analytics
- Public data: Procedure codes, drug catalogs

**Requirements:**
- PHI must be isolated and access-controlled
- Audit trail for all PHI access
- No accidental PHI leakage across contexts
- Developers can't accidentally expose PHI

**Traditional approach (single database, all mixed):**
```
patients table
├── id
├── name              ← PHI
├── ssn               ← PHI
├── dob               ← PHI
├── email             ← PII
├── appointment_count ← Operational
└── created_at

❌ Problem: PHI mixed with operational data
❌ Problem: Easy to accidentally SELECT PHI
❌ Problem: Hard to audit PHI access
```

---

## The Pattern: Schema-Level Isolation

Separate data by sensitivity level using PostgreSQL schemas (namespaces).

### Architecture

```
PostgreSQL Database
├── identity schema (PHI isolated here)
│   └── patient_phi (RLS enabled)
│       ├── patient_id
│       ├── name
│       ├── ssn
│       ├── dob
│       └── medical_record_number
│
├── clinical schema (operational data)
│   └── encounters
│       ├── encounter_id
│       ├── patient_id (FK reference, but no PHI)
│       ├── provider_id
│       ├── date
│       └── diagnosis_codes
│
├── billing schema
│   └── claims
│       ├── claim_id
│       ├── patient_id (FK reference)
│       └── amount
│
└── catalog schema (public data)
    └── procedure_codes
        ├── code
        └── description
```

**Key principles:**
1. **Schema per bounded context** - Each domain owns its schema
2. **No cross-schema foreign keys** - Prevents tight coupling
3. **PHI only in identity schema** - Single boundary to protect
4. **RLS on PHI tables** - Row-level access control

---

## Implementation

### 1. Schema Creation

```sql
-- Create schemas
CREATE SCHEMA identity;      -- PHI lives here
CREATE SCHEMA clinical;      -- Medical data (no PHI)
CREATE SCHEMA billing;       -- Financial data
CREATE SCHEMA compliance;    -- Legal/regulatory
CREATE SCHEMA media;         -- Documents, images
CREATE SCHEMA messaging;     -- Communications
CREATE SCHEMA catalog;       -- Reference data
CREATE SCHEMA reporting;     -- Analytics (aggregated, de-identified)

-- Grant access
GRANT USAGE ON SCHEMA identity TO application_user;
GRANT USAGE ON SCHEMA clinical TO application_user;
-- ... etc
```

### 2. PHI Table with RLS

```sql
-- Create PHI table in identity schema
CREATE TABLE identity.patient_phi (
    patient_id UUID PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    ssn VARCHAR(11),
    date_of_birth DATE NOT NULL,
    medical_record_number VARCHAR(50),
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Enable Row-Level Security
ALTER TABLE identity.patient_phi ENABLE ROW LEVEL SECURITY;

-- Create RLS policies
CREATE POLICY patient_phi_select
    ON identity.patient_phi
    FOR SELECT
    USING (
        -- Only allow access if user has permission for this patient
        patient_id = ANY(
            SELECT patient_id
            FROM identity.user_patient_access
            WHERE user_id = current_setting('app.current_user_id')::UUID
        )
    );

CREATE POLICY patient_phi_insert
    ON identity.patient_phi
    FOR INSERT
    WITH CHECK (
        -- Only users with 'provider' role can insert PHI
        EXISTS (
            SELECT 1 FROM identity.users
            WHERE id = current_setting('app.current_user_id')::UUID
                AND role IN ('provider', 'admin')
        )
    );
```

### 3. Session Variables for RLS

Set user context on every request:

```typescript
// Middleware sets PostgreSQL session variable
async function authMiddleware(req, res, next) {
    const user = await authenticateRequest(req);

    if (!user) {
        return res.status(401).json({ error: 'Unauthorized' });
    }

    // Set session variable for RLS policies
    await db.execute(sql`
        SELECT set_config('app.current_user_id', ${user.id}, false)
    `);

    req.user = user;
    next();
}

// Clear session variable after request
async function cleanupMiddleware(req, res, next) {
    await db.execute(sql`
        SELECT set_config('app.current_user_id', '', false)
    `);
    next();
}

app.use(authMiddleware);
app.use(/* route handlers */);
app.use(cleanupMiddleware);
```

### 4. Cross-Schema References (Event-Driven)

**DON'T:** Use foreign keys across schemas

```sql
-- ❌ BAD: Cross-schema foreign key
CREATE TABLE clinical.encounters (
    id UUID PRIMARY KEY,
    patient_id UUID REFERENCES identity.patient_phi(patient_id)  -- DON'T
);
```

**DO:** Use event-driven synchronization

```typescript
// When patient created in identity schema
async function createPatient(data: PatientData) {
    return await db.transaction(async (tx) => {
        // 1. Insert PHI into identity schema
        const patient = await tx.insert(identity.patient_phi).values({
            patient_id: crypto.randomUUID(),
            name: data.name,
            ssn: data.ssn,
            date_of_birth: data.dob
        }).returning();

        // 2. Publish event (outbox pattern)
        await tx.insert(identity.outbox).values({
            aggregate_id: patient.patient_id,
            aggregate_type: 'patient',
            event_type: 'patient.created',
            payload: {
                patient_id: patient.patient_id,
                // NO PHI in event payload
            }
        });

        return patient;
    });
}

// Event consumer propagates to other schemas
async function handlePatientCreated(event) {
    const { patient_id } = event.payload;

    // Create denormalized reference in clinical schema
    await db.insert(clinical.patients).values({
        patient_id: patient_id,
        // No PHI, just ID reference
    }).onConflictDoNothing();  // Idempotent

    // Same for billing, compliance, etc.
}
```

---

## Enforcement: Automated Architecture Audit

Prevent violations through automated checks in CI/CD:

```typescript
// Check 1: No cross-schema foreign keys
async function checkCrossSchemaFKs(db) {
    const violations = await db.execute(sql`
        SELECT
            tc.table_schema AS from_schema,
            tc.table_name AS from_table,
            ccu.table_schema AS to_schema,
            ccu.table_name AS to_table
        FROM information_schema.table_constraints AS tc
        JOIN information_schema.constraint_column_usage AS ccu
            ON tc.constraint_name = ccu.constraint_name
        WHERE tc.constraint_type = 'FOREIGN KEY'
            AND tc.table_schema != ccu.table_schema
    `);

    if (violations.length > 0) {
        throw new Error(
            `Cross-schema FK detected: ${violations[0].from_schema}.${violations[0].from_table} → ${violations[0].to_schema}.${violations[0].to_table}`
        );
    }
}

// Check 2: No PHI columns outside identity schema
async function checkPHILeakage(db) {
    const phiColumns = ['ssn', 'date_of_birth', 'medical_record_number'];

    const violations = await db.execute(sql`
        SELECT table_schema, table_name, column_name
        FROM information_schema.columns
        WHERE column_name = ANY(${phiColumns})
            AND table_schema != 'identity'
    `);

    if (violations.length > 0) {
        throw new Error(
            `PHI column outside identity schema: ${violations[0].table_schema}.${violations[0].table_name}.${violations[0].column_name}`
        );
    }
}

// Check 3: RLS enabled on PHI tables
async function checkRLSEnabled(db) {
    const result = await db.execute(sql`
        SELECT relrowsecurity
        FROM pg_class
        WHERE relname = 'patient_phi'
            AND relnamespace = (SELECT oid FROM pg_namespace WHERE nspname = 'identity')
    `);

    if (!result[0]?.relrowsecurity) {
        throw new Error('RLS not enabled on identity.patient_phi');
    }

    // Check policies exist
    const policies = await db.execute(sql`
        SELECT COUNT(*) as count
        FROM pg_policies
        WHERE schemaname = 'identity' AND tablename = 'patient_phi'
    `);

    if (policies[0].count === 0) {
        throw new Error('No RLS policies on identity.patient_phi');
    }
}

// Run all checks in CI/CD
async function runArchitectureAudit() {
    await checkCrossSchemaFKs(db);
    await checkPHILeakage(db);
    await checkRLSEnabled(db);
    console.log('✅ Architecture audit passed');
}
```

---

## Querying Across Boundaries

### Pattern: JOIN with RLS

RLS automatically filters results based on user permissions:

```typescript
// Get patient encounters (clinician view)
async function getPatientEncounters(patientId: string, userId: string) {
    // Set user context
    await db.execute(sql`
        SELECT set_config('app.current_user_id', ${userId}, false)
    `);

    // Query with JOIN
    const results = await db.execute(sql`
        SELECT
            phi.name,                    -- PHI (filtered by RLS)
            phi.date_of_birth,           -- PHI (filtered by RLS)
            e.encounter_id,
            e.date,
            e.diagnosis_codes
        FROM clinical.encounters e
        JOIN identity.patient_phi phi
            ON e.patient_id = phi.patient_id
        WHERE e.patient_id = ${patientId}
    `);

    // If user doesn't have access to this patient, phi.* will be empty
    return results;
}
```

**RLS automatically:**
- Filters `identity.patient_phi` rows based on policy
- Returns no PHI if user lacks permission
- No need for application-level filtering

### Pattern: De-identification for Analytics

```sql
-- Create reporting view with de-identified data
CREATE VIEW reporting.encounter_statistics AS
SELECT
    DATE_TRUNC('month', e.date) AS month,
    e.diagnosis_codes,
    COUNT(*) AS encounter_count,
    AVG(c.amount) AS avg_claim_amount
FROM clinical.encounters e
LEFT JOIN billing.claims c ON e.encounter_id = c.encounter_id
GROUP BY month, e.diagnosis_codes;

-- No patient_id, no PHI → Safe for analytics
```

---

## Production Considerations

### 1. Performance

RLS policies add overhead (extra WHERE clauses).

**Mitigation:**
- Index columns used in RLS policies
- Cache user-patient access lists
- Use materialized views for complex queries

```sql
-- Index for RLS policy
CREATE INDEX idx_user_patient_access_user
    ON identity.user_patient_access(user_id, patient_id);
```

### 2. Audit Logging

Log all PHI access for HIPAA compliance:

```sql
-- Trigger on PHI access
CREATE OR REPLACE FUNCTION identity.log_phi_access()
RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO identity.phi_access_log (
        user_id,
        patient_id,
        action,
        timestamp,
        ip_address
    ) VALUES (
        current_setting('app.current_user_id')::UUID,
        NEW.patient_id,
        TG_OP,
        NOW(),
        current_setting('app.client_ip', true)
    );
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER phi_access_audit
    AFTER SELECT ON identity.patient_phi
    FOR EACH ROW
    EXECUTE FUNCTION identity.log_phi_access();
```

### 3. Breaking Glass (Emergency Access)

Allow emergency override of RLS for critical situations:

```sql
-- Emergency access policy
CREATE POLICY patient_phi_emergency
    ON identity.patient_phi
    FOR SELECT
    USING (
        -- Normal access OR emergency override
        patient_id = ANY(SELECT patient_id FROM identity.user_patient_access WHERE user_id = current_setting('app.current_user_id')::UUID)
        OR
        (
            current_setting('app.emergency_access', true) = 'true'
            AND EXISTS (
                SELECT 1 FROM identity.users
                WHERE id = current_setting('app.current_user_id')::UUID
                    AND role = 'emergency_admin'
            )
        )
    );

// Application code
async function emergencyAccess(patientId: string, adminUserId: string, justification: string) {
    // Require MFA for emergency access
    await verifyMFA(adminUserId);

    // Log emergency access
    await db.insert(identity.emergency_access_log).values({
        admin_user_id: adminUserId,
        patient_id: patientId,
        justification: justification,
        timestamp: new Date()
    });

    // Set emergency flag
    await db.execute(sql`SELECT set_config('app.emergency_access', 'true', false)`);

    // Access PHI
    const phi = await getPatientPHI(patientId);

    // Clear emergency flag
    await db.execute(sql`SELECT set_config('app.emergency_access', 'false', false)`);

    return phi;
}
```

---

## Real-World Results

From production healthcare EHR:

**Architecture:**
- 8 schemas (identity, clinical, compliance, billing, media, messaging, catalog, reporting)
- PHI isolated in `identity.patient_phi` with RLS
- Event-driven sync (outbox pattern)
- Zero cross-schema foreign keys (enforced via CI/CD audit)

**Benefits:**
- **Zero PHI leakage:** Automated audit prevents accidental exposure
- **Developer safety:** Impossible to accidentally SELECT PHI without permission
- **Compliance:** HIPAA audit requirements satisfied through RLS + logging
- **Scalability:** Schemas can scale independently

**Challenges overcome:**
- Initial learning curve for developers (used to monolithic DB)
- Query complexity increased (JOINs across schemas)
- Event-driven sync adds latency (acceptable for non-real-time data)

---

## Summary

**Pattern: Schema-level isolation + RLS**

**Principles:**
1. PHI isolated in dedicated schema
2. Row-Level Security enforces access control
3. No cross-schema foreign keys
4. Event-driven synchronization
5. Automated architecture audit

**Benefits:**
- Prevents accidental PHI exposure
- HIPAA compliance through RLS + audit logs
- Clear ownership boundaries
- Enforced via automation (not documentation)

**When to use:**
- HIPAA/PHI requirements
- High data sensitivity (legal, financial)
- Multi-tenancy with strict isolation
- Compliance audit requirements

**When NOT needed:**
- Low sensitivity data
- Single-tenant applications
- Performance-critical real-time systems (RLS overhead)
