.. SPDX-License-Identifier: CC-BY-4.0

XEN_DOMCTL_get_memory_claims
****************************

.. c:macro:: XEN_DOMCTL_get_memory_claims

  Retrieve the current host-wide and per-node claims of a domain.

  As :c:func:`xc_domain_get_memory_claims` is a thin wrapper around
  the hypercall, it follows the hypercall's semantics for querying
  and retrieving memory claims.

C API by libxenctrl
-------------------

.. c:function:: int xc_domain_get_memory_claims(xch, domid, claims, nr_claims)

   Retrieve the current claims. ``*nr_claims`` is the buffer capacity on input
   and the number of entries on output.

   If the buffer is too small, the call fails with ``ENOBUFS`` and updates the
   required count without modifying the entries.

   Passing zero capacity and a ``NULL`` buffer queries the count:
   this succeeds only when there are no claims, otherwise it returns
   ``ENOBUFS`` with the required count. Capacity above the maximum number of
   nodes plus one is clamped by Xen.

   The result is one snapshot, not a reservation of the queried entries.
   Claims can change between a count query and retrieval, so callers must
   handle another ``ENOBUFS``. The libxenctrl wrapper copies entries back only
   on success; it does not expose a partial bounce buffer on failure.

   Querying claims requires control-domain privilege under dummy XSM.
   Under FLASK, querying claims requires ``domain:getdomaininfo``.

   See :ref:`designs/claims/installation:Claim request` for the claim entry
   structure.
