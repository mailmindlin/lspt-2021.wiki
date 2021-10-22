# GetDocsOR
`GET ???`

Get all documents with *one of* the ngrams.

## Parameters
| Name | Type | In | Required | Description |
|-----|---------|--------|-----|----------------|
| `N` | integer | header | yes | number of documents requested |

## Upload
JSON document of type [`GetDocsRequest`](#GetDocsRequest)

## Download
A JSON document is returned with the type [`IndexedDocument[]`](#IndexedDocument).


# GetDocsAND
`GET ???`

Get documents that contain *all of* the ngrams

## Upload
JSON document of type [`GetDocsRequest`](#GetDocsRequest).

## Download
A JSON document is returned with the type [`IndexedDocument[]`](#IndexedDocument).


# ReadyToReceive
`GET ???`

## Parameters
| Name | Type | In | Required | Description
|--------|---------|--------|------------------|----------------|
| `size` | number | query | yes | Size of the text information to be relayed |

## Download
The text, `true` or `false`.

# Insert

## Result
Success or failure (HTTP code)


# UpdateDeletedDocs
`POST ???`

## Upload
We upload a JSON document with the [DocumentIDs](#Types) that have been deleted
```typescript
type UpdateDeletedDocsRequest = Array<DocumentID>;
```

## Result
Success or failure (HTTP code)


# Types
```typescript
type DocumentID = string;
```

## GetDocsRequest
```typescript
interface GetDocsRequest {
    words: Array<string>;
}
```
## IndexedDocument
```typescript
interface IndexedDocument {
    docID: DocumentID;
    tokens: Array<IndexedToken>;
}
interface IndexedToken {
    token: string;
    /** Token positions in document */
    positions: Array<number>;
}
```