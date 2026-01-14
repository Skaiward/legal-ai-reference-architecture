# CourtListener Integration Pattern

CourtListener (https://www.courtlistener.com) provides free access to millions of US court opinions and PACER documents via API. Essential for legal AI applications needing case law research and citation validation.

---

## Why CourtListener?

**Free legal data:**
- 15M+ court opinions
- PACER documents (federal court filings)
- Judicial data and court information
- Free API access (with rate limits)

**Alternative to expensive services:**
- Westlaw: $100-400+/month per user
- LexisNexis: Similar pricing
- CourtListener: Free (donations encouraged)

**Use cases:**
- Citation validation ("Does Roe v. Wade exist?")
- Precedent matching ("Find similar employment discrimination cases")
- Case law search ("Florida eviction defenses")
- Outcome prediction ("How often does this defense succeed?")

---

## API Overview

**Base URL:** `https://www.courtlistener.com/api/rest/v3/`

**Authentication:**
```typescript
const headers = {
    'Authorization': `Token ${process.env.COURTLISTENER_API_KEY}`
};
```

**Get API key:** https://www.courtlistener.com/sign-in/ → Profile → API

**Rate limits:**
- Free tier: 5,000 requests/hour
- Higher limits available (contact CourtListener)

---

## Core Endpoints

### 1. Search Opinions

```typescript
interface OpinionSearch {
    q: string;           // Query string
    court?: string;      // Filter by court (e.g., "fla" for Florida)
    filed_after?: string;  // Date filter (YYYY-MM-DD)
    filed_before?: string;
    order_by?: string;   // "score" (relevance) or "dateFiled"
    page?: number;
}

async function searchOpinions(params: OpinionSearch) {
    const queryString = new URLSearchParams({
        q: params.q,
        court: params.court || '',
        filed_after: params.filed_after || '',
        order_by: params.order_by || 'score',
        page: (params.page || 1).toString()
    }).toString();

    const response = await fetch(
        `https://www.courtlistener.com/api/rest/v3/search/?${queryString}`,
        { headers }
    );

    return await response.json();
}

// Example: Find Florida eviction cases
const results = await searchOpinions({
    q: 'eviction landlord tenant',
    court: 'fla',
    filed_after: '2020-01-01',
    order_by: 'score'
});
```

**Response structure:**
```json
{
    "count": 1523,
    "next": "https://www.courtlistener.com/api/rest/v3/search/?page=2",
    "previous": null,
    "results": [
        {
            "id": 4567890,
            "caseName": "Smith v. Jones",
            "court": "Supreme Court of Florida",
            "dateFiled": "2022-03-15",
            "snippet": "...the landlord failed to provide proper notice...",
            "citation": ["123 So. 3d 456"],
            "url": "https://www.courtlistener.com/opinion/4567890/smith-v-jones/"
        }
    ]
}
```

### 2. Get Opinion Details

```typescript
async function getOpinion(opinionId: number) {
    const response = await fetch(
        `https://www.courtlistener.com/api/rest/v3/opinions/${opinionId}/`,
        { headers }
    );

    return await response.json();
}

// Returns full opinion text, citations, parties, etc.
const opinion = await getOpinion(4567890);
console.log(opinion.plain_text);  // Full opinion text
```

### 3. Citation Lookup

```typescript
async function lookupCitation(citation: string) {
    const response = await fetch(
        `https://www.courtlistener.com/api/rest/v3/search/?q=${encodeURIComponent(citation)}`,
        { headers }
    );

    return await response.json();
}

// Validate citation exists
const result = await lookupCitation("Roe v. Wade, 410 U.S. 113");
if (result.count > 0) {
    console.log("Citation is valid");
}
```

---

## Integration Patterns

### Pattern 1: Citation Validation

Verify legal citations in AI-generated documents are real.

```typescript
async function validateCitations(document: string): Promise<ValidationResult[]> {
    // Extract citations from document
    const citations = extractCitations(document);

    const results = [];

    for (const citation of citations) {
        try {
            const lookup = await lookupCitation(citation);

            results.push({
                citation: citation,
                valid: lookup.count > 0,
                matchedCase: lookup.results[0]?.caseName || null
            });

        } catch (error) {
            results.push({
                citation: citation,
                valid: false,
                error: error.message
            });
        }
    }

    return results;
}

// Extract citations using regex
function extractCitations(text: string): string[] {
    // Match patterns like "123 F.3d 456" or "Roe v. Wade, 410 U.S. 113"
    const citationPattern = /\d+\s+[A-Z][a-z\.]+\s+\d+d?\s+\d+/g;
    return text.match(citationPattern) || [];
}

