# Organisation Console public contract

| Item | Value |
|---|---|
| Package | `@nuxt-layers/organisation-console` |
| Capability | `OrganisationConsole`, presentation composition; owns no information |
| Contract | `1.0.0-target` (compatibility 1) |
| Package version | `0.1.0-target` |
| Status | Target contract. Not implemented, released or verified; the package cannot yet be installed |

This document says how to call Organisation Console (the Console). It is the only document a consumer, mock or implementation needs for integration. **Must** is mandatory, **should** recommended and **may** optional.

The Console gives an authorised person a workspace for one organisational context at a time, composes summaries read from the services that own them, and lets the person choose a release-provided organisational *archetype*. It is not an administration back end:

- It stores nothing. It has no database, cache database, queue, worker or event.
- It never accepts or forwards a domain command payload. Owners' screens and operations perform owners' actions.
- Its only authoritative change is an archetype selection, submitted to Configuration.
- An archetype, suggestion, role, parent group, payment or entitlement never grants access.

## 1. Install

```json
"@nuxt-layers/organisation-console": "github:nuxt-layers/organisation-console#master"
```

| Import | Gives | Depends on |
|---|---|---|
| `@nuxt-layers/organisation-console/definitions` | Definition types and pure functions (§4.2) | Nothing: no Nuxt, network, caller or provider |
| `@nuxt-layers/organisation-console` | All types, `composeOrganisationConsole`, the permission, error, event and log declarations | Error Normalisation 1 |
| `@nuxt-layers/organisation-console/sources` | Adapters over owners' published services (§3.3) | Types of the owners used |
| `@nuxt-layers/organisation-console/settings` | `selectionSettingContribution` (§2.2) | Configuration 2 |
| The package as a Nuxt layer | HTTP routes, screens, components, help and messages | Workspace mode |

No other import path is public.

| Mode | Use | Needs |
|---|---|---|
| `definition` | Resolve, validate, export and preview definitions | Nothing. Import `/definitions` only; no composition call |
| `protected` | Typed operations and HTTP routes, without screens | Caller and Access ports, Clock, a context session port, Identity reads, Error Normalisation, Audit |
| `workspace` | `protected` and screens | The above, Theme Manager and UI |

```ts
// nuxt.config.ts — workspace mode
export default defineNuxtConfig({
  extends: ['@nuxt-layers/ui', '@nuxt-layers/theme-manager', '@nuxt-layers/organisation-console']
})
```

```ts
// server/plugins/organisation-console.ts — the only Console wiring
import { composeOrganisationConsole } from '@nuxt-layers/organisation-console'
import { auditEvidence, configurationSource, identityContexts } from '@nuxt-layers/organisation-console/sources'

export default defineNitroPlugin((nitro) => {
  const organisationConsole = composeOrganisationConsole({
    mode: 'workspace',
    installationId: useRuntimeConfig().installationId,
    host: {
      caller: resolveCaller, access: decide, clock: systemClock, session: contextSession,
      contexts: identityContexts({ service: getIdentitySelf(), context: identityAuthority }),
      evidence: auditEvidence({ submit: audit.submit })
    },
    releases: [officeContribution],          // §4.1; may be empty
    inventory: installedContracts,           // §4.1
    sources: {                               // §3.3; all optional
      configuration: configurationSource({ changes: getConfigurationChanges(), subject: configurationSubject })
    }
  })
  nitro.hooks.hook('close', () => organisationConsole.shutdown())
})
```

The names on the right of each property are the host's provider functions. All host wiring for the Console, including its ports, fits within 50 lines. There is no infrastructure to provision.

## 2. Settings

### 2.1 Settings namespace

Namespace `organisation-console`, schema version 1. Configuration owns applied values. Precedence, lowest first: release default; then the effective group or organisation value under Configuration's scope precedence. Host composition input (`features.sections`) is a ceiling no value can exceed. A personal preference affects display only. No setting grants access.

| Key | Type | Default | Scope and rule |
|---|---|---|---|
| `organisation-console.enabled` | boolean | `true` when composed | Platform. `false`: every operation answers `access-denied`; owners keep working |
| `organisation-console.enabled-sections` | unique list of section ids, at most 32 | all composed sections | Tenant, group. Within the host ceiling. In workspace mode `overview` and `contexts` cannot be removed |
| `organisation-console.default-section` | section id | `overview` | Tenant, group, account. Falls back to `overview` when not currently permitted |
| `organisation-console.page-size` | integer 10–100 | `25` | Tenant, group, account |
| `organisation-console.show-optional-summaries` | boolean | `true` | Tenant, group, account. Discloses nothing extra |
| `organisation-console.archetype-selection` | `SelectionValue` | absent | Tenant, group. No automatic default |

```ts
interface SelectionValue {
  definitionId: string
  version: string
  digest: string                               // §4.1
  overrides: Record<string, FieldValue>        // only fields with overridable: true
}
```

Missing display settings use the release default. An invalid stored selection is reported `unavailable` and is corrected only by a new authorised selection. Route base, providers and audience are composition inputs, not tenant settings. There are no secrets.

### 2.2 Registering the settings

```ts
import { selectionSettingContribution } from '@nuxt-layers/organisation-console/settings'

export declare function selectionSettingContribution(input: {
  releases: readonly ReleaseContribution[]
  inventory: ContractInventory
  now: () => string
}): readonly ConfigurationSettingDeclaration[]    // Configuration's type
```

The host registers the returned declarations with Configuration. Each has `owner: 'organisation-console'`, `version: 1`, `visibility: 'members'`, `sensitivity: 'organisational'` and `risk: 'low'`, except `enabled` and `archetype-selection`, which are `'medium'`. Keys with account scope set `accountOperational: true`. The declaration for `archetype-selection` validates every change, including one made through Configuration's own API, and refuses it unless: the exact id and version resolve in `releases`; the digest matches; the definition is compatible with `inventory`, not retired and within its effective dates; and every override names an overridable field and satisfies it. The validator is pure, calls no protected Console operation and has no side effect. **A host must not register a different schema or validator for these keys.**

## 3. Host passes

```ts
interface ConsoleComposition {
  mode: 'protected' | 'workspace'
  installationId: string                       // the verified installation
  host: ConsoleHostPorts
  releases: readonly ReleaseContribution[]
  inventory: ContractInventory
  sources?: ConsoleSources
  features?: {
    sections?: readonly string[]               // ceiling; default every composed section
    routeBase?: string                         // default '/organisation-console'
    apiBase?: string                           // default '/api/organisation-console/v1'
    settings?: Partial<Record<string, string | number | boolean | readonly string[]>>
  }
}

export declare function composeOrganisationConsole(input: ConsoleComposition): ConsoleHandle

export declare class ConsoleCompositionError extends Error {
  readonly code: 'declaration-conflict' | 'invalid-input' | 'incompatible-definition'
  readonly issues: readonly Issue[]
}

interface ConsoleHandle {
  readonly operations: ConsoleOperations       // §4.3
  readonly permissions: readonly PermissionDefinition[]       // Authorisation's type; §5
  readonly events: readonly ConsoleEventDeclaration[]         // §4.7; register with Audit
  readiness(): readonly FeatureReadiness[]
  shutdown(): Promise<void>
}

interface FeatureReadiness {
  featureId: string                            // section id, or 'selection'
  state: 'ready' | 'degraded' | 'unavailable'
  safeReasonKey?: string
}
```

`composeOrganisationConsole` is synchronous, deterministic and idempotent for equal input, and grants nothing. It must run only in trusted server code. It registers the handle for the layer's routes and screens; a second call with different input in one process throws. It throws `ConsoleCompositionError`, and serves nothing, when:

- a required port for the mode is missing;
- two releases give different content for one definition id and version, or one section id, action id or route (identical duplicates are merged);
- a destination is not a host-relative path or a named component;
- a limit in §4.1 is exceeded, or a schema version is unsupported.

