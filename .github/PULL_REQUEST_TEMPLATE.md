<!-- AUTO-JIRA -->

## Summary
What changed and why (2-3 sentences max):

## Change Type (use [x] to apply)
- [ ] Schema / data migration
- [ ] API contract change (request/response/path)
- [ ] Config / infra change
- [ ] Business logic
- [ ] Library upgrade
- [ ] Refactor only

## Test Plan
What did you test and how?

## Dependencies & Deployment
- Services that must deploy before this:
- DB migrations required? (if yes, link DevOps ticket):
- Deploy window (IST 24h): Start: / End:
- Rollback trigger and steps:

## Observability
- Endpoints/APIs to monitor:
- Datastores to monitor (if any):
- Dashboard/alert links:

## Downstream Impact
- Does this change throughput on any upstream API call?
- Does this break or modify a contract consumed by another service?
- New endpoint(s) added? Confirm auth coverage (annotation-based or inherited from a global filter) and clear any auto-applied `missing-auth` label.

<!-- Emergency? Link the Datadog incident here: -->
