# MCM Platform — System Architecture

## 1. Architectural purpose

MCM is designed as a central enterprise SaaS platform through which multiple independent organisations can subscribe to and use membership and certification management services. The architecture separates central platform responsibilities from organisation-specific operations.

## 2. Logical architecture

The platform can be understood as the following logical layers:

1. **Presentation layer** — public-facing pages and authenticated interfaces for platform administrators and organisation users.
2. **API/application layer** — Django and Django REST Framework services implementing account, organisation, application, document, membership and billing workflows.
3. **Identity and access-control layer** — authentication and role/permission checks governing access to platform and organisation functions.
4. **Subscription and provisioning layer** — subscription selection, payment/verification and entitlement checks that govern organisation activation and access.
5. **Data layer** — PostgreSQL-backed application data, with organisation-scoped access controls and records.
6. **Analytics/administration layer** — central administrative views and tenant-scoped metrics, subject to the implemented integration and reporting pipelines.

This is a logical description. It should be updated if the deployed implementation uses a materially different component boundary or service topology.

## 3. Central platform responsibilities

The central MCM environment is responsible for platform-level functions such as:

- managing platform administration;
- receiving and processing organisation applications;
- managing subscription plans and entitlements;
- controlling organisation provisioning and activation;
- administering platform-wide configuration; and
- presenting central operational information where the relevant data integration is implemented.

## 4. Organisation-specific responsibilities

A subscribing organisation operates within its designated organisational environment. Depending on its subscription and enabled functionality, its users may manage:

- organisation profile and settings;
- member records and membership workflows;
- certificates and verification information; and
- organisation-level operational reporting.

Organisation users should only access records and functions authorised for their organisation and assigned roles.

## 5. Subscription and provisioning principle

MCM does not provide a trial subscription. Organisation activation and provisioning require the applicable paid subscription/payment to be completed and verified, unless a separately authorised administrative waiver or free subscription is explicitly approved. Subscription entitlements determine the features and limits available to the organisation.

## 6. NAPPMED context

NAPPMED is an existing subscribing organisation and user of MCM. It also has an existing production membership application/database. The connection of relevant legacy records and operational metrics to MCM's central administrative analytics is a controlled integration concern. The existing NAPPMED production system should remain independently managed until an approved migration or integration plan is executed and validated.

## 7. Security and tenant boundaries

The architecture must enforce authentication, role-based permissions and organisation-level data boundaries. Public showcase material must not contain credentials, secrets, personal data, production database exports, private endpoints or confidential operational details.

## 8. Implementation-status discipline

This document describes the logical architecture and product rules. Before publication, mark each component as **implemented**, **in progress** or **planned** based on the current code and production evidence. Do not represent a planned integration, dashboard, workflow or control as operational until it has been tested and deployed.