`features.settings` supplies host values for the §2.1 keys other than the selection. It is the only source of them when no Configuration source is bound, and `organisation-console.enabled: false` there cannot be overridden.

A missing optional source makes only its own features `unavailable`. `shutdown` refuses new requests, cancels outstanding reads and discards state; owners' pending work continues. The pure functions need no lifecycle.

### 3.1 Required ports

The Caller, Access and Clock ports are the platform's shared shapes.

```ts
interface ConsoleHostPorts {
  caller(event: unknown): Promise<Caller | null>     // null: not signed in
  access(caller: Caller, action: string, resource: string)
    : Promise<{ allowed: boolean; reason: string }>
  clock: { now(): string }                           // UTC ISO 8601
  session: ContextSessionPort
  contexts: ContextDirectoryPort
  evidence: EvidencePort
  diagnostics?: DiagnosticsPort
}

interface Caller {
  tenantId: string
  subjectId: string | null
  assurance: unknown                                 // passed through unread
}
```

- **Access.** `resource` is `<resourceType>:<governing group id>`, for example `organisation-console.archetype:grp_7`. A rejected promise means *unavailable* and fails closed. `reason` `step-up-required` maps to `assurance-required`; every other refusal maps to `access-denied`, or to `scope-denied` for a context. No port may turn a failed or uncertain decision into `allowed: true`.
- **Tenant.** A person may have contexts in several tenants. The `tenantId` of the `Caller` passed to `access` is the tenant of the resource being judged. The port must verify the subject's standing there and never treat the value as proof of it.
- **Subject.** A `null` caller or `subjectId` answers `authentication-required`.
- **Clock.** Every time the Console judges comes from this port, never a browser.

```ts
interface ContextSessionPort {                       // the host session owns the selection
  read(event: unknown): Promise<ActiveSelection | null>
  replace(event: unknown, expectedEpoch: string | null, next: { tenantId: string; groupId: string } | null)
    : Promise<{ ok: true; selection: ActiveSelection | null } | { ok: false }>
}
interface ActiveSelection { tenantId: string; groupId: string; epoch: string }
```

`replace` must be an atomic compare-and-set that issues a new, never reused `epoch`. `{ ok: false }` means `expectedEpoch` is stale.

```ts
interface ContextDirectoryPort {                     // Identity's permitted organisational contexts
  list(event: unknown, page: PageRequest): Promise<PageResult<ContextCandidate>>
  get(event: unknown, ref: { tenantId: string; groupId: string }): Promise<ContextCandidate | null>
}
interface ContextCandidate {
  tenantId: string
  groupId: string
  groupKind: 'standard' | 'personal'
  organisationRef?: string
  displayLabel?: string
}
```

The port returns only contexts in which the signed-in person has current standing. The Console never offers a `personal` group. It tests `organisation-console:view` on every candidate before returning it. `get` returns `null` for an unknown or unpermitted context alike. A port built on Identity uses its `me`, group and membership queries.

```ts
interface EvidencePort {                             // Audit evidence intake
  record(event: unknown, evidence: ConsoleEvidence): Promise<{ status: 'accepted' | 'pending' | 'rejected' | 'uncertain' | 'unavailable' }>
}
interface ConsoleEvidence {
  sourceEventId: string
  type: ConsoleEventType                             // §4.7
  schemaVersion: 1
  installationId: string; tenantId: string; groupId: string
  actorId: string | null
  resource?: { owner: string; type: string; id?: string }   // id omitted when concealed
  outcome: 'attempted' | 'denied' | 'authorised' | 'pending' | 'committed' | 'failed'
  occurredAt: string
  correlationRef: string
  policyRef?: string
}
interface DiagnosticsPort {
  log?(entry: { code: ConsoleLogCode; severity: 'info' | 'warning' | 'error'; operation: string; sectionId?: string; correlationRef: string; elapsedMs?: number; outcomeClass?: string }): void
  record?(metric: string, value: number, labels?: Record<string, string>): void
}
```

Where §4.7 requires evidence, the Console proceeds only on `accepted`, or `pending` when the host's authorised evidence policy treats it as durably assured; otherwise it answers `provider-unavailable`. Diagnostics failures are ignored and change no outcome.

### 3.2 Request identity

`event` is the server request (an h3 event in the layer; any host value for headless callers). The Console passes it unread to ports and sources. No caller, tenant, group or permission supplied by a client is authority.

### 3.3 Sources

Each source is optional. The Console owns the adapter from an owner's published service to the shapes below; the host passes that service and a function that establishes the owner's request context. **A host maps no owner result.**

```ts
interface ConsoleSources {
  configuration?: ConfigurationSource
  sections?: Partial<Record<SourceId, SectionSource>>
  constraints?: Partial<Record<'privacy' | 'legal-compliance', ConstraintSource>>
}

interface ConstraintSource {
  resolve(event: unknown, request: {
    scope: ConsoleScope; sectionId: string; action: ActionDescriptor; resourceRef?: string
    at: string; correlationId: string
  }): Promise<SourceAnswer<readonly SourceFact[]>>
}

// `change` must be idempotent on requestId, compare expectedRevision, and answer a repeat with the first outcome.
interface ConfigurationSource {
  read(event: unknown, scope: ConsoleScope): Promise<SourceAnswer<{
    selection: SelectionValue | null
    revision: string | null                    // Configuration's digest of the stored selection; null when unset
    effectiveAt: string | null
    provenance: string
    settings: Record<string, unknown>          // §2.1 keys
  }>>
  change(event: unknown, request: {
    scope: ConsoleScope
    set: SelectionValue
    expectedRevision: string | null
    requestId: string                          // UUID; the idempotency key
    correlationRef: string
  }): Promise<ConfigurationOutcome>
  status(event: unknown, scope: ConsoleScope, operationRef: string): Promise<ConfigurationOutcome>
}

interface ConfigurationOutcome {
  status: 'applied' | 'pending' | 'rejected' | 'cancelled' | 'expired' | 'conflicted' | 'unknown'
  operationRef?: string                        // Configuration's changeId
  revision?: string
  procedureRef?: string
  reason?: 'unauthenticated' | 'forbidden' | 'insufficient-assurance' | 'validation-failed'
    | 'values-changed' | 'idempotency-conflict' | 'procedure-required' | 'unavailable' | 'capacity-exceeded'
}

type SourceAnswer<T> =
  | { status: 'ok'; value: T; asOf: string }
  | { status: 'denied' | 'unavailable' }

type SourceId =
  | 'authentication' | 'identity' | 'authorisation' | 'profile' | 'party' | 'membership' | 'job' | 'employment'
  | 'subscription' | 'pricing' | 'billing' | 'invoice' | 'storage' | 'publisher' | 'privacy' | 'legal-compliance'
  | 'workflow' | 'task' | 'notifications' | 'audit' | 'reporting' | 'search' | 'iam-integration'

interface SectionSource {
  read(event: unknown, request: {
    scope: ConsoleScope; sectionId: string; page: PageRequest; signal: AbortSignal; correlationRef: string
    organisationRef?: string                   // of the active context, when known
  }): Promise<SourceAnswer<SourceProjection>>
}

interface SourceProjection {
  facts: readonly SourceFact[]
  nextCursor?: string
  hasMore: boolean
  coverage?: string
  actions?: readonly string[]                  // declared actionIds the source currently permits
  constraints?: Record<string, readonly SourceFact[]>   // by actionId
}
```

A source must apply its owner's current permissions and disclosure rules to the signed-in person, return only permitted values, honour `signal`, and answer `unavailable`, never an empty result, when it cannot tell. The Console cannot widen what a source returns. A source must not invoke a command, quota admission or reconciliation to answer a read.

The adapters, from `/sources`:

