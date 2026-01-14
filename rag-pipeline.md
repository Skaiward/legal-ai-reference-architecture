# RAG Pipeline Architecture

Retrieval-Augmented Generation (RAG) allows LLMs to answer questions using your custom knowledge base (legal documents, case law, statutes) instead of relying solely on training data.

**Core concept:** Retrieve relevant context → Inject into LLM prompt → Generate accurate answer

---

## Why RAG for Legal AI?

**Problems RAG solves:**
1. **Hallucination:** LLMs make up facts. RAG grounds responses in real documents.
2. **Outdated knowledge:** GPT-4 training cut-off is April 2023. RAG uses current data.
3. **Domain specificity:** Generic LLMs don't know your jurisdiction's case law.
4. **Citation accuracy:** RAG provides actual source documents for verification.

**Legal use cases:**
- Case law search and precedent matching
- Statute and regulation lookup
- Contract clause retrieval
- Legal brief research and citation

---

## RAG Pipeline Architecture

```
┌──────────────┐
│ User Query   │
│ "What are    │
│  FL eviction │
│  defenses?"  │
└──────┬───────┘
       │
       ▼
┌──────────────────┐
│ Query Embedding  │  ← Convert to vector (OpenAI ada-002)
└──────┬───────────┘
       │
       ▼
┌──────────────────────────┐
│ Vector Search            │  ← Find similar documents
│ (Pinecone/Weaviate/pgvector) │
└──────┬───────────────────┘
       │
       │ Returns top-k docs
       ▼
┌────────────────────┐
│ Rerank & Filter    │  ← Optional: Rerank by relevance
└────────┬───────────┘
         │
         ▼
┌──────────────────────────────┐
│ Context Injection            │
│ "Here are relevant laws:     │
│  FL § 83.51..."              │
└────────┬─────────────────────┘
         │
         ▼
┌────────────────────┐
│ LLM Generation     │  ← GPT-4 with retrieved context
│ (GPT-4)            │
└────────┬───────────┘
         │
         ▼
┌────────────────────┐
│ Response with      │
│ Citations          │
└────────────────────┘
```

---

## Components

### 1. Document Ingestion

Convert legal documents into searchable chunks.

```typescript
interface DocumentChunk {
    id: string;
    document_id: string;
    content: string;           // The text chunk
    embedding: number[];       // Vector representation
    metadata: {
        source: string;        // e.g., "FL Statute 83.51"
        type: string;          // "statute", "case_law", "regulation"
        jurisdiction: string;  // "Florida", "Federal"
        citation: string;      // Full legal citation
        date: string;          // Effective date
        section: string;       // Section within document
    };
}

async function ingestLegalDocument(doc: LegalDocument) {
    // 1. Extract text (PDF, HTML, etc.)
    const text = await extractText(doc.url);

    // 2. Split into chunks
    const chunks = chunkDocument(text, {
        maxChunkSize: 1000,     // Max tokens per chunk
        overlap: 200,            // Overlap between chunks
        splitOn: 'paragraph'     // Split strategy
    });

    // 3. Generate embeddings
    for (const chunk of chunks) {
        const embedding = await openai.embeddings.create({
            model: 'text-embedding-ada-002',
            input: chunk.content
        });

        // 4. Store in vector database
        await vectorDB.upsert({
            id: chunk.id,
            values: embedding.data[0].embedding,
            metadata: {
                content: chunk.content,
                source: doc.citation,
                type: doc.type,
                jurisdiction: doc.jurisdiction,
                citation: doc.citation,
                section: chunk.section
            }
        });
    }
}
```

**Chunking strategies:**

**Fixed size:**
```typescript
function chunkFixed(text: string, size: number): string[] {
    const words = text.split(' ');
    const chunks = [];

    for (let i = 0; i < words.length; i += size) {
        chunks.push(words.slice(i, i + size).join(' '));
    }

    return chunks;
}
```

**Semantic (paragraph-based):**
```typescript
function chunkSemantic(text: string): string[] {
    // Split on section headers and paragraphs
    return text.split(/\n\n+/)
        .filter(p => p.trim().length > 50); // Min chunk size
}
```

**Legal-specific (by section):**
```typescript
function chunkLegalDocument(statute: string): Chunk[] {
    // Example: FL Statute 83.51 has subsections (1), (2), etc.
    const sectionRegex = /\((\d+)\)\s+(.+?)(?=\(\d+\)|$)/gs;
    const chunks = [];
    let match;

    while ((match = sectionRegex.exec(statute)) !== null) {
        chunks.push({
            section: match[1],
            content: match[2].trim()
        });
    }

    return chunks;
}
```

### 2. Vector Embeddings

Convert text to vector representation for semantic search.

```typescript
// Generate embedding for document chunk
async function embed(text: string): Promise<number[]> {
    const response = await openai.embeddings.create({
        model: 'text-embedding-ada-002',  // 1536 dimensions
        input: text
    });

    return response.data[0].embedding;
}

// Cost: ~$0.0001 per 1k tokens
```

