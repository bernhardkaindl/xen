Patch 5: Expose claim installation
==================================

Add the ``XEN_DOMCTL_set_memory_claims`` operation.

The handler authorizes the operation and copies input into private storage,
so validation and installation use the same entries, then invokes the set
or release path. Under FLASK, it reuses the existing ``setclaim`` permission.

.. mdinclude:: Mistral-Vibe/Mistral-Medium-3.5/05-add-domctl-set.md

Discussion
----------

Adds :c:func:`set_memory_claims`
for the ``XEN_DOMCTL_set_memory_claims`` operation. It:

- Validates pad field is zero
- Handles releasing all claims of a domain if requested by calling
  :c:func:`domain_set_outstanding_pages` with ``@pages == 0``
- Rejects with ``-EOPNOTSUPP`` if LLC coloring is enabled
- Rejects with ``-ESRCH`` if domain is dying [1]_
- Rejects with ``-E2BIG`` if nr_claims exceeds ``MAX_NUMNODES + 1``
- Rejects with ``-EEXIST`` if domain creation is finished
- Allocates bounce buffer for guest array
- Copies from guest and validates
- Calls :c:func:`domain_set_claims()`
- Frees bounce buffer

Code of the function:

.. literalinclude:: /../xen/common/domctl.c
	:language: C
	:start-at: set_memory_claims
	:end-at: return ret

.. [1] The ``domctl`` lock serializes installation with domain
   destruction and finishing domain creation.