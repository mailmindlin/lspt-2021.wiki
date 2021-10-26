# Search
`GET /search`

Get a page of search results.

## Parameters
|            Name |    Type |     In |         Required |    Description |
|-----------------|---------|--------|------------------|----------------|
|              `q`|  string |  query |              yes | Raw query text |
|         `q_site`|  string |  query |               no | Site search (similar to `site:` on google) |
|         `q_lang`|  string |  query |               no | Query language (overrides `Accept-Language` if provided). Value should be an [IETF language tag] (https://en.wikipedia.org/wiki/IETF_language_tag) |
|      `q_exclude`| string[]|  query |  no (repeatable) | Terms to exclude from results (`-term`) |
|      `q_include`| string[]|  query |  no (repeatable) | Terms to require in results (`"term"`) |
|            `qid`|  string |  query |               no | ID of previous query. Used for tracking, we'd appreciate it if you set this |
|         `offset`| integer |  query |               no | Result offset number (starts at 0) |
|      `page_size`| integer |  query |               no | Number of results requested (default 100) |
|            `uid`|  string |  query | no (but please use this anyways) | User/session ID |
|         `Accept`|  string | header |              yes | Type of result document (one of: `application/json`, `application/xml`, `text/xml`) |
|`Accept-Language`|  string | header |               no | Query language |
|     `User-Agent`|  string | header |              yes | We will use this like an API key, so make this something special | 

The `q_XXX` parameters are all optional, and we support parsing them from the query string (i.e., `q=site:reddit.com` is equivalent to `q_site=reddit.com`)

We rate-limit by User-Agent, so if you set it to something generic that might end poorly.

## Result Headers
| Name | Type | Description |
|-------------------------|---------|---------------------------------------|
|     `X-RateLimit-Limit` |  number |  API requests remaining in rate limit |
| `X-RateLimit-Remaining` | integer | API requests remaining in time period |
|     `X-RateLimit-Reset` | integer (unix timestamp) | Date when rate limit resets |
|      `Content-Language` | string | Reciprocal of `Accept-Language`/`q_lang` |
|          `Content-Type` | string | See `Accept` parameter |

## Result 
We return a JSON or XML document QueryResult, depending on the `Accept` parameter:
```typescript
interface QueryResult {
    /** Error message(s) */
    error?: string[];
    metrics: ResultMetrics;
    /** First result offset */
    offset: number;
    /** Query text to display (useful in case when q_XXX parameters are used) */
    query_display: string;
    /** Autocorrect suggestion text */
    ac_suggest?: string[];
    /** Query ID, for tracking (see below) */
    qid: number;
    /** Query results */
    results: ResultEntry[];
}
```
```typescript
interface ResultMetrics {
    /** Time it took to query to compute */
    compute_time: number;
    /** Total number of results processed */
    total_results: number;
    // There may be more values here in the future
}
```
```typescript
interface ResultEntry {
    /** URL to display when clicked */
    url: string;
    /** Result title */
    title: string;
    /** Blurb to display about */
    snippet?: string;
    last_updated?: Date;
}
```

# Track Results
`POST /track`

This endpoint records when a user clicked on a result, for evaluation and personalization purposes.

## Parameters
| Name | Type | In | Required | Description
|--------|---------|--------|------------------|----------------|
| `uid` | string | query | yes | User ID |
|   `q` | string | query | yes | Query text that was searched for |
| `qid` | string | query |  no | Query ID (if absent, we assume it's the user's most recent query, but please set this for higher accuracy) |
| `url` | string | query | yes | URL that the user ended up clicking on |

TODO: should we support all the `q_XXX` parameters from [Search](Search)?

## Result
None (HTTP 200 indicates success).