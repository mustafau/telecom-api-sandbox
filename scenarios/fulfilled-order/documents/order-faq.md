# Fulfilled order FAQ

**What was ordered?** Example Fiber 500 for the fictional Example Fiber Household.

**Did the order complete?** Yes. The fixed scenario records `product-order-001` as completed at 2026-10-15 11:30 UTC.

**Is this a live order system?** No. The sandbox serves schema-checked synthetic reads. It does not provision products or persist new orders.

**How does this relate to the outage demo?** The fulfilled order uses the same customer, offering, product, and service records later used by the fiber-outage scenario. Shared routes keep those published IDs. The v5 product-order projection may omit optional related-party and product references when the pinned schemas reject them; scenario metadata records those omissions.
