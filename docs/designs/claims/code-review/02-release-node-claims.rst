Patch 2: Add reset of per-node claims
=====================================

.. mdinclude:: Mistral-Vibe/Mistral-Medium-3.5/02-release-node-claims.md

Discussion
----------

Code changes:

- Add :c:member:`domain.node_claims` cached sum field
- Extend :c:func:`domain_set_outstanding_pages()` to release per-node claims
- Free claims array after dropping locks

Add cached sum field for per-node claims
----------------------------------------

Introduce :c:member:`domain.node_claims` as the cached sum of
the :c:member:`domain.claims` entries to avoid having to loop
over :c:member:`domain.claims` whenever the sum of it is needed.

.. literalinclude:: /../xen/include/xen/sched.h
   :language: C
   :start-at: Cached sum
   :end-at: node_claims;
   :dedent: 4

Add releasing of per-node claims
--------------------------------

When :c:func:`domain_set_outstanding_pages()` is called to reset the
outstanding pages of a domain, it will also release the per-node claims
associated with that domain.

Extend the existing reset path to remove the domain's per-node claims from
the sums of per-node claims before resetting the claims of the domain.

.. literalinclude:: /../xen/common/page_alloc.c
   :language: C
   :start-at: if ( pages == 0 )
   :end-at: goto out;
   :append: }
   :dedent: 4
   :emphasize-lines: 5-21

Note: :c:member:`domain.claims` is protected by the global
:c:var:`heap_lock`, so detach it while holding the lock.
As ``xvfree()`` can take the non-recursive :c:var:`heap_lock`,
free the :c:member:`domain.claims` array only after dropping
:c:var:`heap_lock`.

Free claims array after dropping locks
--------------------------------------

As ``xvfree()`` can take the non-recursive :c:var:`heap_lock`,
the claims array is freed after dropping the lock.

.. literalinclude:: /../xen/common/page_alloc.c
   :language: C
   :start-at: yay, claim fits
   :end-at: return ret
   :append: }
   :emphasize-lines: 7,9

Review questions
----------------

Can an offline node retain a claim that the loop misses?
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**The suspicion.** Iterating online nodes could skip a claim, leave the
cached sum nonzero, or free an array whose entries remain accounted.

**Disposition.** Offlining NUMA nodes is not implemented in Xen,
so the loop can only miss nodes that were never online, so no claim
can be left behind.

When offlining is eventually implemented, the code that offlines
a node will need to properly release any claims associated with
that node to maintain consistency.

Why not free the ``d->claims`` array while holding the accounting locks?
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**The suspicion.** Detaching and freeing in different regions can look
like an unnecessary lifetime gap.

**Disposition.** The protected detachment removes the shared pointer
before the storage is freed. ``xvfree()`` can reach a heap-free path that
acquires ``heap_lock`` itself, so freeing under that lock risks recursion.

.. literalinclude:: /../xen/common/page_alloc.c
   :language: C
   :start-at: Detach d->claims;
   :end-at: xvfree(old_claims);
   :emphasize-lines: 1-3,43,45
