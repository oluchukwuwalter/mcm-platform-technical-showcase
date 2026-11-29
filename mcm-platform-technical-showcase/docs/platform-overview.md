# MCM Platform — Product Overview

## Product

**MCM (Membership and Certification Management)** is an enterprise software platform developed by Multisims Technologies Ltd. for organisations that need digital membership administration, certification management and verification.

## Product model

MCM is designed as a subscription-based, multi-tenant SaaS platform. Multisims Technologies Ltd. operates the central platform. Independent subscribing organisations use organisation-specific environments and access functionality according to their applicable subscription entitlements.

## Main capability areas

- Organisation applications, onboarding and provisioning.
- Subscription plans, billing and entitlement management.
- Organisation-specific membership administration.
- Certificate management and verification.
- Central platform administration.
- Organisation-level dashboards and tenant-scoped reporting.

The list describes the platform's intended capability areas. The implementation status of each capability should be confirmed against the relevant production release before it is described as operational.

## Organisational example: NAPPMED

The National Association of Patent Medicine and Proprietary Dealers in Nigeria (NAPPMED) is an existing MCM subscribing organisation and user. NAPPMED's use of the platform is an example of MCM being applied to the membership and certification requirements of an independent organisation.

NAPPMED has an existing production membership application and database. The planned/ongoing connection of relevant NAPPMED records and metrics to MCM's central administrative analytics must be treated as a controlled integration activity. It should not be described as a completed migration unless the migration or integration has been completed and verified.

## Technology

The MCM implementation context includes:

- Backend: Python, Django and Django REST Framework.
- Data store: PostgreSQL.
- Frontend: Next.js, React and TypeScript.
- API communication: REST APIs.
- Authentication: JWT-based authentication.
- Deployment: cloud-hosted services.

Confirm versions and deployed components against the relevant project configuration before publishing version-specific claims.

## Repository scope

This public repository is a technical showcase containing only material approved for public disclosure. It is not represented as the complete production codebase. The original production repository and its historical development records are maintained separately.

The creation date of this showcase repository is not the commencement date of the MCM product.