```ts
interface SourceRequest { scope: ConsoleScope; purpose: string; correlationId: string; deadline: string }
interface Bound<Service, Context> {
  service: Service                                   // the owner's published service
  context(event: unknown, request: SourceRequest): Promise<Context | null>   // null: denied
}

export declare function configurationSource(input: {
  changes: ReturnType<typeof getConfigurationChanges>
  subject(event: unknown): Promise<ConfigurationSubject | null>
}): ConfigurationSource
export declare function identityContexts(input: Bound<ReturnType<typeof getIdentitySelf>, Authority>): ContextDirectoryPort
export declare function auditEvidence(input: { submit: ReturnType<typeof createAudit>['submit'] }): EvidencePort
export declare function identitySource(input: Bound<ReturnType<typeof getIdentityMemberships>, Authority>): SectionSource
export declare function subscriptionSource(input: Bound<Pick<SubscriptionService, 'listSubscriptions'>, SubscriptionContext>): SectionSource
export declare function billingSource(input: Bound<Pick<BillingService, 'listArrangements'>, RequestContext>): SectionSource
export declare function invoiceSource(input: Bound<Pick<InvoiceService, 'listDocuments'>, InvoiceContext>): SectionSource
export declare function storageSource(input: Bound<Pick<StorageService, 'usage'>, StorageContext>): SectionSource
export declare function workflowSource(input: Bound<Pick<WorkflowService, 'listCases'>, CallContext>): SectionSource
export declare function notificationsSource(input: { inbox(event: unknown, limit?: number): Promise<Inbox> }): SectionSource
export declare function reportingSource(input: Bound<Pick<ReportingService, 'listRuns'>, ContextSelector>): SectionSource
export declare function auditSource(input: { query: ReturnType<typeof createAudit>['query'] }): SectionSource
export declare function authorisationSource(input: Bound<Pick<AuthorisationService, 'listAssignments'>, AuthorisationCall>): SectionSource
export declare function profileSource(input: Bound<Pick<ProfileService, 'findGroupMemberNames'>, ProfileContext>): SectionSource
export declare function partySource(input: Bound<Pick<PartyService, 'getParty'>, PartyContext>): SectionSource
export declare function pricingSource(input: Bound<Pick<PricingService, 'listQuotes'>, PricingCaller>): SectionSource
export declare function publisherSource(input: {
  listPublishedDocuments: typeof listPublishedDocuments
  query(event: unknown, request: SourceRequest): Promise<PublisherListingQuery | null>   // site, type and viewer
}): SectionSource
export declare function searchSource(input: Bound<Pick<SearchService, 'query'>, SearchCall>): SectionSource
export declare function privacyConstraints(input: Bound<Pick<PrivacyService, 'resolveDisclosure'>, PrivacyContext>): ConstraintSource
export declare function legalConstraints(input: Bound<Pick<BookingLegalFacet, 'getQualifiedConstraints'>, LegalContext>): ConstraintSource

// Reads whose owners have not yet published them: see "Required owner reads".
export declare function membershipSource<C>(input: Bound<{ listMembers: OwnerList<C, MemberRow> }, C>): SectionSource
export declare function jobSource<C>(input: Bound<{ listPositions: OwnerList<C, PositionRow> }, C>): SectionSource
export declare function employmentSource<C>(input: Bound<{
  listEngagements: OwnerList<C, EngagementRow>; listAssignments?: OwnerList<C, AssignmentRow> }, C>): SectionSource
export declare function taskSource<C>(input: Bound<{ listMyWork: OwnerList<C, TaskRow> }, C>): SectionSource
```

The capitalised owner types are those of the owner's contract (entries in the consumed public contracts). A name here prefixed with an owner's name, such as `SubscriptionContext`, `AuthorisationCall` or `PartyService`, is that owner's type, which its own contract may name without the prefix (`Context`, `Call`, `Service`).

**Required owner reads.** Membership, Job, Employment and Task design these reads but publish no TypeScript for them. The Console requires the shape below; the owner's contract must supply it or a compatible facet before the feature can be composed. A mock implements it directly.

```ts
type OwnerList<Context, Row> = (context: Context, query: { cursor?: string; limit: number; search?: string }) => Promise<
  | { status: 'ok'; rows: readonly Row[]; nextCursor?: string; coverage: 'complete' | 'partial' | 'unknown'; asOf: string }
  | { status: 'denied' | 'unavailable' }>

interface Row { id: string; revision?: string; from?: string; until?: string }
interface MemberRow extends Row { standing?: string; level?: string }
interface PositionRow extends Row { title?: string; state?: string }
interface EngagementRow extends Row { category?: string; status?: string; positionRef?: string }
interface AssignmentRow extends Row {
  subjectRef: string; positionRevision?: string; competentAuthority: string; direction?: string; standing: string
}
interface TaskRow extends Row { title?: string; status?: string; dueGroup?: string; dueAt?: string }
```

`context` for these carries the tenant and group the person was checked for; the owner applies its own permission (`membership.read` or `self.read`, `job.read`, Employment `read`, `tasks:view`).

`identityContexts` supplies the `contexts` port from the signed-in person's own memberships and groups, and `auditEvidence` the `evidence` port from Audit intake. For these two, `request.scope` carries the installation with empty tenant and group until a context is chosen. A host writes neither port.

| Adapter | Section | `factKind` | `value` members, where the owner discloses them |
|---|---|---|---|
| `identitySource` | people | `identity.membership` | `kind`, `state`, `standing` |
| `subscriptionSource` | commercial | `subscription.agreement` | `phase`, `evidenceStatus` |
| `billingSource` | commercial | `billing.arrangement` | `state` |
| `invoiceSource` | commercial | `invoice.document` | `type`, `direction`, `state`, `fiscalNumber`, `issuedAt` |
| `storageSource` | resources | `storage.usage` | `liveBytes`, `liveObjects`, `reservedBytes` |
| `workflowSource` | work | `workflow.case` | `kind`, `state`, `action`, `dueAt` |
| `notificationsSource` | work | `notifications.notice` | `title`, `purpose`, `readAt` |
| `reportingSource` | evidence | `reporting.run` | `state`, `certainty`, `requestedAt` |
| `auditSource` | evidence | `audit.evidence` | `action`, `outcome`, `occurrenceTime`, `disposition` |
| `authorisationSource` | people | `authorisation.assignment` | `principalId`, `roleId`, `state`, `validFrom`, `expiresAt` |
| `profileSource` | people | `profile.member-name` | `displayName` |
| `partySource` | people | `party.reference` | `kind`, `usable` |
| `membershipSource` | people | `membership.member` | `standing`, `level` |
| `jobSource` | people | `job.position` | `title`, `state` |
| `employmentSource` | people | `employment.engagement`; `employment.assignment` with `appointment` | `category`, `status`, `positionRef` |
| `pricingSource` | commercial | `pricing.quote` | `quoteNumber`, `state`, `currency` |
| `publisherSource` | settings | `publisher.document` | `type`, `path`, `publishedAt` |
| `taskSource` | work | `task.item` | `title`, `status`, `dueGroup`, `dueAt` |
| `searchSource` | every built-in section, only when `search` is given | `search.result` | `title`, `resourceType` |
| `privacyConstraints` | constraints | `privacy.disclosure` | `status` |
| `legalConstraints` | constraints | `legal.constraint` | `result`, `action` |

Some reads need an input. Without it the adapter returns no facts with `coverage: 'input-required'`, and the section is `partial`, never `empty`:

- `profileSource` needs `search` of 2 to 100 characters.
- `partySource` reads the context's `organisationRef`, or else the `partyRef` filter.
- `privacyConstraints` is consulted only for an action with `disclosureCategories` (§4.1); with none it returns nothing.

`resolveConstraints` returns the owning section source's `constraints` for the action together with what the constraint sources return. A `denied` or `unavailable` constraint source gives `state: 'unavailable'`, never an unrestricted answer. `iam-integration` needs no adapter: its journeys and status are reached through contributed actions (§6).
`resourceRef` is the owner's identifier for the record (the group for usage), `revision` the owner's revision and `value` omits absent members. An owner's refusal maps to `denied`; its failure or unknown answer to `unavailable`; its partial coverage to facts with status `partial` and `coverage`. An adapter calls only the named read and follows the owner's cursor.