**Embedding models:**
- **OpenAI ada-002:** Best quality, $0.0001/1k tokens, 1536 dims
- **Cohere:** Good quality, similar pricing
- **Open-source (sentence-transformers):** Free but lower quality

### 3. Vector Search

Find documents similar to user query.

```typescript
async function searchRelevantLaw(query: string, topK: number = 5) {
    // 1. Embed query
    const queryEmbedding = await embed(query);

    // 2. Vector search
    const results = await vectorDB.query({
        vector: queryEmbedding,
        topK: topK,
        filter: {
            jurisdiction: 'Florida',  // Optional: Filter by metadata
            type: 'statute'
        }
    });

    return results.matches.map(match => ({
        content: match.metadata.content,
        citation: match.metadata.citation,
        score: match.score,  // Similarity score (0-1)
        source: match.metadata.source
    }));
}
```

**Vector databases:**

**Pinecone (managed):**
```typescript
import { PineconeClient } from '@pinecone-database/pinecone';

const pinecone = new PineconeClient();
await pinecone.init({
    apiKey: process.env.PINECONE_API_KEY,
    environment: 'us-east-1-aws'
});

const index = pinecone.Index('legal-docs');

// Upsert
await index.upsert([{
    id: 'doc-1',
    values: embedding,
    metadata: { content, citation }
}]);

// Query
const results = await index.query({
    vector: queryEmbedding,
    topK: 5
});
```

**pgvector (PostgreSQL extension):**
```sql
-- Enable extension
CREATE EXTENSION vector;

-- Create table with vector column
CREATE TABLE document_chunks (
    id BIGSERIAL PRIMARY KEY,
    content TEXT NOT NULL,
    embedding vector(1536),  -- OpenAI ada-002 dimension
    metadata JSONB,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Create index for fast similarity search
CREATE INDEX ON document_chunks
USING ivfflat (embedding vector_cosine_ops)
WITH (lists = 100);

-- Query similar documents
SELECT id, content, metadata,
       1 - (embedding <=> query_embedding) AS similarity
FROM document_chunks
ORDER BY embedding <=> query_embedding
LIMIT 5;
```

### 4. Context Injection

Inject retrieved documents into LLM prompt.

```typescript
async function answerWithRAG(userQuery: string) {
    // 1. Retrieve relevant documents
    const relevantDocs = await searchRelevantLaw(userQuery, topK: 5);

    // 2. Format context
    const context = relevantDocs.map((doc, idx) =>
        `[${idx + 1}] ${doc.citation}\n${doc.content}`
    ).join('\n\n');

    // 3. Construct prompt
    const prompt = `You are a legal research assistant. Answer the question using ONLY the provided legal sources. Cite sources using [1], [2], etc.

Legal Sources:
${context}

Question: ${userQuery}

Answer:`;

    // 4. Generate response
    const response = await openai.chat.completions.create({
        model: 'gpt-4',
        messages: [
            { role: 'system', content: 'You are a legal research assistant.' },
            { role: 'user', content: prompt }
        ],
        temperature: 0.1  // Low temp for factual accuracy
    });

    return {
        answer: response.choices[0].message.content,
        sources: relevantDocs.map(d => d.citation)
    };
}
```

**Example interaction:**

**Query:** "What are tenant defenses to eviction in Florida?"

**Retrieved context:**
```
[1] FL Statute § 83.51 - Landlord's obligation to maintain premises
"The landlord shall maintain the premises in a good state of repair..."

[2] FL Statute § 83.60 - Defenses to action for rent
"In an action for rent or possession, the tenant may defend upon the ground that there is a material noncompliance by the landlord with s. 83.51..."

[3] FL Statute § 83.64 - Retaliatory conduct
"It is unlawful for a landlord to discriminatorily increase rent, decrease services, or bring an action for possession after a tenant complains..."
```

**LLM Response:**
```
Florida tenants have several defenses to eviction:

1. **Habitability violations** [1][2]: If the landlord fails to maintain the premises in good repair (§ 83.51), the tenant can withhold rent and defend eviction based on material noncompliance (§ 83.60).

2. **Retaliatory eviction** [3]: It is unlawful for a landlord to evict after a tenant exercises their legal rights, such as complaining to a code enforcement agency (§ 83.64).

3. **Improper notice**: (Would require additional sources not provided here).

Citations: FL Statute § 83.51, § 83.60, § 83.64
```

---

## Advanced Techniques

### Hybrid Search (Keyword + Semantic)

Combine vector search with traditional keyword search for best results.

```typescript
async function hybridSearch(query: string, topK: number = 10) {
    // 1. Vector search (semantic similarity)
    const vectorResults = await vectorSearch(query, topK);

    // 2. Keyword search (exact matching)
    const keywordResults = await db.select()
        .from(documentChunks)
        .where(
            sql`to_tsvector('english', content) @@ plainto_tsquery('english', ${query})`
        )
        .limit(topK);

    // 3. Merge and deduplicate
    const combined = mergeResults(vectorResults, keywordResults);

    // 4. Rerank by combined score
    return combined.sort((a, b) => b.score - a.score).slice(0, topK);
}
```

