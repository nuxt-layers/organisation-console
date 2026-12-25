# Organisation Console

`@nuxt-layers/organisation-console` gives an authorised person one workspace for administering an organisation, and lets other artefacts reuse its organisational *archetype* definitions.

**Status: target contract only.** Nothing is implemented, tested or released, and the package cannot be installed.

## Capabilities (specified)

- Resolve, validate, export and compare release-provided archetype definitions, with no server.
- Choose an organisational context; see permitted summaries of people, governance, commercial position, resources, settings, work and evidence.
- Preview and select or migrate an archetype; Configuration holds the result.
- Reusable screens, typed operations and an HTTP API, each checked against current permissions.

It stores no business data, performs no other service's commands and grants no access.

## Installation requirements

A Nuxt Layers host on the versions in [toolchain.json](toolchain.json). Protected use needs sign-in, Identity, Authorisation, a clock and Audit evidence intake; screens also need Theme Manager and UI. Each further section needs its owning service. No database, worker or other infrastructure.

## Integration

List the layer, call `composeOrganisationConsole` once in a server plugin with your providers, and register its permissions and settings. See [CONTRACT.md](CONTRACT.md) §1–§3. Until an implementation is released, develop consumers against the contract's types with a mock (§7.1).

## Documents

| Document | Use |
|---|---|
| [CONTRACT.md](CONTRACT.md) | Public interface and behaviour |
| [AGENTS.md](AGENTS.md) | Instructions for machine-assisted development |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to contribute |
| [CHANGELOG.md](CHANGELOG.md) | Changes |
| [RESOURCES.md](RESOURCES.md) | Design, standards and provider contracts |
| [capability.json](capability.json), [infrastructure-requirements.json](infrastructure-requirements.json), [toolchain.json](toolchain.json) | Machine-readable declarations |

Licence: [MIT](LICENSE).
