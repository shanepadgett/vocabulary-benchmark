# System Notes

Candidate benchmark product: B2B SaaS billing and support operations.

This domain has enough real workflow complexity to make agent discovery meaningful without requiring huge app surface. It also has naturally overlapping vocabulary, which makes naming quality important.

## Why This System

Billing/support systems contain product nouns that are easy to blur but operationally different:

- Account vs Customer vs User vs Contact
- Plan vs Price vs Subscription
- Invoice vs Invoice Line vs Payment
- Credit vs Refund vs Adjustment vs Discount
- Feature vs Entitlement
- Cancellation vs Downgrade vs Non-renewal

Poor vocabulary should force agents to inspect more implementation before understanding where change belongs. Strong vocabulary should give agents direct search handles from user request to code, tests, schema, and behavior.

## Product Surface Needed

The system should include enough connected capabilities to support realistic maintenance tasks.

### Accounts and Users

- account creation
- user invites
- billing contact
- support contact
- account status: active, delinquent, suspended, canceled

### Product Catalog

- plans
- prices
- billing intervals
- seat-based pricing
- retired prices that still apply to existing subscriptions
- feature definitions

### Subscription Lifecycle

- start subscription
- upgrade
- downgrade
- cancel immediately
- cancel at period end
- renew
- change seat count
- trial conversion

### Invoicing

- generate invoices for subscription periods
- invoice line items
- invoice statuses: draft, open, paid, void, uncollectible
- due dates
- account credit balance application
- invoice-issued notification/audit event

### Payments

- payment attempts
- success/failure handling
- retry failed payment
- delinquency after repeated failures
- receipt event

### Credits, Refunds, and Adjustments

- credit issued for future invoices
- refund issued against successful payment
- manual invoice adjustment
- reason/audit requirement
- approval threshold for support-driven money movement

### Support Operations

- billing support tickets
- ticket categories/reasons
- ticket timeline
- support approval workflow
- requests for credit, refund, or subscription change

### Entitlements

- entitlements granted from active subscription
- trial entitlements
- suspension disables premium entitlements
- downgrade changes entitlement timing based on policy

### Notifications and Audit Timeline

- invoice issued
- payment failed
- subscription changed
- credit issued
- refund issued
- account timeline aggregation
- support ticket timeline

## Benchmark Task Ideas

Task suite should include local changes, cross-context changes, terminology-sensitive fixes, persistence/API changes, and bugs. Tasks should be reusable across harnesses so the same product contract can test vocabulary, architecture locality, and language explicitness.

### Localized Tasks

- Add invoice status filter to account billing page/API.
- Add support ticket category for refund requested.
- Show billing contact on invoice detail.

### Cross-Context Tasks

- When payment fails 3 times, mark account delinquent and suspend entitlements.
- When subscription downgrades mid-cycle, create prorated credit for next invoice.
- When support approves refund, record refund and add ticket timeline event.

### Terminology-Sensitive Tasks

- Rename customer-facing “rebate” copy to “credit” without changing refund behavior.
- Prevent invoice adjustment from affecting account credit balance.
- Add required audit reason to manual credit issuance.

### Persistence/API Tasks

- Add canceled_at and cancellation_reason to subscription cancellation.
- Expose account credit balance in billing summary API.
- Ensure retired price still bills existing subscriptions.

### Bug Fix Tasks

- Credit applied twice when invoice regeneration runs.
- Refund incorrectly reduces next invoice balance.
- Downgrade removes entitlement immediately instead of at renewal.

## Open Design Questions

- How large should UI surface be versus API-only behavior?
- Which language/framework best balances realism and build speed?
- How many tasks are needed for credible statistical signal?
- Should hidden tests be same across variants or adapted to variant structure while preserving behavior?
- How aggressively should poor-vocabulary schema drift from product language?
