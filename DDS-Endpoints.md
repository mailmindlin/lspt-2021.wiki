# Fetch Documents
Load a set of documents

## Parameters
| Name | Type | In | Required | Description
|------------|---------|--------|------------------|----------------|

## Upload
We upload a JSON document with the DocumentIDs requested
```typescript
type DocumentRequest = Array<string>;
```

## Result Headers

## Download
A JSON document is returned with the results:
```typescript
interface DocumentResults {
    error?: string[];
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