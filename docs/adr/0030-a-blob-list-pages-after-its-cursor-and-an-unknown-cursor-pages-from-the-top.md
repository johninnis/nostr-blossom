# 30. A blob list pages after its cursor, and an unknown cursor pages from the top

## Status

Accepted

## Context

BUD-12's `/list/<pubkey>` "MUST support `cursor` and `limit` query parameters for cursor based pagination". "The `cursor` parameter MUST be the `sha256` hash of the last blob in the previous page", "or omitted to request the first page", and "The `limit` parameter specifies the maximum number of results to return." The list "MUST be sorted by the `uploaded` date in descending order" and "MUST NOT include the blob at the cursor." `BlobIndexInterface::list` is the port a host implements to answer it, so every host must page the same way, or a client that works against one server skips or repeats blobs on another.

BUD-12 leaves two questions open. It orders blobs only by `uploaded`, which has a resolution of one second, so blobs uploaded in the same second have no order, and a cursor among them cannot say which come after it. And it says nothing of a well-formed cursor that names none of the tenant's blobs; its `400 Bad Request` is for query parameters that "are malformed", which such a cursor is not. That cursor arrives when its blob was deleted between two pages, or when a client sends a hash from another server or tenant.

## Decision

`BlobIndexInterface::list` returns the tenant's blobs newest first by uploaded time, as BUD-12 requires, and among blobs uploaded at the same time by hash, descending, which BUD-12 leaves open. It returns at most `ListQuery::getLimit()` of them.

With a cursor that names one of the tenant's blobs, the page holds the blobs after it in that order, never the cursor's blob itself, as BUD-12 requires. With a well-formed cursor that names none of the tenant's blobs, the page starts from the top, as if no cursor had been sent. A malformed cursor is refused before the index is asked (`ListQuery`).

The port and `ListQuery::getCursor` carry a one-line fence pointing here.

## Consequences

- A client paging with the cursor sees every blob once, including blobs that share an uploaded time.
- A client whose cursor blob was deleted between pages starts again from the top, and sees some blobs twice rather than missing any. A client cannot learn from the answer whether a hash belongs to another tenant.
- A host implementing the port must meet all of this. hubstr-blossom's `SqliteBlobIndexTest` pins each case.
