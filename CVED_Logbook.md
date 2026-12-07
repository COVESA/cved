# CVED Version Logbook

This logbook records how the CVED tree has evolved, starting from the VEDS dataset and continuing version by version.
For each version it lists what was added, removed, moved or changed compared to the previous version.

Contents:

- [Reading guide](#reading-guide)
- [Version overview](#version-overview)
- [Starting point: VEDS](#starting-point-veds)
- [v0.1.0 - Initial CVED (VEDS replica)](#v010---initial-cved-veds-replica)
- [v0.2](#v02)
- [v0.3.0](#v030)
- [v0.3.1](#v031)
- [VEDS traceability in the current tree](#veds-traceability-in-the-current-tree)
- [Observations and open points](#observations-and-open-points)
- [Maintaining this logbook](#maintaining-this-logbook)

## Reading guide

- Paths are given relative to `CVED.AutomatedCrashNotification` unless they start with `CVED.`.
  For example `CrashIncident.Occupants` means `CVED.AutomatedCrashNotification.CrashIncident.Occupants`.
- The version of a tree is the `Major.Minor.Patch` defaults in `spec/Identifier/Version/Version.vspec`
  (`CVED.Identifier.Version.*`). Where this differs from the git tag or the version name used in commit messages, it is noted.
- Node counts are computed by resolving the `#include` statements of `spec/CVED_Specification.vspec` at the given commit.
  The root `CVED` branch is included in the counts.
  Instances (see [v0.3.0](#v030)) are counted as defined in the vspec, i.e. before instance expansion.
- Node types: `rw` = read-write, `ro` = read-only, `branch` = branch, `attribute`/`sensor`/`actuator` = legacy VSS types.
- Commit dates are as recorded in git.

## Version overview

| Version | Git reference | Date | Summary | Nodes (branches / leaves) |
|---------|---------------|------|---------|---------------------------|
| VEDS | [APCO-NENA-21021-2022](#starting-point-veds) | 2022 | The standard CVED is derived from | - |
| v0.1.0 | [`02286a7`](https://github.com/COVESA/CVED/commit/02286a7) | 2026-09-28 | Initial CVED: VEDS replica plus `Context` and `Version` | 125 (27 / 98) |
| v0.1.0 (refactored) | [`9af4dd6`](https://github.com/COVESA/CVED/commit/9af4dd6) | 2026-11-06 | Folder structure refactoring, no change to the content, `Position` include disabled | 118 (24 / 94) |
| v0.2 | tag `v0.2`, [`fe00101`](https://github.com/COVESA/CVED/commit/fe00101), [PR #6](https://github.com/COVESA/CVED/pull/6) | 2026-11-11 (released 2026-11-20) | Occupants and seat layout introduced, occupant data defined as a struct array in a separate types file | 90 (17 / 73) |
| v0.3.0 | [`41ea4d3`](https://github.com/COVESA/CVED/commit/41ea4d3), [PR #7](https://github.com/COVESA/CVED/pull/7) | 2026-12-01 | Struct array replaced by HIM instances, types file removed | 117 (22 / 95) |
| v0.3.1 | [`2c2d398`](https://github.com/COVESA/CVED/commit/2c2d398) to [`2148d7d`](https://github.com/COVESA/CVED/commit/2148d7d) | 2026-12-02 | Time series data, occupant claim, occupant nodes made `rw` | 124 (25 / 99) |

Data structure drawings per version are in the `pics` folder:
[`VEDS-data-structure.png`](pics/VEDS-data-structure.png),
[`CVEDv0.2-data-structure.png`](pics/CVEDv0.2-data-structure.png),
[`CVEDv0.3.0-data-structure.png`](pics/CVEDv0.3.0-data-structure.png),
[`CVEDv0.3.1-data-structure.png`](pics/CVEDv0.3.1-data-structure.png).
There is no drawing for the initial v0.1.0 tree, which is the VEDS structure plus the additions listed below.

## Starting point: VEDS

CVED started as a replica of the **Vehicle Emergency Data Set (VEDS)**, defined in
*APCO/NENA Advanced Automatic Collision Notification (AACN) Vehicle Emergency Data Set (VEDS)*, document `APCO-NENA-21021-2022`.
VEDS is an XML based data set. CVED expresses it in the vspec syntax of the HIM Data profile.

![VEDS data structure](pics/VEDS-data-structure.png)

The VEDS part of the tree is rooted in `CVED.AutomatedCrashNotification` and consists of these branches:

| Branch | Content |
|--------|---------|
| `AutomatedCrashNotification` | Notification level data: `ReceivedDateTime`, `TransmissionDateTime`, `EventVerifiedIndicator`, `DeviceTypeCode`, `AdditionalDetailsText` |
| `IncidentOriginator` (+ `ContactInformation`) | Who originated the notification |
| `AgencyNotified` (+ `ContactInformation`) | Which agency was notified |
| `CrashIncident` | Incident level data, e.g. `FuelLeakingIndicator` |
| `CrashIncident.Location` (+ `LocationAddress`) | Incident location |
| `CrashIncident.CrashPersonRole` | One record per person involved |
| `CrashIncident.CrashPersonRole.Person` (+ `DriverLicense`, `EmergencyContactInformation`) | Person data |
| `CrashIncident.CrashVehicle` | Vehicle data |
| `CrashIncident.CrashVehicle.CrashPulse` | Crash pulse data |
| `CrashIncident.CrashVehicle.Airbag` | Airbag data |
| `CrashIncident.CrashVehicle.Registration` | Registration data |
| `CrashIncident.CrashVehicle.Seat` | Per seat belt and occupancy indicators (`SeatID`, `BeltMonitoredIndicator`, `BeltFastenedIndicator`, `OccupiedIndicator`) |

These are 103 nodes. All of them are `rw` except branches.

## v0.1.0 - Initial CVED (VEDS replica)

Reference: [`02286a7`](https://github.com/COVESA/CVED/commit/02286a7) "Initial CVED creation and README update", 2026-09-28.
The version nodes declare `0.1.0`. This version was never tagged.

### Differences compared to VEDS

The 103 VEDS nodes are carried over unchanged, with the VEDS root branch placed under a new `CVED` root.
In addition, 22 nodes were added that are not part of VEDS:

| Added | Description |
|-------|-------------|
| `CVED` | New root branch |
| `CVED.Version` (`Major`, `Minor`, `Patch`) | CVED version information, `attribute` nodes, default `0.1.0` |
| `CVED.Context.Occupant` (`Weight`, `SeatPosition.Row`, `SeatPosition.Index`) | Additional occupant data not in VEDS |
| `CVED.Context.Vehicle.SeatLayout` (`RowTotal`, `RowLayout`) | Additional vehicle seat layout data not in VEDS |
| `CrashIncident.CrashPersonRole.Person.Position` (`Seat.Row`, `Seat.Index`, `SeatLayout.RowTotal`, `SeatLayout.RowLayout`) | Position of the person in the vehicle, `sensor` nodes |

### Refactoring (still 0.1.0)

Reference: [`9af4dd6`](https://github.com/COVESA/CVED/commit/9af4dd6) "CVED folder structure refactoring", 2026-11-06.

- The flat `spec` folder was reorganized into a folder hierarchy that mirrors the tree
  (e.g. `spec/AutomatedCrashNotification/CrashIncident/CrashVehicle/Airbag/Airbag.vspec`).
  The `#include` statements were updated accordingly.
- `Context.vspec` and `Version.vspec` were moved to `spec/Context` and `spec/Version`.
- The include of `Position` below `Person` was disabled (`##include`). The 7 `Position` nodes are no longer part of the tree.
  The `Context` branch, which holds the same kind of data, remained.
- No VEDS node was changed.

## v0.2

Reference: tag/release `v0.2` (merge commit [`34cb793`](https://github.com/COVESA/CVED/commit/34cb793), released 2026-11-20),
content commit [`fe00101`](https://github.com/COVESA/CVED/commit/fe00101) "CVED version 0.2 created", [PR #6](https://github.com/COVESA/CVED/pull/6).
Drawing: [`CVEDv0.2-data-structure.png`](pics/CVEDv0.2-data-structure.png).

Nodes: 118 -> 90 (+11 / -39).

### Added

| Node | Description |
|------|-------------|
| `CVED.Identifier` | New branch for identification data, replaces `CVED.Version` as the parent of the version data |
| `CVED.Identifier.Domain` | `attribute` string, default `Emergency.Vehicle.COVESA.CVED.Data` |
| `CrashIncident.Occupants` | New branch for occupant data |
| `CrashIncident.Occupants.NumOfOccupants` | `rw` uint8, number of vehicle occupants |
| `CrashIncident.Occupants.Occupant` | `rw` `Types.Occupant[]`, a struct array where each member holds the data of one occupant |
| `CrashIncident.CrashVehicle.Seat.RowTotal` | `rw` uint8, total number of seat rows |
| `CrashIncident.CrashVehicle.Seat.RowLayout` | `rw` uint8[], number of seats per row |
| `spec/types/CVED-Types.vspec` | New types file defining 6 structs (35 nodes): `Occupant`, `CrashPersonRole`, `Person`, `DriverLicense`, `EmergencyContactInformation`, `Seat` |

### Moved

| From | To |
|------|----|
| `CVED.Version.*` | `CVED.Identifier.Version.*` |

### Removed from the main tree

| Node | Replaced by |
|------|-------------|
| `CrashIncident.CrashPersonRole` and everything below it (`Person`, `DriverLicense`, `EmergencyContactInformation`) | Same data, now defined in the `Types` struct definitions and used through `Occupants.Occupant` |
| `CrashIncident.CrashVehicle.Seat.SeatID`, `BeltMonitoredIndicator`, `BeltFastenedIndicator`, `OccupiedIndicator` | `Types.Seat` with `Row`, `Index`, `BeltMonitoredIndicator`, `BeltFastenedIndicator`, `OccupiedIndicator`, `Weight`. `SeatID` (1-9 position code) is replaced by the `Row` and `Index` pair |
| `CVED.Context` (`Occupant.Weight`, `Occupant.SeatPosition.*`, `Vehicle.SeatLayout.*`) | `Types.Seat.Weight`, `Types.Seat.Row`/`Index` and `CrashVehicle.Seat.RowTotal`/`RowLayout`. Note that `RowLayout` changes from uint8 to uint8[] |

### Other changes

- `CrashVehicle.Seat` changes meaning: from a per-seat record (VEDS) to a vehicle level seat layout description (`spec/.../SeatLayout/SeatLayout.vspec`, which defines a branch named `Seat`).
- The occupant, person, driver license, emergency contact and seat data now lives in the types file, which must be passed to the exporter with `-t spec/types/CVED-Types.vspec`.
  README export instructions updated accordingly.

## v0.3.0

Reference: [`41ea4d3`](https://github.com/COVESA/CVED/commit/41ea4d3) "CVED version 0.3: replace Occupant struct array with HIM instances",
[PR #7](https://github.com/COVESA/CVED/pull/7), 2026-12-01. Drawing added in [`7d65186`](https://github.com/COVESA/CVED/commit/7d65186).
Drawing: [`CVEDv0.3.0-data-structure.png`](pics/CVEDv0.3.0-data-structure.png).
This version was not tagged or released.

Nodes: 90 -> 117 (+28 / -1, 3 changed).

The struct array is replaced by a branch with HIM instances. Each occupant is now represented by an instance of the `Occupants` branch,
which makes the occupant data ordinary tree nodes instead of struct properties.

### Added

All leaf nodes are `ro`, below `CrashIncident.Occupants` (instance-expanded as `Occupant1` - `Occupant5`):

| Node | Description |
|------|-------------|
| `CrashPersonRole` | `PersonID`, `PersonRoleCategoryCode`, `RoleofPersonID` |
| `CrashPersonRole.Person` | `PersonFullName`, `DateOfBirth`, `Sex`, `PrimaryLanguageCategoryCode`, `HearingImpairedIndicator`, `MobilityImpairedIndicator`, `SpeechImpairedIndicator`, `OtherConditionsText` |
| `CrashPersonRole.Person.DriverLicense` | `DriverLicenseID`, `DriverLicenseState` |
| `CrashPersonRole.Person.EmergencyContactInformation` | `ContactID`, `EmergencyContactName`, `EmergencyContactAddressFullText`, `EmergencyContactPrimaryDeviceID` |
| `CrashPersonRole.Person.Seat` | `Row`, `Index`, `BeltMonitoredIndicator`, `BeltFastenedIndicator`, `OccupiedIndicator`, `Weight` |

### Removed

| Node | Reason |
|------|--------|
| `CrashIncident.Occupants.Occupant` (`Types.Occupant[]`) | Replaced by instances |
| `spec/types/CVED-Types.vspec` | No longer needed. All 6 structs are replaced by branches. |

### Changed

| Node | Change |
|------|--------|
| `CrashIncident.Occupants` | `instances: Occupant[1,5]` added. One instance per occupant, maximum 5 |
| `CrashIncident.Occupants.NumOfOccupants` | `rw` -> `ro`, `instantiate: false` (one value for the branch, not per instance) |
| `CVED.Identifier.Version.Minor` | Default 1 -> 3 (version 0.3.0) |

### Other changes

- The misspelled `EmergencyContactInformation.Emergency ContactAddressFullText` (space in the name, inherited from the VEDS replica) is now `EmergencyContactAddressFullText`.
- The exporter command in the README no longer uses the `-t` / `--types-output` parameters.

## v0.3.1

Reference: commits [`2c2d398`](https://github.com/COVESA/CVED/commit/2c2d398), [`92e3124`](https://github.com/COVESA/CVED/commit/92e3124),
[`722b065`](https://github.com/COVESA/CVED/commit/722b065), [`ee0d61e`](https://github.com/COVESA/CVED/commit/ee0d61e),
[`2148d7d`](https://github.com/COVESA/CVED/commit/2148d7d), 2026-12-02.
Drawing: [`CVEDv0.3.1-data-structure.png`](pics/CVEDv0.3.1-data-structure.png).
The version nodes read `0.3.1` from `ee0d61e`. This version was not tagged or released.

Nodes: 117 -> 124 (+7 / -0, 28 changed).

### Added

| Node | Description |
|------|-------------|
| `CrashIncident.CrashVehicle.CrashPulse.TimeSeries` | New branch for time series data |
| `...TimeSeries.Speed` | `rw` float[], km/h |
| `...TimeSeries.Acceleration.Longitudinal` | `rw` float[], m/s^2, longitudinal (X) acceleration, axes per ISO 8855 |
| `...TimeSeries.AngularVelocity.Roll` | `rw` float[], degrees/s, rotation rate around X, axes per ISO 8855 |
| `CrashIncident.Occupants.CrashPersonRole.Claim` | `rw` string, verifiable credential for occupant data |

(`TimeSeries`, `Acceleration` and `AngularVelocity` are branches, so the five rows above add 7 nodes.)

### Changed

| Node | Change |
|------|--------|
| All 24 occupant nodes from v0.3.0 (`NumOfOccupants` and everything below `CrashPersonRole`) | `ro` -> `rw` |
| `CVED.Identifier.Domain`, `Version.Major`, `Version.Minor`, `Version.Patch` | `attribute` -> `ro` |
| `CVED.Identifier.Version.Patch` | Default 0 -> 1 (version 0.3.1) |
| `TimeSeries` leaf nodes | Initially added as `actuator`, changed to `rw` within the same release |
| `CrashPersonRole.Claim` | Initially added as `ro`, changed to `rw` within the same release |

### Removed

Nothing.

## VEDS traceability in the current tree

Of the 103 VEDS nodes, as of v0.3.1:

| Status | Nodes | Detail |
|--------|-------|--------|
| Unchanged, same path and same definition | 78 | `AutomatedCrashNotification`, `IncidentOriginator`, `AgencyNotified`, `Location`, `CrashIncident` (own nodes), `CrashVehicle`, `CrashPulse`, `Airbag`, `Registration`, the `ContactInformation` branches, and the `CrashVehicle.Seat` branch node itself (which now has a different content, see v0.2) |
| Moved to `CrashIncident.Occupants.*` | 24 | 21 nodes of `CrashPersonRole`, `Person`, `DriverLicense` and `EmergencyContactInformation`, plus the 3 seat indicators (`BeltMonitoredIndicator`, `BeltFastenedIndicator`, `OccupiedIndicator`) which now are below `Person.Seat`. One node was renamed (`Emergency ContactAddressFullText` -> `EmergencyContactAddressFullText`). Node type changed from `rw` to `ro` in v0.3.0 and back to `rw` in v0.3.1 |
| Removed | 1 | `CrashVehicle.Seat.SeatID`, replaced by `Person.Seat.Row` and `Person.Seat.Index` |

78 + 24 + 1 = 103.
Nodes in the current tree that are not in VEDS:

- `CVED` root and `CVED.Identifier` (`Domain`, `Version.Major/Minor/Patch`)
- `CrashIncident.Occupants` (`NumOfOccupants`, instances) and `CrashPersonRole.Claim`
- `CrashPersonRole.Person.Seat.Row`, `Index` and `Weight`
- `CrashVehicle.Seat.RowTotal` and `RowLayout`
- `CrashVehicle.CrashPulse.TimeSeries` and below

## Observations and open points

These are inconsistencies found while compiling the logbook. They are listed for the working group to decide on, nothing has been changed in the specification.

1. **Version nodes in tag `v0.2`.** The `v0.2` tag and release contain version nodes that still declare `0.1.0`. The tree was first set to Minor = 3 in v0.3.0.
2. **Missing tags.** Only `v0.2` is tagged/released. `v0.3.0` and `v0.3.1` have no tag or release.
3. **Maximum number of occupants.** `Occupants` has `instances: Occupant[1,5]`, a maximum of 5 occupants. The `VehicleBodyType` code list inherited from VEDS includes buses and motor coaches, which can carry more occupants.
4. **Time series.** `TimeSeries` nodes are plain `float[]` arrays. There are no nodes for sampling interval, start time or time stamps, so the time basis of the samples is not defined by the tree.
5. **Seat layout vs. seat.** The vspec file `SeatLayout/SeatLayout.vspec` defines a branch called `Seat`, and a second `Seat` branch exists per occupant. The two have different content.
6. **`CrashPersonRole.PersonID` and `RoleofPersonID`.** The VEDS XML link between role and person (`RoleOfPersonReference`) is kept as a string, while Person is a child branch in the same instance.
   The reference may therefore be redundant in the current tree. This is for the working group to confirm.

## Maintaining this logbook

For each new version, add a section after the latest one using this structure, and update the [overview table](#version-overview):

```
## vX.Y.Z

Reference: tag / commits / PR, date. Drawing: pics/CVEDvX.Y.Z-data-structure.png.
Nodes: <previous> -> <new> (+added / -removed, changed)

### Added
### Removed
### Moved
### Changed
```

The node counts and the lists of added, removed and changed nodes can be derived by exporting the tree of the two versions
with the [extended VSS-tools exporter](README.md#how-to-install-and-use-the-extended-vss-tools-exporter) and comparing the resulting YAML files.
Remember to also update the `Major`, `Minor` and `Patch` defaults in `spec/Identifier/Version/Version.vspec` as part of a version change.
