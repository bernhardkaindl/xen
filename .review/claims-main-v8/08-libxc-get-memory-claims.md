# Add `xc_domain_get_memory_claims()`

## NetBSD buffer cleanup does not preserve the hypercall error

**The suspicion.** `xc_domain_get_memory_claims()` documents `errno == ENOBUFS` as the signal to retry with the required entry count. Both the domctl and array bounce buffers are released before the wrapper returns.

**Disposition.** On an uncached release, [the NetBSD backend](../../../../tools/libs/call/netbsd.c#L93) calls `munlock()` and `free()` without saving `errno`. A cleanup error can therefore replace the hypercall error even though `*nr_claims` was copied back correctly. This is inherited libxencall behavior, not a new problem in the claim snapshot or array copy. Linux and FreeBSD already save and restore `errno` in their corresponding backends.

**Targeted mitigation.** Give the NetBSD backend the same save/restore guard in a separate prerequisite patch. Saving `errno` only around the wrapper's array cleanup would leave the cleanup inside `do_domctl()` unprotected.