**Which owner reads exist today.** All owner contracts are targets.

| Source | Read published by the owner |
|---|---|
| `identity`, `authorisation`, `profile`, `party`, `subscription`, `billing`, `invoice`, `pricing`, `storage`, `publisher`, `privacy`, `legal-compliance` (bounded facet), `workflow`, `notifications`, `audit`, `reporting`, `search` | Yes |
| `membership`, `job`, `employment`, `task` | No: designed reads, required above |
| `authentication`, `iam-integration` | No read is bound: sign-in comes through `caller`; journeys through contributed actions |

The host must leave unbound any source whose owner does not yet supply the read. It must not write an adapter or substitute data.

## 4. Client and server functions

### 4.1 Definitions and contributions

```ts
type FieldKind = 'boolean' | 'string' | 'integer' | 'enum' | 'reference'
type FieldValue = boolean | string | number | readonly (boolean | string | number)[]

interface FieldDefinition {
  key: string
  labelKey: string
  kind: FieldKind
  list?: boolean                               // true: a bounded list of `kind`; default false
  required: boolean
  default?: FieldValue
  allowedValues?: readonly (string | number)[] // unique; required for enum
  min?: number                                 // integer value, string length or list length
  max?: number
  overridable: boolean
  referenceKind?: string                       // reference only
}

interface TypeDefinition {
  key: string
  labelKey: string
  allowedFromTypes?: readonly string[]         // relationship types only; non-empty
  allowedToTypes?: readonly string[]           // relationship types only; non-empty
  direction?: 'directed' | 'undirected'        // relationship types only
  acyclic?: boolean                            // relationship types only
}

interface Suggestion {
  kind: 'capability' | 'role' | 'position' | 'default'
  target: string                               // public identifier
  value?: FieldValue
  rationaleKey: string
  prerequisiteRefs: readonly string[]          // contract or field references
}

interface ContractRef { capability: string; interface: string; versionRange: string }

interface ArchetypeDefinition {
  schemaVersion: 1
  id: string
  version: string
  digest: string                               // 'sha256:<64 lower-case hex>'
  source: { artefact: string; release: string }
  labelKey: string
  descriptionKey: string
  visibility: 'public' | 'protected'
  applicableKinds: readonly string[]
  compatibleContracts: readonly ContractRef[]
  fields: readonly FieldDefinition[]
  positionTypes: readonly TypeDefinition[]
  relationshipTypes: readonly TypeDefinition[]
  suggestions: readonly Suggestion[]
  effectiveFrom?: string
  effectiveUntil?: string                      // after effectiveFrom
  retired?: boolean                            // default false
}

interface ContractInventory {
  contracts: readonly { capability: string; interfaces: readonly string[]; contractVersion: string }[]
}

interface ReleaseContribution {
  namespace: string                            // contributing artefact's name
  release: string
  definitions?: readonly ArchetypeDefinition[]
  sections?: readonly SectionDescriptor[]
  sectionActions?: readonly (ActionDescriptor & { sectionId: string })[]   // adds actions to a built-in or contributed section
}

interface SectionDescriptor {
  id: string                                   // namespaced, stable
  labelKey: string
  descriptionKey: string
  order: number                                // integer; ties order by id
  iconKey?: string
  requiredInterfaces: readonly ContractRef[]
  accessRequirement: { permission: ConsolePermission; sources: readonly SourceId[] }
  destination: Destination
  actions: readonly ActionDescriptor[]         // at most 32
}

type Destination = { route: string } | { component: string }   // host-relative path, or registered component name

interface ActionDescriptor {
  actionId: string
  ownerId: SourceId
  publicOperationId: string                    // the owner's public operation
  labelKey: string
  requiredPermissionRef: string                // the owner's permission
  destination: Destination
  statusOperationRef?: string
  disclosureCategories?: readonly string[]     // Privacy categories the action discloses
}
```

**Encoding rules.** A definition is JSON data only: no expression, script, remote reference or remote schema.

| Limit | Maximum |
|---|---|
| Canonical UTF-8 JSON of one definition | 262 144 bytes |
| Nesting levels | 16 |
| Fields; position types; relationship types; suggestions | 128; 64; 64; 128 |
| Definitions across all releases; enabled sections | 64; 32 |
| Identifier or key; label or message reference | 128; 256 characters |

Identifiers, keys and kinds match `^[a-z][a-z0-9]*([.-][a-z0-9]+)*$` (a single word such as `office` is valid). Versions are Semantic Versioning 2.0.0. Refused: duplicate JSON keys; the keys `__proto__`, `prototype` and `constructor`; unknown members; an unsupported `schemaVersion`; unresolved references; a default that breaks its own field; relationship constraints that are recursive; and executable expressions.

**Digest.** `sha256:` followed by the lower-case hexadecimal SHA-256 of the RFC 8785 canonical form of the definition without its `digest` member. It is the same digest as Cryptographic's `sha256-v1` profile with a `sha256:` prefix; no library is needed. A definition is trusted only when its digest is correct **and** equals the digest of the same id and version in a selected release. A digest a user supplies proves nothing.

**Compatibility.** `compatible` when every `compatibleContracts` entry is satisfied by the inventory; `incompatible` when one is known to be unsatisfied; `unknown` when the inventory says nothing about the capability. Only `compatible` definitions can be applied.

### 4.2 Pure functions (`/definitions`)

Synchronous, side-effect free, never throw for invalid input and return the same output for the same input. They read no clock: effective dates are judged only when `at` is supplied.

```ts
type ConsoleResult<T> = { ok: true; value: T } | { ok: false; error: ConsoleError }

interface DefinitionSet { releases: readonly ReleaseContribution[]; inventory: ContractInventory; at?: string }
interface DefinitionRef { id: string; version: string; digest?: string }
interface DefinitionSummary {
  id: string; version: string; digest: string; source: { artefact: string; release: string }
  labelKey: string; descriptionKey: string; visibility: 'public' | 'protected'
  applicableKinds: readonly string[]
  compatibility: 'compatible' | 'incompatible' | 'unknown'
  selectable: boolean                          // false when retired, out of date range or not compatible
}
interface Issue { field: string; code: string }          // field is a JSON Pointer; never a value

export declare function listDefinitions(set: DefinitionSet, query?: PageRequest & { kind?: string })
  : ConsoleResult<PageResult<DefinitionSummary>>         // ordered by id, then version
export declare function resolveDefinition(set: DefinitionSet, ref: DefinitionRef)
  : ConsoleResult<ArchetypeDefinition>                   // exact version; no fallback
export declare function validateDefinition(set: DefinitionSet, json: string)
  : ConsoleResult<{ definition: ArchetypeDefinition; compatibility: 'compatible' | 'incompatible' | 'unknown' }>
export declare function exportDefinition(set: DefinitionSet, ref: DefinitionRef)
  : ConsoleResult<{ json: string; digest: string; fileName: string }>   // canonical JSON
export declare function previewArchetype(set: DefinitionSet, input: PreviewInput)
  : ConsoleResult<SelectionProposal>
export declare function previewMigration(set: DefinitionSet, input: {
  from: SelectionValue; to: DefinitionRef; proposedValues: Record<string, FieldValue> })
  : ConsoleResult<MigrationPreview>

interface PreviewInput {
  definition: DefinitionRef | ArchetypeDefinition
  proposedValues: Record<string, FieldValue>
}

interface SelectionProposal {
  scope?: ConsoleScope                         // absent in pure preview
  definitionRef: Required<DefinitionRef>
  proposedValues: Record<string, FieldValue>
  requestedCapabilities: readonly Suggestion[]
  rolePositionSuggestions: readonly Suggestion[]
  compatibility: 'compatible' | 'incompatible' | 'unknown'
  issues: readonly Issue[]                     // empty means structurally valid
  currentSelectionRevision?: string | null
  sourceFacts: readonly SourceFact[]           // empty in pure preview
  requiredOwnerActions: readonly { ownerId: SourceId; labelKey: string; destination?: Destination }[]
}

interface MigrationPreview extends SelectionProposal {
  oldDefinitionRef: Required<DefinitionRef>
  changes: readonly {
    field: string
    oldValue: FieldValue | 'unavailable'
    newValue: FieldValue | 'unavailable'
    disposition: 'keep' | 'transform' | 'remove' | 'owner-review'
  }[]
}
```

