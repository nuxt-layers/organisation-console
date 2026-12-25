# Resources

The external documents this repository relies on. Other documents name these entries instead of linking outside the repository (ADR-0010). *Normative* entries bind the implementation; *Informative* entries do not.

## Governing architecture

Normative. Links follow the latest accepted revision on each default branch; no revision or release is pinned.

| Entry | Governs | Verified reference |
|---|---|---|
| Architecture instructions | Machine-assisted development entry point | [AGENTS.md](https://github.com/nuxt-layers/architecture/blob/master/AGENTS.md) |
| Development protocol | Development method and acceptance gates | [CONTRIBUTING.md](https://github.com/nuxt-layers/architecture/blob/master/CONTRIBUTING.md) |
| Declaration schemas | Manifest, infrastructure and toolchain shapes | [README.md](https://github.com/nuxt-layers/architecture/blob/master/schemas/README.md) |
| ADR-0010 | Documentation rules | [ADR-0010-documentation-style.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0010-documentation-style.md) |
| ADR-0012 | Composition, contract and dependencies | [ADR-0012-trivial-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0012-trivial-composition.md) |
| ADR-0013 | Toolchain | [ADR-0013-development-toolchain-baseline.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0013-development-toolchain-baseline.md) |
| Organisation Console design | Purpose, boundaries, behaviour and acceptance | [compositions-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/compositions/organisation-console/compositions-record.md) |
| Artefact definition | Design and contract division; declaration rules | [artefact-definition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/artefact-definition.md) |
| Responsibility boundaries | Ownership, positions and appointments | [responsibility-boundaries.md](https://github.com/nuxt-layers/architecture/blob/master/docs/architecture/responsibility-boundaries.md) |
| Composition standard | Public contributions and lifecycle | [composition-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/composition-standard.md) |
| Identity and access standard | Caller, permission and isolation rules | [identity-and-access-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/identity-and-access-standard.md) |
| Security standard | Security floor | [security-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/security-standard.md) |
| Privacy standard | Personal data | [privacy-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/privacy-standard.md) |
| Presentation standard | Screens, accessibility and review | [presentation-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/presentation-standard.md) |
| ADR-0009 | Headless use and optional presentation | [ADR-0009](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0009-headless-capability-layers.md) |
| ADR-0011 | Help and internationalisation resources | [ADR-0011](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0011-content-rich-text-help-and-internationalisation.md) |

## Shared repository resources

| Entry | Provides | Verified reference |
|---|---|---|
| Shared repository resources | Common instructions, Git, editor and Node configuration and the toolchain catalogue | [docs](https://github.com/nuxt-layers-test/development-tools/tree/master/docs) |

## Consumed public contracts

Normative for the matching feature. Each is the owner's current contract on its default branch; all are targets unless the owner states otherwise.

| Entry | Used for | Verified reference |
|---|---|---|
| Authentication | Verified caller and step-up | [CONTRACT.md](https://github.com/nuxt-layers/authentication/blob/master/CONTRACT.md) |
| Identity | Contexts and governance | [CONTRACT.md](https://github.com/nuxt-layers/identity/blob/master/CONTRACT.md) |
| Authorisation | Permissions and decisions | [CONTRACT.md](https://github.com/nuxt-layers/authorisation/blob/master/CONTRACT.md) |
| Error Normalisation | Error catalogue and projections | [CONTRACT.md](https://github.com/nuxt-layers/error-normalisation/blob/master/CONTRACT.md) |
| Clock | Current time | [CONTRACT.md](https://github.com/nuxt-layers/clock/blob/master/CONTRACT.md) |
| Audit | Evidence intake and query | [CONTRACT.md](https://github.com/nuxt-layers/audit/blob/master/CONTRACT.md) |
| Theme Manager | Semantic theme | [CONTRACT.md](https://github.com/nuxt-layers/theme-manager/blob/master/CONTRACT.md) |
| UI | Components | [CONTRACT.md](https://github.com/nuxt-layers/ui/blob/master/CONTRACT.md) |
| Configuration | Settings and selection | [CONTRACT.md](https://github.com/nuxt-layers/configuration/blob/master/CONTRACT.md) |
| Profile | Member names | [CONTRACT.md](https://github.com/nuxt-layers/profile/blob/master/CONTRACT.md) |
| Party | Party references | [CONTRACT.md](https://github.com/nuxt-layers/party/blob/master/CONTRACT.md) |
| Subscription | Commercial section | [CONTRACT.md](https://github.com/nuxt-layers/subscription/blob/master/CONTRACT.md) |
| Pricing | Commercial section | [CONTRACT.md](https://github.com/nuxt-layers/pricing/blob/master/CONTRACT.md) |
| Billing | Commercial section | [CONTRACT.md](https://github.com/nuxt-layers/billing/blob/master/CONTRACT.md) |
| Invoice | Commercial section | [CONTRACT.md](https://github.com/nuxt-layers/invoice/blob/master/CONTRACT.md) |
| Storage | Resources section | [CONTRACT.md](https://github.com/nuxt-layers/storage/blob/master/CONTRACT.md) |
| Publisher | Published documents | [CONTRACT.md](https://github.com/nuxt-layers/publisher/blob/master/CONTRACT.md) |
| Privacy | Disclosure constraints | [CONTRACT.md](https://github.com/nuxt-layers/privacy/blob/master/CONTRACT.md) |
| Legal Compliance | Qualified constraints | [CONTRACT.md](https://github.com/nuxt-layers/legal-compliance/blob/master/CONTRACT.md) |
| Workflow | Work section | [CONTRACT.md](https://github.com/nuxt-layers/workflow/blob/master/CONTRACT.md) |
| Notifications | Work section | [CONTRACT.md](https://github.com/nuxt-layers/notifications/blob/master/CONTRACT.md) |
| Reporting | Evidence section | [CONTRACT.md](https://github.com/nuxt-layers/reporting/blob/master/CONTRACT.md) |
| Search | Discovery | [CONTRACT.md](https://github.com/nuxt-layers/search/blob/master/CONTRACT.md) |
| Logging | Diagnostic intake | [CONTRACT.md](https://github.com/nuxt-layers/logging/blob/master/CONTRACT.md) |
| Observability | Signal intake | [CONTRACT.md](https://github.com/nuxt-layers/observability/blob/master/CONTRACT.md) |

Where an owner publishes no suitable contract yet, its conceptual design informs the interaction and no interface is assumed: [Membership](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/membership/capability-record.md), [Job](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/job/capability-record.md), [Employment](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/employment/capability-record.md), [Task](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/task/capability-record.md), [IAM Integration](https://github.com/nuxt-layers/architecture/blob/master/docs/compositions/iam-integration/compositions-record.md).

## External standards

Normative.

| Entry | Governs | Verified reference |
|---|---|---|
| RFC 2119 | Requirement words | https://www.rfc-editor.org/rfc/rfc2119 |
| RFC 8785 | Canonical JSON for digests | https://www.rfc-editor.org/rfc/rfc8785 |
| FIPS 180-4 | SHA-256 | https://csrc.nist.gov/pubs/fips/180-4/upd1/final |
| RFC 9457 | HTTP problem details | https://www.rfc-editor.org/rfc/rfc9457 |
| Semantic Versioning 2.0.0 | Versions | https://semver.org/spec/v2.0.0.html |
| WCAG 2.2 | Accessibility, level AA | https://www.w3.org/TR/WCAG22/ |
| OWASP ASVS 5.0 | Application security, level 2 and applicable level 3 | https://owasp.org/www-project-application-security-verification-standard/ |
| BCP 47 | Language tags | https://www.rfc-editor.org/info/bcp47 |

Informative.

| Entry | Use | Verified reference |
|---|---|---|
| Nuxt layers | Layer composition | https://nuxt.com/docs/4.x/getting-started/layers |