### Reranking

Use a reranker model to improve result quality after initial retrieval.

```typescript
async function rerank(query: string, docs: Document[]) {
    // Use Cohere rerank API or cross-encoder model
    const reranked = await cohere.rerank({
        query: query,
        documents: docs.map(d => d.content),
        top_n: 5
    });

    return reranked.results.map(r =>
        docs[r.index]
    );
}
```

### Query Expansion

Expand user query to catch synonyms and related terms.

```typescript
async function expandQuery(query: string): Promise<string[]> {
    const expansion = await openai.chat.completions.create({
        model: 'gpt-4',
        messages: [{
            role: 'user',
            content: `Generate 3 alternative phrasings of this legal query: "${query}"`
        }]
    });

    const alternatives = parseAlternatives(expansion.choices[0].message.content);
    return [query, ...alternatives];
}

// Search with all variants
const allResults = await Promise.all(
    queryVariants.map(q => searchRelevantLaw(q))
);
```

---

## Production Considerations

### 1. Token Limits

GPT-4 has context limit (8k or 32k tokens). Budget tokens carefully:

```typescript
function buildContextWithinLimit(
    query: string,
    docs: Document[],
    maxTokens: number = 6000  // Leave room for query + response
) {
    let context = '';
    let tokenCount = 0;

    for (const doc of docs) {
        const docTokens = estimateTokens(doc.content);

        if (tokenCount + docTokens > maxTokens) {
            break;  // Hit limit, stop adding context
        }

        context += `\n\n[${doc.citation}]\n${doc.content}`;
        tokenCount += docTokens;
    }

    return context;
}

function estimateTokens(text: string): number {
    // Rough estimate: 1 token ≈ 4 characters
    return Math.ceil(text.length / 4);
}
```

### 2. Citation Verification

Verify LLM didn't hallucinate citations:

```typescript
function verifyCitations(response: string, sources: Document[]) {
    const citationRegex = /\[(\d+)\]/g;
    const citations = [...response.matchAll(citationRegex)].map(m => parseInt(m[1]));

    const invalid = citations.filter(num => num < 1 || num > sources.length);

    if (invalid.length > 0) {
        throw new Error(`Invalid citations: ${invalid.join(', ')}`);
    }

    return true;
}
```

### 3. Freshness

Embeddings don't update automatically. Re-embed when documents change.

```typescript
async function updateDocument(docId: string, newContent: string) {
    // 1. Delete old chunks
    await vectorDB.delete({
        filter: { document_id: docId }
    });

    // 2. Re-chunk and re-embed
    await ingestLegalDocument({
        id: docId,
        content: newContent,
        // ...metadata
    });
}
```

### 4. Cost Optimization

Embeddings + vector search + LLM calls add up.

**Optimization strategies:**
- Cache embeddings (reuse for same text)
- Use smaller chunk sizes (fewer embeddings)
- Debounce search requests (don't search on every keystroke)
- Use cheaper models for embeddings (ada-002 is already cheap)

**Cost example:**
- 10k documents × 5 chunks each = 50k embeddings
- Embedding cost: 50k × 250 tokens × $0.0001/1k = $1.25 one-time
- Query cost: 1k queries/month × $0.0001 = $0.10/month (embeddings)
- LLM cost: 1k queries × 2k tokens × $0.03/1k = $60/month (GPT-4)

**Total: ~$60/month** (LLM dominates cost, not embeddings)

---

## Real-World Example: Florida Eviction Defense

**Knowledge base:**
- FL Statutes Chapter 83 (landlord-tenant law)
- Case law (Clark v. Hiett, etc.)
- Court rules and procedures
- Sample motions and pleadings

**Query:** "Can I withhold rent if my apartment has mold?"

**Retrieved chunks:**
1. FL § 83.51 (landlord maintenance duties)
2. FL § 83.60 (rent withholding procedures)
3. FL § 83.56 (tenant remedies for violations)

**Generated answer:**
"Yes, under FL § 83.51, landlords must maintain premises in habitable condition. Mold can constitute a violation. If the landlord fails to remedy after proper notice, you may withhold rent under § 83.60. However, you must follow the specific procedure: provide written notice, give landlord reasonable time to repair, and potentially deposit rent in escrow. Consult an attorney before withholding rent, as improper withholding can result in eviction."

---

## Summary

**RAG pipeline:**
1. Ingest documents → Chunk → Embed → Store in vector DB
2. User query → Embed → Vector search → Retrieve top-k docs
3. Inject context into prompt → LLM generates answer with citations

**Benefits:**
- Grounded responses (no hallucination)
- Current data (not limited by training cutoff)
- Verifiable citations

**Costs:**
- One-time: Embedding knowledge base (~$1-10)
- Ongoing: Query embeddings + LLM calls (~$50-500/month depending on volume)

**Best for:**
- Legal research
- Case law search
- Statute lookup
- Contract analysis