// Usage
const doc = "...pursuant to Clark v. Hiett, 640 So. 2d 1384...";
const validation = await validateCitations(doc);
```

### Pattern 2: Precedent Matching

Find similar cases for outcome prediction.

```typescript
async function findSimilarCases(
    facts: string,
    jurisdiction: string,
    limit: number = 10
) {
    // Search for cases with similar facts
    const search = await searchOpinions({
        q: facts,
        court: jurisdiction,
        order_by: 'score',
        page: 1
    });

    // Extract relevant cases
    return search.results.slice(0, limit).map(result => ({
        caseName: result.caseName,
        citation: result.citation[0],
        dateFiled: result.dateFiled,
        snippet: result.snippet,
        url: result.url,
        relevanceScore: result.score
    }));
}

// Example: Find similar retaliation cases
const similar = await findSimilarCases(
    "landlord retaliation eviction after complaint code enforcement",
    "fla",  // Florida
    limit: 5
);
```

### Pattern 3: Legal Research Assistant

Combine with RAG pipeline for comprehensive legal research.

```typescript
async function researchLegalQuestion(question: string, jurisdiction: string) {
    // 1. Search case law via CourtListener
    const cases = await searchOpinions({
        q: question,
        court: jurisdiction,
        order_by: 'score'
    });

    // 2. Get full text of top cases
    const fullCases = await Promise.all(
        cases.results.slice(0, 3).map(c =>
            getOpinion(c.id)
        )
    );

    // 3. Extract relevant passages
    const context = fullCases.map((c, idx) =>
        `[${idx + 1}] ${c.caseName} (${c.dateFiled})\n${c.plain_text.substring(0, 1000)}...`
    ).join('\n\n');

    // 4. Generate answer with GPT-4
    const response = await openai.chat.completions.create({
        model: 'gpt-4',
        messages: [{
            role: 'user',
            content: `Based on these cases, answer the legal question:\n\nCases:\n${context}\n\nQuestion: ${question}`
        }]
    });

    return {
        answer: response.choices[0].message.content,
        cases: fullCases.map(c => ({
            name: c.caseName,
            citation: c.citation,
            url: c.url
        }))
    };
}
```

---

## Rate Limiting & Caching

**Problem:** 5,000 requests/hour limit can be hit quickly in production.

**Solution:** Aggressive caching + request debouncing.

### Caching Strategy

```typescript
// Cache opinions in database
CREATE TABLE cached_opinions (
    id BIGSERIAL PRIMARY KEY,
    courtlistener_id INTEGER UNIQUE NOT NULL,
    case_name VARCHAR(500),
    citation VARCHAR(255),
    plain_text TEXT,
    court VARCHAR(100),
    date_filed DATE,
    cached_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_cached_opinions_citation ON cached_opinions(citation);

async function getOpinionCached(opinionId: number) {
    // Check cache first
    const cached = await db.select()
        .from(cachedOpinions)
        .where(eq(cachedOpinions.courtlistener_id, opinionId))
        .limit(1);

    if (cached.length > 0) {
        // Cache hit
        return cached[0];
    }

    // Cache miss - fetch from API
    const opinion = await getOpinion(opinionId);

    // Store in cache
    await db.insert(cachedOpinions).values({
        courtlistener_id: opinionId,
        case_name: opinion.caseName,
        citation: opinion.citation[0],
        plain_text: opinion.plain_text,
        court: opinion.court,
        date_filed: opinion.dateFiled
    });

    return opinion;
}
```

### Rate Limit Handling

```typescript
class CourtListenerClient {
    private requestQueue: Array<() => Promise<any>> = [];
    private requestsThisHour = 0;
    private hourResetTime = Date.now() + 3600000;

    async request(url: string) {
        // Check rate limit
        if (Date.now() > this.hourResetTime) {
            this.requestsThisHour = 0;
            this.hourResetTime = Date.now() + 3600000;
        }

        if (this.requestsThisHour >= 4900) {
            // Approaching limit, wait
            const waitTime = this.hourResetTime - Date.now();
            console.log(`Rate limit approaching, waiting ${waitTime}ms`);
            await sleep(waitTime);
        }

        this.requestsThisHour++;

        const response = await fetch(url, { headers });

        if (response.status === 429) {
            // Rate limited, wait and retry
            const retryAfter = parseInt(response.headers.get('Retry-After') || '3600');
            await sleep(retryAfter * 1000);
            return this.request(url);  // Retry
        }

        return response.json();
    }
}
```

---

## Advanced Use Cases

### Case Outcome Prediction

Analyze historical cases to predict outcomes.

```typescript
async function predictOutcome(facts: string, defensetype: string, jurisdiction: string) {
    // Find similar cases
    const cases = await searchOpinions({
        q: `${facts} ${defensetype}`,
        court: jurisdiction,
        filed_after: '2015-01-01',  // Last 10 years
        order_by: 'score'
    });

    // Analyze outcomes
    const outcomes = await Promise.all(
        cases.results.slice(0, 20).map(async c => {
            const opinion = await getOpinionCached(c.id);
            return analyzeOutcome(opinion);
        })
    );

    // Calculate success rate
    const favorable = outcomes.filter(o => o.favorable).length;
    const total = outcomes.length;

    return {
        successRate: favorable / total,
        sampleSize: total,
        similarCases: cases.results.slice(0, 5)
    };
}

function analyzeOutcome(opinion: Opinion): { favorable: boolean } {
    // Simple heuristic (could use GPT-4 for better analysis)
    const text = opinion.plain_text.toLowerCase();

    const favorableKeywords = ['granted', 'reversed', 'vacated', 'in favor of'];
    const unfavorableKeywords = ['denied', 'affirmed', 'dismissed'];

    const favorableCount = favorableKeywords.filter(k => text.includes(k)).length;
    const unfavorableCount = unfavorableKeywords.filter(k => text.includes(k)).length;

    return { favorable: favorableCount > unfavorableCount };
}
```

### Judge Tendencies

Analyze historical rulings by specific judge.

```typescript
async function analyzeJudge(judgeName: string, issueType: string) {
    const cases = await searchOpinions({
        q: `judge:"${judgeName}" ${issueType}`,
        order_by: 'dateFiled'
    });

    // Analyze patterns in judge's rulings
    const rulings = cases.results.map(c => ({
        case: c.caseName,
        date: c.dateFiled,
        outcome: extractOutcome(c.snippet)
    }));

    return {
        totalCases: rulings.length,
        rulings: rulings
    };
}
```

---

## Production Gotchas

### 1. Incomplete Data

Not all courts upload to CourtListener. Coverage varies by jurisdiction.

**Mitigation:**
- Check coverage for your jurisdiction before relying on it
- Have fallback to manual research or Westlaw/Lexis
- Document coverage gaps to users

### 2. OCR Errors

Scanned opinions may have OCR errors in text.

```typescript
function cleanOCRText(text: string): string {
    // Common OCR errors
    return text
        .replace(/\bl\b/g, '1')  // lowercase L confused with 1
        .replace(/\bO\b/g, '0')  // uppercase O confused with 0
        .trim();
}
```

### 3. Citation Formats

Legal citations vary in format. Need robust parsing.

```typescript
function normalizeCitation(citation: string): string {
    // Standardize citation format
    return citation
        .replace(/,\s*/, ', ')  // Normalize comma spacing
        .replace(/\s+/g, ' ')   // Normalize whitespace
        .trim();
}
```

### 4. Stale Data

CourtListener updates periodically but not real-time.

**Best practice:** Cache with expiration (30-90 days), then refresh.

---

## Cost-Benefit Analysis

**CourtListener (Free):**
- Cost: $0 (donations encouraged)
- Coverage: 15M+ opinions, good for federal and many states
- Rate limit: 5,000/hour (manageable with caching)
- Data quality: Good but some OCR errors

**Westlaw ($100-400/month):**
- Cost: $$$ per user
- Coverage: Comprehensive
- No rate limits
- Data quality: Excellent

**When to use each:**
- **CourtListener:** MVP, research tools, citation validation, low-volume
- **Westlaw:** High-volume production, critical applications, comprehensive coverage needed

**Hybrid approach:** CourtListener for common cases, Westlaw fallback for edge cases.

---

## Example Integration

```typescript
class LegalResearchService {
    async validateAndEnrichCitation(citation: string) {
        // 1. Lookup via CourtListener
        const result = await lookupCitation(citation);

        if (result.count === 0) {
            return {
                valid: false,
                citation: citation,
                error: 'Citation not found'
            };
        }

        const match = result.results[0];

        // 2. Get full opinion
        const opinion = await getOpinionCached(match.id);

        // 3. Return enriched data
        return {
            valid: true,
            citation: citation,
            caseName: opinion.caseName,
            court: opinion.court,
            dateFiled: opinion.dateFiled,
            url: opinion.url,
            snippet: opinion.plain_text.substring(0, 500)
        };
    }

    async findPrecedents(facts: string, jurisdiction: string) {
        const cases = await searchOpinions({
            q: facts,
            court: jurisdiction,
            order_by: 'score'
        });

        return cases.results.slice(0, 10);
    }
}
```

---

## Summary

**CourtListener provides:**
- Free access to 15M+ court opinions
- API for search, retrieval, and citation validation
- Alternative to expensive legal research services

**Best practices:**
- Aggressive caching to respect rate limits
- Fallback to paid services for comprehensive coverage
- Clean and normalize OCR text
- Validate citations before using in legal documents

**Ideal for:**
- Citation validation
- Legal research tools
- Precedent matching
- Case law search
- Outcome prediction (with caveats)

**Not ideal for:**
- Real-time critical applications (rate limits)
- Jurisdictions with poor coverage
- Applications requiring 100% data accuracy (OCR errors)
