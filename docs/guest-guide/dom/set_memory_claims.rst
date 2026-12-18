.. SPDX-License-Identifier: CC-BY-4.0

XEN_DOMCTL_set_memory_claims
****************************

.. c:macro:: XEN_DOMCTL_set_memory_claims

 Sets host-wide and per-node memory claims for a domain during its creation
 phase. Claims protect the reserved memory from allocations that cannot
 redeem them. Claims reserve capacity, not particular pages, contiguous
 extents, or memory satisfying every allocation-zone restriction.

 As :c:func:`xc_domain_set_memory_claims` is a thin wrapper around
 the hypercall, it follows the hypercall's semantics for querying
 and retrieving memory claims.

C API by :term:`libxenctrl`
---------------------------

.. c:function:: int xc_domain_set_memory_claims(xch, domid, claims, nr_claims)

   Set host-wide and per-node claims before domain creation finishes.
   The domain must have no outstanding claims.
   A call with ``nr_claims == 0`` releases all claims of the domain.

   The caller must serialize claim installation with allocations for the
   domain, including completion of any allocation continuation.
   The public header documents the :term:`hypercall`'s error codes.

   It passes an array of ``struct xen_domctl_memory_claims``, each entry
   specifies a claim on a particular NUMA node or host-wide.

   Already allocated pages plus the requested claims must fit within
   :c:member:`domain.max_pages`. Node targets are physical host NUMA node IDs,
   not guest vNUMA IDs.
   Installation is rejected when :c:member:`domain.creation_finished` is set.

   See :ref:`designs/claims/installation:Claim request` for the claim entry
   structure and :doc:`/designs/claims/installation` for the installation
   rules and :doc:`/designs/claims/protection` for allocator behavior.

   Setting claims requires control-domain privilege under dummy XSM.
   Under FLASK, setting claims requires ``domain2:setclaim``.

C API usage example
~~~~~~~~~~~~~~~~~~~

The example installs a host-wide claim and a per-node claim. Claim entries
must be unique, request at least one page, and have zero padding. A second
non-empty set cannot replace the first; pass an empty array to release claims.

.. code-block:: C

    #include <xenctrl.h>

    int install_example_claims(xc_interface *xch, uint32_t domid)
    {
        const xen_domctl_memory_claim_t claims[] = {
            { .pages = 1024, .target = 0 },
            { .pages = 512, .target = XEN_DOMCTL_MEMORY_CLAIM_TARGET_HOST },
        };
        uint32_t nr_claims = sizeof(claims) / sizeof(claims[0]);

        return xc_domain_set_memory_claims(xch, domid, claims, nr_claims);
    }

The domain builder then populates the domain's physmap and completes the
remaining domain-build steps. It can release any outstanding claims with
``xc_domain_set_memory_claims(xch, domid, NULL, 0)``, including on a failed
build before destroying the domain. This helper does not populate or unpause
the domain.

Call sequence diagram
---------------------

 The following sequence diagram illustrates the call flow for setting and
 redeeming claims during a domain build:

 .. mermaid:: DOMCTL_claim_memory-seqdia.mmd
   :caption: Sequence diagram: Call flow for claiming memory for a domain

Claim workflow
--------------

 This diagram illustrates a workflow for claiming and populating memory:

 .. mermaid:: DOMCTL_claim_memory-workflow.mmd
   :caption: Workflow diagram: Claiming and populating memory for a domain

Used functions & data structures
--------------------------------

 This diagram illustrates the key functions and data structures involved in
 installing claims via the set/get memory claims domctls:

 .. mermaid:: DOMCTL_claim_memory-data.mmd
   :caption: Diagram: Function and data relationships for installing claims