`validateDefinition` returns `invalid-definition` or `limit-exceeded` with `issues`. It validates a proposal only; nothing imports or publishes a definition. A preview never says that a feature is installed, entitled, enabled, ready or permitted.

### 4.3 Protected operations

Every operation is asynchronous, takes the server `event` first and returns `Promise<ConsoleResult<T>>`. Operations other than `listContexts` and `selectContext` act on the active context and take its `contextEpoch`; a different current epoch answers `stale-context`.

```ts
interface ConsoleScope { installationId: string; tenantId: string; groupId: string }
interface ContextRef extends ConsoleScope {
  organisationRef?: string
  contextEpoch?: string                        // present for the active context only
  displayLabel?: string
}
interface Active { contextEpoch: string }

interface ConsoleOperations {
  listContexts(event: unknown, page?: PageRequest): Promise<ConsoleResult<PageResult<ContextRef>>>
  selectContext(event: unknown, input: { tenantId: string; groupId: string; contextEpoch: string | null })
    : Promise<ConsoleResult<ContextRef>>
  describeSections(event: unknown, input: Active): Promise<ConsoleResult<readonly DescribedSection[]>>
  getOverview(event: unknown, input: Active): Promise<ConsoleResult<WorkspaceView>>
  getSection(event: unknown, input: Active & { sectionId: string; page?: PageRequest })
    : Promise<ConsoleResult<SectionView>>

  listDefinitions(event: unknown, input: Active & PageRequest & { kind?: string })
    : Promise<ConsoleResult<PageResult<DefinitionSummary>>>
  resolveDefinition(event: unknown, input: Active & DefinitionRef): Promise<ConsoleResult<ArchetypeDefinition>>
  validateDefinition(event: unknown, input: Active & { json: string })
    : Promise<ConsoleResult<{ definition: ArchetypeDefinition; compatibility: 'compatible' | 'incompatible' | 'unknown' }>>
  exportDefinition(event: unknown, input: Active & DefinitionRef)
    : Promise<ConsoleResult<{ json: string; digest: string; fileName: string }>>
  previewArchetype(event: unknown, input: Active & PreviewInput): Promise<ConsoleResult<SelectionProposal>>
  previewMigration(event: unknown, input: Active & { to: DefinitionRef; proposedValues: Record<string, FieldValue> })
    : Promise<ConsoleResult<MigrationPreview>>

  getEffectiveSelection(event: unknown, input: Active): Promise<ConsoleResult<EffectiveSelectionAnswer>>
  applySelection(event: unknown, input: Active & {
    definition: Required<DefinitionRef>
    overrides: Record<string, FieldValue>
    expectedRevision: string | null
    idempotencyKey: string                     // UUID
  }): Promise<ConsoleResult<ActionResult>>
  getSelectionOutcome(event: unknown, input: Active & { operationRef: string }): Promise<ConsoleResult<ActionResult>>

  resolveConstraints(event: unknown, input: Active & { sectionId: string; actionId: string; resourceRef?: string })
    : Promise<ConsoleResult<{ state: 'resolved' | 'unavailable'; constraints: readonly SourceFact[] }>>
  getNavigationIntent(event: unknown, input: Active & { sectionId: string; actionId?: string; resourceRef?: string })
    : Promise<ConsoleResult<NavigationIntent & { destination: Destination }>>
  getCompositionStatus(event: unknown, input: Active): Promise<ConsoleResult<CompositionStatus>>
  mapOwnerResult(outcome: OwnerOutcome, profile: { ownerId: SourceId; actionId: string; disclose: readonly ('operationRef' | 'revision' | 'procedure')[] }): ActionResult
}
```

`listDefinitions` to `previewMigration` apply the pure functions to the composed releases and inventory after the checks in §5, and never disclose a definition or inventory entry the person may not see. In workspace and protected modes, preview adds the scope, current revision and permitted source facts.

```ts
interface PageRequest {
  limit?: number                               // 1–100, default 25
  cursor?: string                              // opaque, source-bound
  search?: string                              // trimmed, at most 200 characters
  sort?: { field: string; direction: 'asc' | 'desc' }   // allow-listed by the source
  filters?: Record<string, string>             // allow-listed by the source
}
interface PageResult<T> { items: readonly T[]; nextCursor?: string; hasMore: boolean; coverage?: string; asOf?: string }

interface SourceFact {
  sourceId: SourceId
  resourceRef: string
  scope: ConsoleScope
  factKind: string
  revision?: string
  asOf?: string
  effectiveFrom?: string
  effectiveUntil?: string
  value?: string | number | boolean | null | Readonly<Record<string, string | number | boolean | null>>
  visibility: 'full' | 'restricted'            // restricted facts carry no value
  status: 'current' | 'stale' | 'partial' | 'unavailable' | 'unknown'
  coverage?: string
  appointment?: {                              // appointments and reporting relationships only
    subjectRef: string; positionRevision?: string; competentAuthority: string
    direction?: string; standing: string; interval: { from?: string; until?: string }
  }
}

interface DescribedSection extends SectionDescriptor { state: 'ready' | 'degraded' | 'unavailable'; safeReasonKey?: string }

interface SectionView {
  sectionId: string
  status: 'loading' | 'available' | 'empty' | 'partial' | 'stale' | 'denied' | 'unavailable' | 'error'
  sourceFacts: readonly SourceFact[]
  permittedActions: readonly string[]
  pagination?: { cursor?: string; hasMore: boolean }
  safeIssue?: { code: ConsoleErrorCode; messageKey: string }
}
interface WorkspaceView {
  scope: ConsoleScope
  contextEpoch: string
  generatedAt: string
  sections: readonly SectionView[]             // unique, in section order
}

type EffectiveSelectionAnswer =
  | { state: 'applied'; scope: ConsoleScope; selection: SelectionValue; revision: string; effectiveAt: string; provenance: string; selectable: boolean }
  | { state: 'absent'; scope: ConsoleScope; revision: null }
  | { state: 'unavailable'; scope: ConsoleScope }

interface NavigationIntent {
  sectionId: string; actionId?: string; resourceRef?: string
  scope: ConsoleScope; contextEpoch: string
}

type OwnerOutcome = ConfigurationOutcome & { asOf?: string; nextStep?: string; correlationRef: string; evidenceStatus?: string }

interface ActionResult {
  ownerId: SourceId | 'configuration'
  actionId: string
  state: 'accepted' | 'pending' | 'completed' | 'rejected' | 'unknown'
  sourceOperationRef?: string                  // always present for accepted and pending
  committedRevision?: string                   // only when completed
  safeError?: ConsoleError
  nextStep?: string
  asOf?: string
  correlationRef: string
  procedureStatus?: string
  evidenceStatus?: string
}

interface CompositionStatus {
  scope: ConsoleScope; contextEpoch: string; observedAt: string
  entries: readonly {
    sectionId: string; state: 'ready' | 'degraded' | 'unavailable' | 'unknown'
    safeReasonKey?: string; lastObservedAt?: string; permittedRecoveryDestination?: Destination
  }[]
}
```

Facts are never inferred. `empty` means a successful, authorised and complete read with no items. A denied scope gives no count. Section `loading` occurs only in client state. `configuration` is an `ownerId` of Console results only.

### 4.4 Behaviour

**Context.** The first page of `listContexts` without a search begins with the active context, carrying its `contextEpoch`; this is how a client reads the current generation. There is no default context from a last sign-in. A previous selection is restored only after current checks. `selectContext` compares `contextEpoch` with the current one (`stale-context` on a difference), stores a new selection with a new epoch and invalidates everything read under the old one: facts, forms, cursors, errors, dialogs and late responses. After an uncertain switch, read the current context again before repeating. Revoked access is refused on the next request.

