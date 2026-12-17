---
type: Standard
title: "Batch Lookups Beside Every Lookup by ID"
description: "Ship a capped POST batch route with every lookup by ID so a gateway DataLoader fetches many IDs in one request"
timestamp: 2026-12-16T20:00:00Z
generated:
  by: process:claude-code
  at: 2026-12-16T20:00:00Z
resource: mori://shinzui/haskell-jitsurei/docs/api-batch-lookups
tags: [api, servant, batch, dataloader, graphql, gateway, lookup]
status: current
---

# Batch Lookups Beside Every Lookup by ID

**Every lookup by ID (`GET /v1/<collection>/{id}`) ships with a batch lookup
(`POST /v1/<collection>/batch`) in the same release.** The batch route takes
`{"ids": [...]}` with a declared cap. It returns the found items, each carrying its ID,
and lists every requested ID it did not return in `missing`. A test proves that it
agrees with the single lookup.

A GraphQL gateway resolves a field such as `chapter` or `qualifiedAgent` once for every
row of a list. A DataLoader collects the IDs those resolvers ask for in one tick and
hands them to one batch function. If the service answers one ID per request, the batch
function has to loop, and a page of 50 rows costs 50 requests, or 50 for each field
that needs the lookup. The gateway already holds all the IDs together, and the service
is the only place that can turn them into one query. Adding the batch route later means
changing the service, releasing it, regenerating the client and rewriting the loader, so
it belongs in the first design.

## When It Applies

The rule applies to every lookup by ID that another service or a gateway calls. It also
applies to lookups by another unique key, such as `by-member/{memberId}` or
`by-legacy-id/{legacyId}`. Those get a batch route on the same terms, with the body field
named after the key (`memberIds`, `legacyIds`).

A lookup by ID may go without a batch route only when both of these hold:

1. **Only an operator calls it, one entity at a time.** An admin screen that opens one
   record is the typical case. No resolver, list or projection calls it.
2. **The exemption is in the contract.** The route's OpenAPI description says the route
   has no batch form and why, so a reviewer can see it was decided on purpose.

When the lookup gains a consumer that resolves many IDs, the batch route ships before
that consumer does. Don't write a loader that loops over the single lookup.

## The Wire Contract

### Route

```text
POST /v1/chapters/batch
Content-Type: application/json

{"ids": ["chapter_01j...", "chapter_01k...", "chapter_01j..."]}
```

