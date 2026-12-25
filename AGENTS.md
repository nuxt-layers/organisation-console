# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

### Purpose and boundaries

Organisation Console (`@nuxt-layers/organisation-console`) is a presentation composition: an authorised workspace for one organisational context, common archetype definitions with their validation and compatibility, and explicit archetype selection through Configuration. The former name `company-console` is a discovery alias only.

It must never:

- keep a database, cache database, queue, worker, event stream or other durable state;
- accept, forward or coordinate a domain command, or add a generic command or status endpoint;
- write anything authoritative except the archetype selection, through Configuration;
- evaluate policy, grant access, or derive access from hierarchy, ownership, employment, payment or a suggestion;
- import another artefact's private code, call an interface its owner has not published, or substitute data for an unavailable source;
- offer native management of non-employment appointments or reporting chains where no competent source exists.

### Canonical records

1. The approved conceptual design (entry *Organisation Console design* in [RESOURCES.md](RESOURCES.md)) decides what and why.
2. [CONTRACT.md](CONTRACT.md) decides how consumers call it.

Where they disagree, or either is silent on something needed, stop and raise it in the pull request. Do not choose an interpretation in code. A contract change that follows from a design change is made in the same authorised work, with a `CHANGELOG.md` entry.

### Implementation responsibilities

- Layout: `shared/` for types and the pure definition core, `server/` for composition, operations and routes, `app/` for screens and components, `help/` and `i18n/` for resources. No `src/` directory.
- `./definitions` must stay synchronous, side-effect free and free of Nuxt, Node-only, network and provider dependencies.
- Operations are framework-independent; Nuxt files only adapt them.
- Source adapters (`./sources`) are owned here and call only the reads `CONTRACT.md` §3.3 names or requires. No host maps an owner's result.
- Every provider call is bounded, cancellable and fails closed where authority is concerned.
- Toolchain: `toolchain.json`, `.node-version` and `.npmrc`. No package manifest or lockfile exists yet; create them with the first implementation from the recorded versions.
- Declarations: keep `capability.json` and `infrastructure-requirements.json` consistent with `CONTRACT.md` and valid against the governing schemas. `provides` describes the target contract while `status` is `target-contract`.

### Verification

`CONTRACT.md` §8 lists the required evidence (design acceptance OC-A01 to OC-A13). Tests are written with the implementation and run only when authorised. Include two unrelated tenants in every isolation test. Provide `examples/minimal-host` composing the Console within 50 lines, and an independent consumer of `./definitions` without Nuxt. Test substitutes are isolated, marked and refused outside test configuration. Passing documentation review is not implementation, integration or operational acceptance.
