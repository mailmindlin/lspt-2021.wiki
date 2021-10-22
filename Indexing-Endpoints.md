# GetDocsOR
`GET ???`

## Parameters
| Name | Type | In | Required | Description
|------------|---------|--------|------------------|----------------|

## Upload
We upload a JSON document with the [DocumentIDs](#Types) requested
```typescript
type GetDocsORRequest = Array<DocumentID>;
```

## Download
A JSON document is returned with the type [`IndexedDocument[]`](#Types).


# GetDocsAND

# ReadyToReceive
`GET ???`

## Parameters
| Name | Type | In | Required | Description
|--------|---------|--------|------------------|----------------|
| `size` | number | query | yes | Size of the text information to be relayed |

# Insert


# UpdateDeletedDocs
`POST ???`

## Upload
We upload a JSON document with the [DocumentIDs](#Types) that have been deleted
```typescript
type GetDocsORRequest = Array<DocumentID>;
```

## Result
Success or failure (HTTP code)


# Types
```typescript
type DocumentID = string;
interface IndexedDocument {
    docID: DocumentID;
    tokens: IndexedToken[];
}
interface IndexedToken {

}
```