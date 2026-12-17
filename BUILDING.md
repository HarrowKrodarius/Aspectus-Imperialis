# Development and Validation

## Module Type

Aspectus Imperialis is a content-only RimWorld 1.7 module.

The active distribution contains no local C# assemblies.
No dotnet build or assembly deployment is required.

Shared runtime functionality is supplied by GrimWorld Framework
and Core Imperialis.

## Active Content

- 1.7/Defs: organized XML definitions.
- 1.7/Patches: active structural patches.
- Common/Textures: shared texture resources.
- Royalty/Patches: conditional Royalty integration.
- About: module metadata and preview resources.
- LoadFolders.xml: active and historical loading configuration.

Historical version directories are retained unchanged.

## Development Requirements

- Local RimWorld 1.7 installation.
- Harmony.
- Vanilla Expanded Framework.
- Accepted GrimWorld Framework and Core Imperialis distributions.
- Git.
- XML editing and validation tools.

## Validation Workflow

Use targeted validation according to the affected functionality.

1. Inspect modified XML definitions and references.
2. Preserve package IDs and existing definition identities.
3. Verify applicable conditional DLC loading.
4. Validate affected assets and patch targets.
5. Run relevant isolated runtime profiles.
6. Perform targeted gameplay and save checks where required.
7. Verify protected distributions and original player data.
8. Commit accepted changes and integrate into staging.

Reuse previously accepted evidence when the changed scope does
not invalidate it.

Documentation-only changes do not require runtime testing.

## Automated Runtime Testing

Use the independent GrimWorld RuntimeTestRunner.

From the runner repository:

    bash run.sh --profile framework-core-aspectus \
        --check aspectus-final --timeout 600 --preflight

    bash run.sh --profile framework-core-aspectus \
        --check aspectus-final --timeout 600

Royalty-disabled profile:

    bash run.sh --profile framework-core-aspectus-no-royalty \
        --check aspectus-final --timeout 600

The runner and its diagnostic module are development tooling,
not player dependencies or production distribution content.

## Module Versioning

The native modVersion field in About/About.xml records the
independent module release version.

Supported RimWorld versions are declared separately.

Do not introduce enforced exact or minimum GrimWorld module
dependency versions.

Release tags and applicable release documentation should match
the released module version.

## Branching

- main: protected stable baseline.
- staging: accepted development integration.
- feature/*: scoped feature or migration work.
- fix/*: scoped corrections.
- docs/*: independent documentation changes.

Stable main promotion is a separate release decision.

Review and synchronize the relevant Framework collection
documentation after each accepted module update.

## Release Safety

Technical acceptance is not redistribution clearance.

Do not reuse the original Workshop publication identifier.

Preserve original credits and applicable license notices.

Do not include local game assemblies, diagnostic fixtures,
development backups or private test saves in Workshop packages.
