Patch 4: Add :c:func:`domain_set_claims` for new claim requests
===============================================================

.. mdinclude:: Mistral-Vibe/Mistral-Medium-3.5/04-set-claim-entries.md

Discussion
----------

Introduce functions validating and installing new claim requests.

1. Validation: validate the request's entries and the domain's limit.
2. Admission: check sufficient host and node capacity for the request.
3. Installation: install all claim counters atomically.

:c:func:`domain_validate_claim_request`
---------------------------------------

Performs validation:
validate the request's entries and the domain's limit.

- Validate all entries of the request
- Check for duplicates
- Bound check against max_pages
- Reject invalid targets
- Return appropriate error codes

Validation rejects requests exceeding :c:member:`domain.max_pages` and
other invalid requests while holding :c:member:`domain.page_alloc_lock`.

:c:func:`check_memory_for_claim_request`
----------------------------------------

Performs admission:
check sufficient host and node capacity for the request.

- Check host-wide capacity
- Check per-node capacity
- Protected by heap_lock

Admission checks capacity under the global :c:var:`heap_lock`:

.. literalinclude:: /../xen/common/page_alloc.c
	:language: C
	:start-at: claims can be satisfied
	:end-at: }
        :emphasize-lines: 4-8,10-13,23-26

:c:func:`domain_install_claims`
-------------------------------

Performs installation:
install all claim counters atomically.

- Install all claims atomically
- Update all counters
- Protected by heap_lock
- Return old claims array for caller to free

Installation applies the changes to the domain and the host,
before both locks are released, like the existing locking does.

.. literalinclude:: /../xen/common/page_alloc.c
	:language: C
	:start-at: static int domain_install_claims
	:end-at: claims = new_claims;
        :emphasize-lines: 9,16,20-26

:c:func:`domain_set_claims`

- Main entry point
- Coordinates validation and installation
- Handle memory allocation
- Handle errors properly

The added functions are not yet exposed; no other changes.

Review questions
----------------

Does the page-allocation lock cover every allocation in flight?
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**The suspicion.** Is holding :c:member:`domain.page_alloc_lock` through
validation and installation alone sufficient to include every allocated
page in :c:func:`domain_tot_pages()`?

**Disposition.** No, by the design of the allocator, allocation starts
without holding :c:member:`domain.page_alloc_lock` and only acquires it
when reaching assignment. It is the responsibility of the domain builder
to account for this window by claiming pages appropriately before allocation.

See :ref:`claiming-and-page-assignment` for details on the interaction
between claiming and page assignment.