The batch route is `POST`, under the same collection as the lookup by ID, with the
literal segment `batch`. `POST` is used for the request body, which has no URL length
limit. The route reads and writes nothing else. Its OpenAPI description says it is
safe to retry, and its `operationId` is `batchGet<Collection>`, for example
`batchGetChapters`, following
[stable operation IDs](./openapi-from-types.md#stable-operationids).

Declare the `batch` literal before the `{id}` capture in the routes record, as
[Servant API Design](./servant-routes.md#field-order-can-be-load-bearing-literals-before-captures)
requires for literals that share a prefix with a capture. The methods differ today, but
a later `POST /{id}` would otherwise compete with it.

### Request

- `ids` is required and holds between 1 and *N* IDs, where *N* is the route's cap. The
  OpenAPI schema declares `minItems: 1` and `maxItems: N`.
- The cap defaults to 100. Raise it to at most 500 when the rows are small and one
  query stays within the endpoint's latency budget. Write the reason in the route's
  description.
- Each ID uses the same typed, prefixed form the lookup by ID accepts. A malformed ID or
  an ID of the wrong kind rejects the whole request.
- Duplicate IDs are allowed and each ID is answered once. DataLoader removes duplicates
  before it calls the batch function, but other callers might not.

A request over the cap, an empty `ids` or a malformed ID is a `400` problem document
([RFC 9457 Problem Details](./rfc9457-problem-details.md)) whose `detail` names the
offending ID or the cap. The service never truncates a request to the cap. A truncated
answer would put real IDs in neither list.

### Response

```json
{
  "chapters": [
    {"id": "chapter_01j...", "name": "Austin", "...": "..."}
  ],
  "missing": ["chapter_01k..."]
}
```

- A valid request always gets `200`, even when every ID is missing.
- The items field is named after the collection. Each item has exactly the schema the
  lookup by ID returns for its `200`, through the same `$ref`. Callers then handle one
  shape whichever route returned it.
- Each item carries its own ID. The order of items is not part of the contract, and the
  consumer matches results by ID.
- `missing` lists each distinct requested ID that has no item. The items' IDs and
  `missing` are disjoint, and together they equal the set of requested IDs.
- An ID the caller may not see is answered as the lookup by ID answers it. If the single
  route returns `404` for that caller, the ID goes in `missing`. A batch route never
  reveals more than the single route. A rule that rejects the caller outright, such as a
  `403` for a missing scope, rejects the whole batch.

The response carries no per-ID error. Use a different design when an ID can fail for a
reason other than not being found, such as a dependency that is down for some
partitions. Whole-request failures use the route's shared problem-details tail, so a
`503` covers the whole batch.

## The Servant Shape

The route belongs in the collection's `NamedRoutes` record beside the lookup by ID and
uses `MultiVerb`, as
[Servant API Design](./servant-routes.md#part-2-multiverb) requires.

```haskell
data ChapterBatchRequest = ChapterBatchRequest
  { ids :: !(NonEmpty ChapterId)
  }
  deriving stock (Generic, Show, Eq)

data ChapterBatchResponse = ChapterBatchResponse
  { chapters :: ![ChapterPayload],
    missing :: ![ChapterId]
  }
  deriving stock (Generic, Show, Eq)

maxChapterBatch :: Int
maxChapterBatch = 100

instance ToSchema ChapterBatchRequest where
  declareNamedSchema proxy = do
    named <- genericDeclareNamedSchema defaultSchemaOptions proxy
    pure $
      named
        & schema . properties . at "ids" . _Just . _Inline
          %~ ((minItems ?~ 1) . (maxItems ?~ fromIntegral maxChapterBatch))

type BatchResponses =
  '[ Respond 200 "Chapters found and IDs missing" ChapterBatchResponse,
     RespondAs ProblemJSON 400 "Bad request" ProblemDetails,
     RespondAs ProblemJSON 503 "Store unavailable" ProblemDetails
   ]

data ChapterRoutes mode = ChapterRoutes
  { batchGetChapters ::
      mode
        :- "batch"
          :> ReqBody '[JSON] ChapterBatchRequest
          :> MultiVerb 'POST '[JSON] BatchResponses BatchResult,
    getChapter ::
      mode
        :- Capture "chapterId" ChapterId
          :> MultiVerb 'GET '[JSON] (OkResponses "Chapter" ChapterPayload) (Result ChapterPayload)
  }
  deriving stock (Generic)
```

`NonEmpty` and a typed `ChapterId` reject an empty list and malformed IDs while the body
is decoded, before the handler runs. The body-decode error formatter in
[RFC 9457 Problem Details](./rfc9457-problem-details.md#before-a-handler-runs) turns
that rejection into the `400` problem document. The handler checks the cap, because
the derived decoder doesn't enforce `maxItems`, and returns a violation as the same
`400`:

```haskell
batchGetChapters :: (ChapterRead :> es) => ChapterBatchRequest -> Eff es BatchResult
batchGetChapters ChapterBatchRequest {ids}
  | length requested > maxChapterBatch =
      pure (BatchBadRequest (batchTooLarge maxChapterBatch (length requested)))
  | otherwise = do
      found <- readChaptersByIds requested
      let foundIds = Set.fromList (map (view #id) found)
      pure
        BatchOk
          ChapterBatchResponse
            { chapters = map toChapterPayload found,
              missing = filter (`Set.notMember` foundIds) requested
            }
  where
    requested = nubOrd (NonEmpty.toList ids)
```

`readChaptersByIds` is one statement. Encode the IDs as one array parameter and match
with `= ANY`, so the statement text stays the same at every batch size and stays
prepared:

```haskell
readChaptersByIdsStatement :: Statement [ChapterId] [ChapterRow]
readChaptersByIdsStatement =
  Statement.preparable
    """
    SELECT chapter_id, name, region_id, maturity
    FROM chapters
    WHERE chapter_id = ANY ($1)
    """
    ( Encoders.param
        (Encoders.nonNullable (Encoders.foldableArray (Encoders.nonNullable chapterIdValue)))
    )
    (Decoders.rowList chapterRowDecoder)
```

Don't call the single-entity read in a loop or with `traverse`. That moves the
consumer's per-ID loop into the service. The batch is then one request on the wire but
still *N* queries.

## A Conformance Test Is Part of the Route

Drive the typed client against a real Warp application and a test database, as the
[Relay Pagination](./relay-pagination.md#a-conformance-test-is-part-of-the-endpoint)
conformance tests do. Seed some entities, then check:

- **Agreement.** For a request mixing known IDs, unknown IDs and a duplicate, each
  returned item equals what `GET /{id}` returns for that ID. Each ID in `missing` gets
  `404` from `GET /{id}`.
- **Partition.** The returned IDs and `missing` are disjoint. Together they equal the
  distinct requested IDs, and no ID appears twice.
- **Visibility.** For a caller who can't see one of the seeded entities, that ID is in
  `missing`. Write this check when the route has per-entity authorization.
- **Bounds.** A request with exactly *N* IDs succeeds. *N* + 1 IDs, an empty list and a
  malformed ID each return a `400` `application/problem+json` document.
- **Contract.** The generated OpenAPI document declares `minItems: 1` and `maxItems: N`
  on `ids`, and the item schema is the same `$ref` as the lookup by ID's `200`.

## On the Consumer Side

A gateway DataLoader calls the batch route and sets `maxBatchSize` to the route's cap,
so a page larger than the cap is split into several requests rather than rejected:

```typescript
new DataLoader<string, Chapter | null>(
  async ids => {
    const { chapters } = await client.batchGetChapters({ ids: [...ids] })
    const byId = new Map(chapters.map(chapter => [chapter.id, chapter]))
    return ids.map(id => byId.get(id) ?? null)
  },
  { maxBatchSize: 100 }
)
```

A loader that passes `{ batch: false }` or calls the single lookup inside `Promise.all`
is waiting for a batch route. Track it as debt against the producing service.

## Relationship to Pagination

A batch lookup is not a list endpoint, and it never takes `RelayPage`. Its size is
bounded by the request, which is the exemption
[Relay Pagination](./relay-pagination.md#when-a-plain-list-is-allowed) gives capped
batch lookups. A query that finds entities by something other than their identity, such
as "chapters in region R", is a collection and paginates.

## Anti-Patterns to Avoid

### Don't Return Results in Request Order with Nulls

A positional array with `null` for not-found IDs can't say why an ID is missing, can't
hold a duplicate twice without ambiguity, and breaks when a server reorders. Match by
ID and list the gaps in `missing`.

### Don't Use `GET ?ids=a,b,c`

A query string limits the batch size through URL length, which varies with each proxy
in the path. It also puts identifiers into access logs, which
[Production Request Logging](./request-logging.md) keeps raw query strings out of.

### Don't Make the Batch Route Answer Differently

When the batch route returns a smaller payload, applies a different visibility rule or
skips a field the single route computes, a resolver gets different data depending on
whether its ID was batched. Both routes read through the same function that builds the
payload.

### Don't Leave the Cap Undeclared

A batch route with no `maxItems` invites a caller to send ten thousand IDs, and the
first sign of it is a slow query in production. The cap belongs in the schema, the
handler and the consumer's `maxBatchSize`.

## Related Patterns

- [Servant API Design](./servant-routes.md)
- [RFC 9457 Problem Details for Error Bodies](./rfc9457-problem-details.md)
- [Relay Pagination for List Endpoints](./relay-pagination.md)
- [Generating the OpenAPI Document from Servant Types](./openapi-from-types.md)
- [Black-Box API Integration Testing with Hurl](./hurl-integration-testing.md)
