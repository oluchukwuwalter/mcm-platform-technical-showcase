# MCM Platform — Multi-Tenancy and Organisation Isolation

## 1. Purpose

MCM is designed to serve multiple independent organisations through one centrally administered enterprise platform while preserving organisation-specific access boundaries.

## 2. Tenant model

An organisation onboarded to MCM is represented as a tenant. Platform-level administration manages the tenant lifecycle, while authorised organisation users work within the context of their own organisation.

## 3. Tenant lifecycle

The intended lifecycle is:

1. Organisation submits an application.
2. Application information is validated and reviewed.
3. The organisation selects an applicable subscription.
4. Required payment is completed and verified, unless a separately authorised non-trial waiver/free subscription applies.
5. The platform provisions or activates the organisation environment.
6. Authorised organisation users access the functions permitted by their subscription and roles.
7. Organisation records and metrics are made available to central analytics only through authorised, tenant-scoped processes.

## 4. Isolation requirements

The implementation should ensure that:

- users are associated with the correct organisation and role;
- API requests enforce organisation-level authorisation;
- queries and data operations are scoped to the authorised tenant;
- one organisation cannot retrieve or modify another organisation's restricted records;
- platform administrators have separately controlled platform-level permissions; and
- audit-relevant actions can be traced where audit logging is implemented.

## 5. Subscription entitlements

Subscription entitlements govern the features and limits available to each organisation. Current approved package rules include:

| Package | Member limit | Certificate templates | Minimum annual commitment | Custom domain | Custom organisational email |
|---|---:|---:|---:|---|---|
| Starter | 100 | 1 | ₦500,000 | Included | Not included |
| Professional | 2,000 | 1 | ₦1,000,000 | Included | Included |
| Enterprise | Unlimited | 5 | ₦2,000,000 | Included | Included |

All plans require at least one member. These are product rules; verify that the current application enforces each entitlement before claiming enforcement is complete.

## 6. NAPPMED

NAPPMED is an existing MCM subscribing organisation and user. Its existing membership system and database are subject to a controlled, auditable integration approach. Tenant-scoped metrics should be associated with the NAPPMED tenant without compromising the independence, integrity or security of its existing production records.

## 7. Verification checklist

Before describing tenant isolation as production-ready, verify:

- cross-tenant API access tests;
- role and permission tests;
- tenant-scoped database query behaviour;
- organisation provisioning and deactivation controls;
- subscription entitlement enforcement; and
- audit and monitoring coverage.
