# Fulfilled order walkthrough

This fictional walkthrough follows the original purchase of Example Fiber 500 for Example Fiber Household. All identifiers and events are synthetic.

1. Read the customer: `/tmf-api/customer/v5/customer/customer-001` or `/tmf-api/customerManagement/v4/customer/customer-001`.
2. Read the ordered offering: `/productCatalogManagement/v5/productOffering/product-offering-001` or `/tmf-api/productCatalogManagement/v4/productOffering/product-offering-001`.
3. Read the completed product order: `/tmf-api/productOrderingManagement/v5/productOrder/product-order-001` or `/tmf-api/productOrderingManagement/v4/productOrder/product-order-001`.
4. Follow the inventory records `product-001` and, where published, `service-001`. Scenario metadata lists the verified projections and any omitted optional relationships.

The order is recorded as created at 2026-10-15 09:00 UTC and completed at 2026-10-15 11:30 UTC. The same household later appears in `/scenarios/support-fiber-outage`. Public POST, PATCH, PUT, and DELETE still return fixed mock responses and do not create or complete orders.
