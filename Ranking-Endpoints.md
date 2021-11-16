# Rank Documents
`GET ???`

Evaluate a query

## Upload
JSON document of type `RankRequest`.

```typescript
interface RankRequest {
    //TODO: should this be a string, for semantic versioning?
    api_version: number;
    query: ProcessedQuery;
    /** Set to `true` if the query contains sensitive data (i.e., has implications for user privacy), and shouldn't be logged */
    sensitive: boolean;
    //TODO: make this pagination similar to Querying's, with offset/count?
    first_result: number;
    last_result: number;
}
interface ProcessedQuery {
    /** Raw query text (please don't rely on this) */
    raw: string;
    /** Query language */
    lang: string;
    /** Set of literals to require in all results */
    include: string[];
    /** Set of literals to exclude from all results */
    exclude: string[];
    /** Site filter */
    site?: string;
    //TODO: we need to figure out what goes here
}
```

## Download
JSON document of type `RankResult`.

```typescript
interface RankResult {
    error?: string;
    page: Array<DocumentID>;
    ranking_speed: number;
    documents: DocumentInfo[];
}
interface DocumentInfo {
    /** Document ID */
    id: number;
    /** Document URL */
    url: string;
    /** Document title (if available) */
    title?: string;
    /** Document snippet (if available) */
    snippet?: string;
    /** Date of last crawl (if available) */
    last_crawled?: Date;
}
```