# GrimWorld 40,000 - Aspectus Imperialis [Unofficial Continuation]

![GrimWorld Aspectus Imperialis](About/Preview.png)

![RimWorld](https://img.shields.io/badge/RimWorld-1.7-orange)
![Version](https://img.shields.io/badge/Version-1.0.0-blue)
![Status](https://img.shields.io/badge/Status-Active_Development-green)
![Continuation](https://img.shields.io/badge/Continuation-Unofficial-yellow)
![License](https://img.shields.io/badge/License-CC_BY--NC--SA_4.0-lightgrey)

## About

Aspectus Imperialis provides Imperial furniture, decorations,
lighting and structures for the GrimWorld 40,000 collection.

This independently maintained unofficial continuation by
Harrow Krodarius preserves and restores the work of the
Original GrimWorld Team for RimWorld 1.7.

For the most up-to-date information regarding migration progress,
planned features, compatibility fixes, known issues and upcoming
development, please consult the
[GrimWorld Development Board](https://github.com/users/HarrowKrodarius/projects/2).
The development board is the primary source for current
development status across the GrimWorld collection.

## Content

The module contains:

- Common and noble beds.
- Prisoner and Medicae beds.
- Common and noble tables and chairs.
- Common and royal hearths.
- Candles and wall lamps.
- Imperial rugs and statues.
- Two-tile and three-tile heavy gates.
- The Imperial psythrone.
- Associated research and construction definitions.

The migration preserves the existing content and does not
introduce new furniture or gameplay balance changes.

## Development Status

| Property | Status |
| --- | --- |
| Supported RimWorld version | 1.7 |
| Module version | 1.0.0 release candidate |
| Module type | Content-only |
| Local compilation | Not required |
| Repository organization | Complete |
| Technical migration acceptance | Passed within documented scope |
| Development integration | Technical acceptance and remote staging integration complete; release permissions remain under maintainer responsibility |
| Workshop release | Pending collection release readiness |

Historical RimWorld 1.6 files remain preserved but are not an
actively maintained or newly validated game version.

## Requirements

| Dependency | Requirement |
| --- | --- |
| RimWorld 1.7 | Required |
| GrimWorld Framework | Required |
| Core Imperialis | Required |
| Harmony | Required through Framework |
| Vanilla Expanded Framework | Required through Core |
| Royalty | Optional integration |

GrimWorld Framework and Core Imperialis are explicitly declared
as module dependencies.

Module release versions are informational and independently
maintained. No exact or minimum GrimWorld dependency version
restrictions are enforced by this module.

Package ID: `Grimworld.AspectusImperialis`

## Installation

Install the maintained GrimWorld repositories inside the
RimWorld Mods directory.

Recommended foundational load order:

1. Harmony.
2. RimWorld and installed official expansions.
3. Vanilla Expanded Framework.
4. GrimWorld Framework.
5. Core Imperialis.
6. Aspectus Imperialis.

Use compatible development or release revisions of the collection.

Do not enable the original and continuation versions of the
same module simultaneously, as they retain the same package ID.

Back up existing saves before changing installed mod versions.

### Steam Workshop

The original Workshop publication identifier has been removed
from the continuation's active metadata.

No new continuation Workshop publication is announced here.

The initial collection-wide release belongs to Phase 02 and
remains subject to collection acceptance and applicable
redistribution permissions.

## RimWorld 1.7 Migration

### Fireplace Implementation

The original active distribution contained two legacy fireplace
assemblies with overlapping component identities.

The existing production hearth definitions already use the native
RimWorld fire overlay implementation.

The available fireplace source was investigated and temporarily
migrated to .NET 10. Dedicated testing and historical investigation
subsequently established that retaining this custom component
was unnecessary for the inspected production content.

Both legacy fireplace assemblies and their obsolete active
development project have therefore been retired.

The original implementation remains available through preserved
Git history. Historical RimWorld 1.6 files remain unchanged.

Native hearth definitions and existing fire rendering behavior
are preserved.

The final Aspectus distribution requires no local C# compilation.

### Repository Standardization

- Established explicit Framework and Core dependencies.
- Preserved the original module package ID.
- Added native independent module version metadata.
- Removed the original Workshop publication identifier.
- Relocated 189 shared textures to Common/Textures.
- Organized 12 definition XML files by definition type and purpose.
- Organized the active structural patch.
- Retired obsolete active fireplace instructions.
- Preserved historical content and existing DLC loading conditions.

All relocated XML definitions and textures remain byte-identical.
Existing definition identifiers and texture paths remain unchanged.

## Repository Structure

    Aspectus-Imperialis/
    |-- 1.6/
    |-- 1.7/
    |   |-- Defs/
    |   |   |-- DesignationCategoryDefs/
    |   |   |-- ResearchProjectDefs/
    |   |   `-- ThingDefs_Buildings/
    |   |       |-- Decorations/
    |   |       |-- Furniture/
    |   |       |-- Lighting/
    |   |       `-- Structures/
    |   `-- Patches/
    |       `-- Structures/
    |-- About/
    |-- Common/
    |   `-- Textures/
    |-- Royalty/
    |   `-- Patches/
    |-- LoadFolders.xml
    |-- BUILDING.md
    |-- LICENSE
    |-- NOTICE.md
    |-- README.md
    `-- ROADMAP.md

The shared Royalty directory is retained because both historical
and active load configurations reference it.

## Validation

### Original Runtime Baseline

The corrected original diagnostic specification passed 88/88
runtime checks and 66/66 in-game assertions.

Run ID: `0f9d6cd0780a47bfaf13e7716ff01bcd`.

### Final Automated Runtime Acceptance

After fireplace retirement, content organization and versioning:

| Validation | Royalty enabled | Royalty disabled |
| --- | --- | --- |
| Runtime checks | 91/91 | 91/91 |
| In-game assertions | 66/66 | 66/66 |
| Detected error markers | 0 | 0 |
| Native process exit code | 0 | 0 |
| Fresh native game log | Collected | Collected |
| Protected distributions | Unchanged | Unchanged |
| Original saves and configuration | Unchanged | Unchanged |

The accepted profiles verify all 52 concrete Aspectus definitions,
ten relevant Core definitions and absence of the retired
fireplace assemblies.

Final acceptance run IDs:

- Royalty enabled: `87d17af7f22149e182ddacf8bd9832ee`.
- Royalty disabled: `4039634e49da402e827c75e13eb748e8`.

### Manual Gameplay and Save Acceptance

| Test scope | Result |
| --- | --- |
| Representative production furniture gameplay | 22/22 passed |
| Production save reload after fireplace retirement | 8/8 passed |
| Post-organization production save regression | 5/5 passed |

The representative gameplay session covered hearths, gates,
beds, Medicae facilities, royal furniture, statues, rugs,
lighting and related construction commands.

The tested production colony remained loadable after retirement
of the custom fireplace assemblies and content reorganization.

Manual gameplay observations are tester-reported. Fresh native
Player.log collection was unavailable for the manual launcher.
The automated runtime tests successfully retained native logs.

Earlier development-only custom fireplace tests identified
rendering failures. Those tests are superseded by the retirement
decision and are not represented as successful gameplay tests.

### Content Integrity

Final technical verification confirmed:

- 223 protected distribution and metadata files.
- 48 concrete ThingDefs.
- Three ResearchProjectDefs.
- One DesignationCategoryDef.
- Six abstract ThingDefs.
- All 189 shared textures preserved.
- Historical 1.6 content unchanged.
- Both active patch documents valid.
- No active local runtime assemblies.
- Original saves and configuration unchanged.

Technical acceptance applies only to the tested distributions,
profiles and scenarios.

## Known Limitations

The following areas remain outside the completed migration scope:

- Complete Base Game and official DLC compatibility matrix.
- Dedicated Royalty-disabled gameplay investigation.
- Throne class and inherited meditation configuration review.
- Ideology ritual and style integration review.
- Odyssey gravship and vacuum behavior for heavy gates.
- Broader third-party mod compatibility.
- Historical save compatibility outside the tested colony.
- Manual native gameplay log collection.
- Final collection-wide redistribution and release review.

All seven inspected Core and Aspectus door definitions inherit
native DoorBase vacuum exchange configuration. The two Aspectus
gates explicitly declare airtightness.

This establishes XML configuration evidence, not complete
gravship or vacuum gameplay acceptance.

The collection-wide compatibility audit must be completed
before Phase 02.

## Development

Aspectus is a content-only module.

No local C# compilation is required. See [BUILDING.md](BUILDING.md)
for development and validation procedures.

The shared technical functionality belongs in GrimWorld Framework.
Shared Imperial resources and definitions belong in Core Imperialis.

Aspectus owns its module-specific furniture, structures,
decorations, research and related patches.

See [ROADMAP.md](ROADMAP.md) for the module development scope.

## Credits and Licensing

Full credit for the original content belongs to the Original
GrimWorld Team and its respective contributors.

Original contributor names are preserved in [NOTICE.md](NOTICE.md).

The original Aspectus Workshop listing declares Creative Commons
Attribution-NonCommercial-ShareAlike 4.0 International licensing.

Material covered by that license remains subject to its terms.
Continuation adaptations of that material use the same license
to the extent that the maintainer holds the necessary rights.

See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).

This does not establish blanket permission for third-party
assets, historical assemblies or underlying intellectual property.

## AI-Assisted Development

AI tools, including ChatGPT, assist with investigation, debugging,
implementation, documentation and testing.

The maintainer reviews changes and remains responsible for
development decisions, validation and published releases.

AI assistance does not alter original contributor ownership
or attribution.

## Project Links

- [Original Aspectus repository](https://github.com/GrimWorld-40-000/Aspectus-Imperialis)
- [Original Workshop publication](https://steamcommunity.com/sharedfiles/filedetails/?id=3352097566)
- [Aspectus continuation](https://github.com/HarrowKrodarius/Aspectus-Imperialis)
- [GrimWorld Framework](https://github.com/HarrowKrodarius/GrimWorld-Framework)
- [Core Imperialis](https://github.com/HarrowKrodarius/Core-Imperialis)
- [Development Board](https://github.com/users/HarrowKrodarius/projects/2)
- [Collection roadmap](https://github.com/HarrowKrodarius/GrimWorld-Framework/blob/staging/ROADMAP.md)
- [Collection compatibility](https://github.com/HarrowKrodarius/GrimWorld-Framework/blob/staging/COMPATIBILITY.md)

## Disclaimer

This non-commercial community continuation is unofficial
and is not affiliated with, sponsored by or endorsed by the
Original GrimWorld Team, Ludeon Studios or Games Workshop.

Warhammer 40,000 and associated intellectual property belong
to their respective rights holders.

Public distribution remains subject to applicable permissions.

---

**Preserve. Restore. Modernize. Expand.**

*Unofficially continued by Harrow Krodarius.*

For the most up-to-date information regarding migration progress, planned features, compatibility fixes, known issues and upcoming development, please consult the [GrimWorld Development Board](https://github.com/users/HarrowKrodarius/projects/2). The development board is the primary source for current development status across the GrimWorld collection.
