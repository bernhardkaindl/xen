# Redeem per-node claims for allocations

## Failed assignment does not restore a redeemed claim

**The suspicion.** A page-assignment failure can return pages to the heap after their claim has been redeemed.

**Disposition.** Redemption precedes assignment, and freeing the pages does not replenish the reservation.
The supported domain-build contract relies on aborting the build after such a failure.

**Targeted mitigation.** Do not treat allocation retry after failed assignment as preserving the original claim.
Keep the build-abort requirement explicit.

## Failed assignment does not restore the claim

**The suspicion.** A domain builder might retry a failed page assignment expecting the original reservation still to be available.

**Disposition.** `alloc_heap_pages()` redeems against the allocation node first, then the host-wide claim, then other nodes. A subsequent `assign_pages()` failure frees the pages but does not reverse those counter updates.

**Targeted mitigation.** Preserve the documented build-abort requirement. A domain builder must not treat a retry as backed by the original claims.