**Selection.** `applySelection`, in order: check permissions V, A and M; check the epoch; resolve the exact definition and digest; refuse retired, unsupported or incompatible versions and invalid overrides; record `selection.submission-attempted`; send one Configuration change with `requestId = idempotencyKey` and `expectedRevision`, which Configuration compares; record the outcome; return it. Configuration enforces its own permission, assurance, procedure and evidence, and decides the result.

| Configuration outcome | `ActionResult.state` | Error |
|---|---|---|
| `applied` | `completed` | |
| `pending` | `pending`, with `sourceOperationRef` | |
| `rejected`, `cancelled`, `expired` | `rejected` | by `reason`; `procedure-required` when a procedure is missing |
| `conflicted` | `rejected` | `stale-selection` |
| `unknown`, or no answer after dispatch | `unknown` | `outcome-unknown` |

The `reason` of a refused change maps as: `values-changed` to `stale-selection`; `idempotency-conflict` and `procedure-required` to the same suffix; `unauthenticated` to `authentication-required`; `forbidden` to `access-denied`; `insufficient-assurance` to `assurance-required`; `validation-failed` to `invalid-override`; `unavailable` to `configuration-unavailable`; `capacity-exceeded` to `throttled`.

`accepted` is used only for a receipt Configuration has acknowledged and not yet classified. A receipt is never completion. The same key with the same input returns the same outcome; with different input it is `idempotency-conflict`. The Console never retries an uncertain submission. Recover with `getSelectionOutcome` when a reference exists; otherwise repeat `applySelection` with the **same** key and input, which Configuration answers with the first outcome without applying twice. Migration is the same operation with a new definition reference after `previewMigration` and confirmation. There is no rollback, merge or cross-owner write.

**Concurrency and time limits.**

| Limit | Value |
|---|---|
| Concurrent source reads per request | 6 |
| Source reads for the first overview; other sections load on demand | 12 |
| Overview reads in flight per context and session | 1 |
| One source read; whole overview | 2 s; 4 s |

A late or failed read leaves its section `partial` or `unavailable` and never fails the others. A read may be retried once within the deadline after a transient, safe failure. A mutation is never retried. Excess load answers `throttled` and keeps navigation usable. Cancellation before submission has no effect; after a submission is accepted, only the owner can cancel it.

**Performance targets.** Validating a definition at maximum size: p95 at most 100 ms. With 100 concurrent sessions, 10 requests per second for 10 minutes and 12 sources each answering within 250 ms p95: overview data p95 at most 1.5 s and usable workspace p95 at most 2.5 s, with a partial outcome by 4 s. These promise nothing about an owner's performance.

**Caching.** Protected results are request-scoped. There is no cross-session cache, shared browser cache or offline use. Released definitions may be cached by digest until the release changes. Data is refreshed on entry, explicit refresh, source change, context switch and reauthorisation; stale data never enables an action.

### 4.5 HTTP API

Base `/api/organisation-console/v1`. JSON, `Cache-Control: no-store`, the host's session, CSRF protection on every state-changing method, no credentials or authority in query strings, and a 262 144-byte request limit. The active context is read from the session; the client sends its generation in the `Console-Context-Epoch` header, and any tenant or group it names is only a selector to verify. There is no anonymous route.

| Method and path | Operation | Permissions | Request → success |
|---|---|---|---|
| `GET /contexts` | `listContexts` | V per candidate | page query → 200 page of `ContextRef` |
| `POST /context` | `selectContext` | V on candidate | `{ tenantId, groupId, contextEpoch }` → 200 `ContextRef` |
| `GET /sections` | `describeSections` | V, per section | → 200 `{ sections }` |
| `GET /overview` | `getOverview` | V | → 200 `WorkspaceView` |
| `GET /sections/:sectionId` | `getSection` | V, per section | page query → 200 `SectionView` |
| `GET /archetypes` | `listDefinitions` | V, A | `kind` and page query → 200 page |
| `GET /archetypes/:id/:version` | `resolveDefinition` | V, A | → 200 definition |
| `GET /archetypes/:id/:version/export` | `exportDefinition` | V, A | → 200 canonical JSON attachment |
| `POST /archetypes/validate` | `validateDefinition` | V, A | the definition JSON as body → 200 valid, or 422 |
| `POST /archetypes/preview` | `previewArchetype` | V, A | `PreviewInput` → 200 `SelectionProposal` |
| `GET /selection` | `getEffectiveSelection` | V, A | → 200 `EffectiveSelectionAnswer` |
| `POST /selection/migration-preview` | `previewMigration` | V, A | `{ to, proposedValues }` → 200 `MigrationPreview` |
| `PUT /selection` | `applySelection` | V, A, M | `{ definition, overrides }`, `Idempotency-Key`, and `If-Match: "<revision>"` or `If-None-Match: *` when none exists → 200 completed or 202 accepted or pending |
| `GET /selection/outcomes/:operationRef` | `getSelectionOutcome` | V, A | → 200 `ActionResult` |
| `GET /sections/:sectionId/actions/:actionId/constraints` | `resolveConstraints` | V, per action | `resourceRef` → 200 |
| `GET /sections/:sectionId/navigation` | `getNavigationIntent` | V, per action | `actionId`, `resourceRef` → 200 |
| `GET /status` | `getCompositionStatus` | V, D | → 200 `CompositionStatus` |

Page query: `limit`, `cursor`, `search`, `sort=<field>:<asc|desc>` and `filter.<name>=<value>`. There is no other route, no generic owner command and no generic status route. Owner actions go to the owner's own routes and components.

