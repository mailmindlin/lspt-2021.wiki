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
    language: string;
    //TODO: make this pagination similar to Querying's, with offset/count?
    first_result: number;
    last_result: number;
}
interface ProcessedQuery {
    raw: string;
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