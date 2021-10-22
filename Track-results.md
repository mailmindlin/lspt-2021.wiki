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