**Statuses.** 400 malformed; 401 not signed in or step-up needed; 403 refused, or 404 where existence is concealed (including another scope's operation reference); 404 permitted but missing; 409 conflict; 412 failed revision precondition; 413 too large; 422 invalid; 429 throttled; 503 required dependency unavailable; 504 timeout with `outcome` stated. A partial read is 200. 202 is sent only when Configuration accepted the change with a recoverable reference. A `rejected` selection answers with the status of its error and the `ActionResult` in the problem body member `result`; `unknown` answers 504 likewise.

Error bodies are `application/problem+json` as Error Normalisation formats them, with the additional members `issues`, `sectionId`, `limit`, `outcome`, `operationRef` and `result` where they apply.

### 4.6 Errors

```ts
type ConsoleErrorCode = `organisation-console.${ConsoleErrorSuffix}` | 'unclassified'
type ConsoleErrorSuffix =
  | 'invalid-input' | 'invalid-definition' | 'invalid-override' | 'limit-exceeded'
  | 'definition-unavailable' | 'section-unavailable' | 'resource-not-found'
  | 'incompatible-definition' | 'declaration-conflict' | 'stale-selection' | 'stale-context' | 'idempotency-conflict'
  | 'authentication-required' | 'assurance-required' | 'access-denied' | 'scope-denied' | 'procedure-required'
  | 'provider-unavailable' | 'configuration-unavailable' | 'theme-unavailable' | 'throttled'
  | 'source-timeout' | 'outcome-unknown' | 'unexpected'

interface ConsoleError {
  code: ConsoleErrorCode
  category: 'invalid' | 'unauthenticated' | 'forbidden' | 'not_found' | 'conflict' | 'throttled' | 'unavailable' | 'internal' | 'unclassified'
  messageKey: string                           // equal to code
  retry: 'yes' | 'no' | 'conditional' | 'unknown'
  outcome: 'rejected' | 'failed' | 'cancelled' | 'timed_out' | 'uncertain'
  correlationRef: string
  field?: string
  sectionId?: string
  limit?: number
  issues?: readonly Issue[]
  operationRef?: string
}
```

`ORGANISATION_CONSOLE_ERRORS` is an Error Normalisation catalogue: `schemaVersion: 1`, `source: 'organisation-console'`, `revision: '1'`; each `inputCode` is the suffix.

| Suffix | Category, retry | HTTP | Meaning and recovery |
|---|---|---|---|
| `invalid-input` | invalid, no | 400 | Correct the request |
| `invalid-definition`, `invalid-override` | invalid, no | 422 | Correct the definition or field; no effect |
| `limit-exceeded` | invalid, no | 413 | Reduce size or page |
| `definition-unavailable`, `section-unavailable`, `resource-not-found` | not_found, conditional | 404 | Refresh or select a release or source |
| `incompatible-definition`, `declaration-conflict`, `stale-context`, `idempotency-conflict` | conflict, conditional | 409 | Correct the release or refresh |
| `stale-selection` | conflict, conditional | 412 | Reload and preview again; never overwrite |
| `authentication-required`, `assurance-required` | unauthenticated, conditional | 401 | Sign in, or complete the owner's step-up |
| `access-denied`, `scope-denied` | forbidden, no | 403 or 404 | Choose a permitted context or ask for delegation |
| `procedure-required` | forbidden, conditional | 403 | Complete the owner's procedure |
| `provider-unavailable`, `configuration-unavailable`, `theme-unavailable` | unavailable, conditional | 503 | Restore the provider; other features keep working |
| `throttled` | throttled, conditional | 429 | Back off |
| `source-timeout`, `outcome-unknown` | unavailable, conditional | 504 | Retry a read; reconcile a mutation first |
| `unexpected` | internal, no | 500 | Quote the correlation reference |

Parameters carry only a declared field key, section id or limit: never a private identifier, value or raw exception. A source's own error keeps its owner's meaning. A malformed or unrecognised error becomes Error Normalisation's generic projection (`unclassified`, retry `unknown`).

### 4.7 Evidence, logs and metrics

The Console records only its own acts, in source `organisation-console`. It emits no domain event and subscribes to none. A record never proves that an owner committed anything, and no record is made for an ordinary click.

```ts
type ConsoleEventType =
  | 'context.selected' | 'context.denied' | 'sensitive-view.accessed' | 'sensitive-view.denied'
  | 'definition.exported' | 'source-navigation.requested'
  | 'selection.submission-attempted' | 'selection.submission-outcome' | 'diagnostics.accessed'
type ConsoleEventDeclaration = Pick<AuditEventDefinition,       // Audit's type
  'source' | 'type' | 'version' | 'owner' | 'families' | 'risk' | 'captureTier'
  | 'allowedActors' | 'allowedOutcomes' | 'coverageMethod'>
type ConsoleLogCode = `organisation-console.${
  | 'composition.ready' | 'composition.invalid' | 'context.rejected' | 'section.degraded' | 'source.timeout'
  | 'source.unknown-outcome' | 'definition.rejected' | 'configuration.conflict' | 'evidence.unavailable'
  | 'request.throttled' | 'unexpected.failure'}`
```

Each declaration has `source` and `owner` `organisation-console`, `version: 1`, `allowedActors: ['human','service']` and `coverageMethod: 'none'`. `selection.*` events are in family 4 with `risk: 'high'`; the others are in family 7 with `risk: 'medium'`. `captureTier` is `controlled` where evidence is required below and `standard` otherwise. The host completes each with its purpose, classification, retention, policy and effective date when registering it with Audit.

| `ConsoleEventType` | When | Required before proceeding |
|---|---|---|
| `context.selected`, `context.denied` | A context is chosen or refused | No |
| `sensitive-view.accessed`, `sensitive-view.denied` | Protected personal, commercial or evidence data is shown or refused | `accessed`: yes |
| `definition.exported` | A protected definition is exported | Yes |
| `source-navigation.requested` | A protected navigation intent is issued | Yes, for privileged actions |
| `selection.submission-attempted` | Before the Configuration change | Yes |
| `selection.submission-outcome` | After an answer or its loss | No: the outcome stands |
| `diagnostics.accessed` | Composition status is read | Yes |

Log severities: `composition.ready` (info), `composition.invalid` (error), `context.rejected` (warning), `section.degraded` (warning), `source.timeout` (warning), `source.unknown-outcome` (error), `definition.rejected` (warning), `configuration.conflict` (info), `evidence.unavailable` (error), `request.throttled` (warning), `unexpected.failure` (error), each prefixed `organisation-console.`. Entries carry no private data. Metrics cover request latency, errors, partial sections, timeouts, rejected declarations, call concurrency and evidence failures, with no person or tenant labels.

## 5. Permissions

```ts
type ConsolePermission = 'organisation-console:view' | 'organisation-console.archetype:view'
  | 'organisation-console.archetype:manage' | 'organisation-console.diagnostics:view'
export declare const ORGANISATION_CONSOLE_PERMISSIONS: readonly PermissionDefinition[]
```

The host registers these with Authorisation. Each has `owner: 'organisation-console'`, `scopes: ['tenant']`, `publicEligible: false`, `guestEligible: false`, `delegable: true` (only by an explicit scoped role or grant), `ownerDelegable: false`, `facts: {}`, `revision: 1` and `status: 'active'`.

| Alias | Permission | Effect, risk | Protects |
|---|---|---|---|
| V | `organisation-console:view` | view, low | The baseline for **every** protected operation |
| A | `organisation-console.archetype:view` | view, medium | Definition operations, previews, effective selection and outcome |
| M | `organisation-console.archetype:manage` | change, high | `applySelection` |
| D | `organisation-console.diagnostics:view` | view, medium | `getCompositionStatus` and the status section |

- Each is judged for the governing group in its installation and tenant.
- A, M and D are each additional to V. M does not include A: applying needs V, A and M.
- No permission here permits an owner's action or data. Each source checks its own.
- No parent group, ownership, employment, role suggestion or payment grants any of them. There is no wildcard or blanket administrator permission.
- Every request, direct link, refresh and restored tab is checked again. A concealed resource and a missing one are indistinguishable.

A caller with V only sees the workspace and whatever sources permit, and no archetype, selection or status feature.

## 6. Screens

Workspace mode only. The layer mounts these under `routeBase`; the host adds its own navigation entry, labelled **Organisation Console** by default. Every route reauthorises. `presentation: false` in layer configuration `organisationConsole` mounts no screen; `organisationConsole.routeBase` and message overrides are its only other options.

| Route | Component | Shows | Operations |
|---|---|---|---|
| `/` | `OrganisationConsoleOverview` | Context, standing and alerts with as-of times, pending work, permitted summaries, links, refresh | `getOverview`, `describeSections`, `getNavigationIntent` |
| `/contexts` | `OrganisationConsoleContextSelector` | Search, paged permitted organisations, current choice, select, cancel | `listContexts`, `selectContext` |
| `/archetypes` | `OrganisationConsoleArchetypeSelection` | Catalogue with kind, version, compatibility, retirement; compare, validate JSON, export, preview. No editor or publisher | §4.3 definition operations |
| `/archetypes/selection` | `OrganisationConsoleArchetypeSelection` | Current and proposed version, overrides, suggestions, conflicts, migration differences, owner actions; confirm and track | `getEffectiveSelection`, previews, `getSelectionOutcome`; `applySelection` only with M |
| `/people` | `OrganisationConsoleSectionView` | People, security memberships, groups, governance, positions and appointments where sources exist | `getSection`, `resolveConstraints`, `getNavigationIntent` |
| `/commercial` | `OrganisationConsoleSectionView` | Plan, payer, seats, prices, subscription, entitlement, invoices, payment and provisioning, kept separate | same |
| `/resources` | `OrganisationConsoleSectionView` | Quota, enforcement and measured use with unit, source and time | `getSection`, `getNavigationIntent` |
| `/settings` | `OrganisationConsoleSectionView` | Effective settings with scope and revision; published policies; privacy and legal links | `getSection`, `resolveConstraints`, `getNavigationIntent` |
| `/work` | `OrganisationConsoleSectionView` | Tasks, approvals and notices with status and due time | `getSection`, `getNavigationIntent` |
| `/evidence` | `OrganisationConsoleSectionView` | Audit records and reports with period, coverage and export status | same |
| `/status` | `OrganisationConsoleSectionView` | Feature readiness, reason, observation time, safe recovery link (V and D) | `getCompositionStatus`, `getNavigationIntent` |

Built-in sections declare no owner action of their own. An owner's actions and destinations reach them only through `sectionActions` in a selected release, at most 32 per section.

Section ids are `overview`, `contexts`, `archetypes`, `people`, `commercial`, `resources`, `settings`, `work`, `evidence` and `status`; contributed sections use `<namespace>.<name>`. A section whose source is not composed is omitted, or labelled unavailable where the person may know of it.

### 6.1 Components

| Component | Props | Events | Slots |
|---|---|---|---|
| `OrganisationConsoleOverview` | `view: WorkspaceView`, `context: ContextRef` | `refresh`, `open(sectionId)` | `summary-<sectionId>` (props `section: SectionView`) |
| `OrganisationConsoleContextSelector` | `current?: ContextRef`, `unsavedChanges?: boolean` | `selected(context: ContextRef)`, `cancel` | — |
| `OrganisationConsoleArchetypeSelection` | `context: ContextRef`, `view: 'catalogue' \| 'selection'` | `applied(result: ActionResult)`, `cancel` | — |
| `OrganisationConsoleSectionView` | `context: ContextRef`, `sectionId: string` | `navigate(intent: NavigationIntent)`, `refresh` | `source-<sourceId>` (props `facts: SourceFact[]`) |
| `OrganisationConsoleOwnerActionResult` | `result: ActionResult` | `check-status`, `return` | — |

The components call the HTTP API; they take no provider binding. The overview presentation is `getOverview` rendered; the context chooser is `selectContext`'s interaction. Neither is a further operation.

### 6.2 Behaviour and appearance

- Four regions: context bar (permitted name, type and scope, with a change control), section navigation, page heading with actions and filters, and content with inline result and recovery.
- Uses Theme Manager's semantic tokens and UI components only. No second theme, sidebar or toolbar. One help entry, the host's.
- Every view distinguishes loading, empty, partial, stale, unavailable, denied and error. A restricted or missing value is never shown as zero.
- Accepted, pending, completed, rejected and unknown are visibly different; accepted and unknown never look like success. A dispatched action cannot be submitted twice; unknown offers reconciliation, not resubmission.
- Confirmations name the context, the affected resource and the consequences. A context change with unsent edits offers discard or cancel. Unsent values are never carried across contexts.
- Selection is a sequence: choose version, review differences, resolve issues, confirm and track, with back and cancel. A stale revision returns to review and keeps permitted drafts.
- Organisational reporting, group hierarchy and digital governance are shown separately; no chart is inferred from group hierarchy. A diagram has a list alternative.
- On a context change focus moves to the new heading; on cancel it returns to the control that opened the chooser.
- WCAG 2.2 AA; keyboard, touch and assistive technology; 44 px targets preferred; 320 to 1920 CSS pixels without page-level horizontal scrolling; light, dark and high contrast; reduced motion; right-to-left and text expansion.

### 6.3 Help and messages

Release-versioned resources under namespace `organisation-console`, `en-GB` first, with fallback to it.

- Help topic ids, each `organisation-console.<topic>`: `overview`, `context-switch`, `archetype-validate`, `archetype-select`, `archetype-migrate`, `people-governance`, `commercial`, `resources`, `settings`, `work`, `evidence`, `status`, `action-confirm`, `action-pending`, `action-unknown`, `errors`. Only public definition material is public.
- Message key groups under `organisation-console.`: `nav.*`, `screen.*`, `field.*`, `action.*`, `state.*`, `confirmation.*`, `archetype.*`, `compatibility.*`, `diagnostic.*`, `accessible.*` and each error suffix.

The layer contributes them from `help/` and `i18n/` through the platform resource convention; the host registers no topic or message by hand. Neither Help nor a localisation service is required to run.

## 7. Headless surface

`mode: 'protected'` or `presentation: false` gives the typed operations and HTTP API of §4 with no screen, theme or UI dependency. `/definitions` gives the pure functions with no server at all. Source services keep working when the Console is disabled or absent.

A consuming artefact (for example Office) contributes `definitions` and `sections` in a `ReleaseContribution` and uses these same functions. The Console never depends on a consumer, and a consumer's own settings stay its own.

### 7.1 Mocks and test doubles

A conforming mock of the Console implements `ConsoleOperations` or the HTTP API and reproduces:

- the types, permissions, errors, statuses, limits and state mapping of §4 and §5;
- refusal without a signed-in caller, V-only refusal of A, M and D features, refusal of M without A, and indistinguishable concealed and missing resources;
- isolation between two tenants: no data, label, count or reference crosses;
- `stale-context` after a switch, `stale-selection`, `idempotency-conflict`, `pending`, `unknown`, a partial overview and an unavailable source.

It uses fabricated data, is clearly marked, and is never composed in production. A mock of a source implements `SectionSource` or `ConfigurationSource` and reproduces `denied`, `unavailable`, late answers and pending outcomes. No alternative contract or security bypass is permitted.

## 8. Verification

An implementation satisfies this contract when independent tests show each of the following.

| Ref | Observable result |
|---|---|
| OC-A01 | Pure functions work with no identity, network, storage or screen; hostile, duplicate and oversize JSON is refused; export then validate round-trips; resolution never substitutes a version |
| OC-A02 | A second artefact contributes and consumes definitions with no duplicate workspace or reverse dependency; wiring stays within 50 lines |
| OC-A03 | Selection and migration through Configuration show correct differences and handle stale revision, retired version, retry and unknown outcome |
| OC-A04 | Cross-tenant, parent-group, personal-group, cross-installation, tampered-identifier, expired-session, mid-read revocation and restored-tab cases disclose nothing |
| OC-A05 | Each composed section completes its journey with the real owner under the owner's authority |
| OC-A06 | No path bypasses procedure, evidence, assurance or revision; status recovery never executes twice |
| OC-A07 | Loss of an optional source isolates its feature; loss of authority, theme or required evidence fails closed |
| OC-A08 | Every operation, route, permission, error and screen control traces both ways to this document |
| OC-A09 | Evidence and logs match §4.7 and carry no private data |
| OC-A10 | The limits and targets of §4.4 are measured and met |
| OC-A11 | Composition, refusal, shutdown and compatible upgrade behave as §3 says, with no database or worker |
| OC-A12, OC-A13 | §6 passes accessibility, responsive and manual visual and task review |

## 9. Compatibility

The compatibility number is the major version of this document. Compatible: a new optional input, member, section, error suffix within a listed category, or function. Breaking, needing a new number and a migration note in `CHANGELOG.md`: removing or narrowing anything, a new required port, a new permission requirement, a change of digest algorithm, or an incompatible definition or settings schema. Consumers ignore unknown response members and treat an unknown error code by its category. Definition ids and versions, section ids, message keys and topic ids are stable within a compatibility number. Deprecated items are announced in `CHANGELOG.md` and kept until the next number. An applied selection whose release is no longer composed stays visible as unavailable and is never migrated silently.

## 10. You will hit this

- **The package does not install yet.** Build consumers against the types here with a mock (§7.1).
- **`access-denied` for an administrator of the parent group.** Access is not inherited; grant the permission in the group's own scope.
- **Holding M gives `access-denied` on apply.** Applying also needs V, A and Configuration's own permission.
- **`stale-context` after switching tabs.** One session has one active context. Reload it.
- **A section says unavailable although the service is installed.** Its source is not bound, or the owner publishes no suitable read (§3.3).
- **202 is not success.** Follow `sourceOperationRef` with `getSelectionOutcome`.
- **A definition that validates is not selectable.** It must also match a selected release's digest and be compatible.
- **Nothing is assigned after selecting an archetype.** Suggestions create no role, position, entitlement or installation.
