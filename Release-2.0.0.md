# 2.0.0 Release Plan

- [Release Notes](https://github.com/openmobilityfoundation/mobility-data-specification/releases/tag/2.0.0-rc1)
- [Release Candidate PR](https://github.com/openmobilityfoundation/mobility-data-specification/pull/837)
- 2.0.0 Milestone: [Issues and Pull Requests](https://github.com/openmobilityfoundation/mobility-data-specification/milestone/12)
- [Working Group Meetings](https://github.com/openmobilityfoundation/mobility-data-specification/wiki/2.0.0-Release-Planning-Meetings)

## Version

According to our semantic versioning, this is a [major release](https://github.com/openmobilityfoundation/governance/blob/main/technical/ReleaseGuidelines.md#versioning) and includes items that **will break** the previous functionality of 1.x.

## Task Forces

Working Group members can align to each of these task forces, in scope for MDS 2.0, based on their interest, and report progress back to the WG.

* [Modes Architecture WG Task Force](https://github.com/openmobilityfoundation/mobility-data-specification/wiki/Modes-Architecture-WG-Task-Force)
* [Policy Reimagining WG Task Force](https://github.com/openmobilityfoundation/mobility-data-specification/wiki/Policy-Reimagining-WG-Task-Force)
* [Unification WG Task Force](https://github.com/openmobilityfoundation/mobility-data-specification/wiki/Unification-WG-Task-Force)

## Features

The 2.0.0 major release includes the following features.

### **Modes Architecture** 

Updating MDS to support multiple modes

- #[574](https://github.com/openmobilityfoundation/mobility-data-specification/issues/574) - Support for multiple modes/services in MDS 
- #[652](https://github.com/openmobilityfoundation/mobility-data-specification/discussions/652) - Discussion area 
- [Extending MDS to New Modes](https://docs.google.com/document/d/1fcvSozqDq5iozcexVAc9mtMxOflNFhj8a27pcphVS-E/edit#) - planning document

✏️ _Updates the base of MDS to have some shared objects and fields, and specific fields as needed for each mode._

* Mode Attributes - Some fields used across MDS APIs are defined in more detail within each mode.
   * Journey ID - allows multiple trip segments to be referentially linked together. 
   * Trip Type - allows the purpose of each trip segment to be described.
   * Trip Attributes - allows additional mode-specific information about the nature of a trip to be described, a list of allowed attributes and values. 
   * Vehicle Attributes - returns a list of allowed vehicle attributes and values for the operative mode. 
   * Accessibility Options - returns a list of allowed accessibility attributes and values for the operative mode.
* Mode Properties - Defined properties within each mode, and pulled from options defined in a global location.
   * Vehicle States - Vehicle states are used to define the disposition of individual vehicles and fleets of vehicles. 
   * Event Types - Event types are the possible transitions between vehicle states.
   * State Transitions - Possible combinations of how the vehicle state changes in response to each event type. 
   * State Machine Diagram - The State Machine Diagram visually shows the state transitions. 

✏️ _Adds specific modes to MDS, with help from Member Networks, and existing real world data exchanges between operators, agencies, and solution providers._

✏️ _Operators must register a unique UUID for each mode they operate under. E.g. "Mobility Company A" may operate bike share and taxis, so they would need to [register a provider ID](/modes/README.md#provider-id) for each of these modes: `micromobility`, `passenger-services`._

**Passenger Services**
- #[95](https://github.com/openmobilityfoundation/mobility-data-specification/issues/95) - Passenger services/TNC/taxi support 

**Delivery Robots**
- #[782](https://github.com/openmobilityfoundation/mobility-data-specification/issues/782) - Support for self driving or remotely piloted vehicles like delivery robots 

**Car Share**
- #[640](https://github.com/openmobilityfoundation/mobility-data-specification/issues/640) - Carshare Support including bringing some vehicle properties from GBFS

Work to bring modes together

- #[805](https://github.com/openmobilityfoundation/mobility-data-specification/issues/805) - Add a "Data Provider UUID" to MDS

✏️ _New data provider id allows endpoints to include who is producing and serving up the data. Software companies and solution providers are [encouraged to register](https://github.com/openmobilityfoundation/mobility-data-specification/tree/feature-modes-cleanup#software-companies-using-mds) for their own global UUID now to serve up operator or agency data with MDS._

- #[614](https://github.com/openmobilityfoundation/mobility-data-specification/issues/614) - Support for Modes in Policy, specify which mode your policy applies to

<p align="center">
<img src="https://i.imgur.com/vnN3ljL.png" width="500">
</p>

### **Policy Reimagining**

A reimagining of Policy, including:

- #[621](https://github.com/openmobilityfoundation/mobility-data-specification/issues/621) - Better support for fee schedules
- #[620](https://github.com/openmobilityfoundation/mobility-data-specification/issues/620) - Support utilization policies
- #[619](https://github.com/openmobilityfoundation/mobility-data-specification/issues/619) - Clarify minimum vehicle distribution
- #[618](https://github.com/openmobilityfoundation/mobility-data-specification/issues/618) - Support vehicle distribution by percent
- #[614](https://github.com/openmobilityfoundation/mobility-data-specification/issues/614) - Multimodal support in Policy
- #[711](https://github.com/openmobilityfoundation/mobility-data-specification/issues/711) - Clarification on dwell time duration
- #[704](https://github.com/openmobilityfoundation/mobility-data-specification/issues/704) - Clarification on possible values of rule_units
- #[674](https://github.com/openmobilityfoundation/mobility-data-specification/issues/674) - Move Stops out of beta
- #[824](https://github.com/openmobilityfoundation/mobility-data-specification/pull/824/files) - Policy is now public
- #[834](https://github.com/openmobilityfoundation/mobility-data-specification/pull/834) - Updating and ending policy clarification
- #[749](https://github.com/openmobilityfoundation/mobility-data-specification/issues/749) - Lookback period clarification 

✏️ _Top ten most common policies are clearly defined, edge cases (dwell time, trip definition, rule units, updating/ending policies, lookback periods) are clarified, Stops is out of beta, and Policy feeds are public._

#### **Policy Requirements**

- #[681](https://github.com/openmobilityfoundation/mobility-data-specification/issues/681) - Support to reference external use cases
- #[682](https://github.com/openmobilityfoundation/mobility-data-specification/issues/682) - Move out of beta

✏️ _Requirements now supports linking to external use cases, and is moved out of beta because of adoption._

### **Agency/Provider Unification**

- #[759](https://github.com/openmobilityfoundation/mobility-data-specification/issues/759) - MDS Agency and Provider Unification
  - Endpoints are now identical
  - Data objects are now identical, referenced in new data-type.md file
  - Distinction between Agency and Provider is now simply pushing data to agencies, or pulling data from operators
- #[550](https://github.com/openmobilityfoundation/mobility-data-specification/issues/550) - Agency trips (related to Unification)
- #[722](https://github.com/openmobilityfoundation/mobility-data-specification/issues/722) - Adding trip data to Agency
(https://github.com/openmobilityfoundation/mobility-data-specification/issues/770)

✏️ _The only difference between Agency and Provider is that with Agency operators PUSH data to cities, and with Provider cities PULL data from operators. Both share the same data types, referenced in a new file, with the same endpoints and fields available._

✏️ _Trip telemetry points are no longer in the trips endpoint directly, instead referenced in their own telemetry endpoint. Start and end location only is available in trips._

### Provider

- #[Updates to provider reports](https://github.com/openmobilityfoundation/mobility-data-specification/pulls?q=is%3Apr+is%3Aclosed+label%3AReports) including header, date format, column names, and adaptive scooter special group type

✏️ _Reports have a new adaptive scooter special group type, and improved formatting._

### Geography

- #[824](https://github.com/openmobilityfoundation/mobility-data-specification/pull/824/files) - Geography is now public, and removed from Policy

✏️ _The Geography endpoint is public._

### Jurisdiction

- #[824](https://github.com/openmobilityfoundation/mobility-data-specification/pull/824/files) - Jurisdiction is now public

✏️ _The Jurisdiction endpoint is public._

### **Admin/General Changes**

- Update [state machine diagram](https://docs.google.com/presentation/d/1fHdq1efbN5GSFDLF4en-oA_BYPXQKbbIbHff6iROJKA/edit?usp=sharing) and create 3 new diagrams for each new modes
- Remove Schema and instead link to OpenAPI repo #[281](https://github.com/openmobilityfoundation/mobility-data-specification/issues/281)
- Remove Geography from Policy #[816](https://github.com/openmobilityfoundation/mobility-data-specification/issues/816)
- Authorization consistency across MDS #[584](https://github.com/openmobilityfoundation/mobility-data-specification/issues/584)
- Make GBFS optional for some modes #[769](https://github.com/openmobilityfoundation/mobility-data-specification/issues/769)
- Align vehicle types to GBFS #[692](https://github.com/openmobilityfoundation/mobility-data-specification/issues/692)
- Added maintenance_pick_up event for out of PROW work #[595](https://github.com/openmobilityfoundation/mobility-data-specification/issues/595)
- Ability to send tip overs, surface type, and parking validation data if available from sensors #[829](https://github.com/openmobilityfoundation/mobility-data-specification/pull/829)
- Vertical accuracy for GPS telemetry #[661](https://github.com/openmobilityfoundation/mobility-data-specification/issues/661)
- All vehicle states are now clearly in or out of the right of way, no unknown state #[770](https://github.com/openmobilityfoundation/mobility-data-specification/issues/770)
- Lots of new provider IDs added

✏️ _OpenAPI support in place of JSON Schema allows easier building of real-time MDS endpoint validation, and interactive documentation on Stoplight._

✏️ _Updated MDS alignment with GBFS to include all of their vehicle types (including seated scooter) and the addition of new ones for modes (bus, truck, delivery robot, motorcycle), all propulsion types, and to require GBFS for only micromobility and car share (delivery robots and passenger services are option, but not well supported in GBFS)._

✏️ _New optional fields to include sensors now available and in use in the field by many micromobility companies for tip overs, surface type, and parking validation._

✏️ _All vehicle states are clearly in or out of the right of way, no "unknown" state._

## Meetings

Full details are in the [Working Group Meetings](https://github.com/openmobilityfoundation/mobility-data-specification/wiki#omf-meetings) agendas, and topics are listed in the description of each [OMF public calendar](https://github.com/openmobilityfoundation/mobility-data-specification/wiki#omf-public-calendar) event.  

See a [full list of all release meetings](https://github.com/openmobilityfoundation/mobility-data-specification/wiki/2.0.0-Release-Planning-Meetings).

## Timeline

### Approval

| | Date | Name |
|---|---|---|
| 🟥 | May   | Start next release work |
| 🟥 | May   | Official Release Published |
| 🟥 | Apr   | Board Review and Approval |
| 🟥 | Mar   | Technology Council Recommend to Board |
| 🟡 | Mar 2023   | Technology Council Review |

### Development

| | Date | Name |
|---|---|---|
| ✅ | 2022-02-16  | [Release Candidate](https://github.com/openmobilityfoundation/mobility-data-specification/releases/tag/2.0.0-rc1) ready |
| ✅ | Jan-Feb   | RC Finalization |
| ✅ | 2022-02-09 | **[Checkpoint 4 - Review](https://github.com/openmobilityfoundation/governance/wiki/Release-2.0.0-Checkpoint-Review)** - WGSC |
| ✅ | Dec-Jan  | Decisions and Consensus |
| ✅ | 2022-01-12 | **[Checkpoint 3 - Consensus](https://github.com/openmobilityfoundation/governance/wiki/Release-2.0.0-Checkpoint-Consensus)** - WGSC |
| ✅ | 2022-10-20 | **[Checkpoint 2 - Midway](https://github.com/openmobilityfoundation/governance/wiki/Release-2.0.0-Checkpoint-Midway)** - WGSC |
| ✅ | Feb - Nov 2022  | Implementation and Coding |

### Planning

| | Date | Name |
|---|---|---|
| ✅ | Jan - Feb 2022      | Feature Proposals |
| ✅ | 2022-02-24 | **[Checkpoint 1 - Plan](https://github.com/openmobilityfoundation/governance/wiki/Release-2.0.0-Checkpoint-Plan)** - WGSC |
| ✅ | Oct - Dec    | Set Goals |
| ✅ | 2021-11-04 | [MDS 1.2.0 Released](https://github.com/openmobilityfoundation/governance/wiki/Release-1.2.0) |
| ✅ | 2021-10-28     | [Release start](https://github.com/openmobilityfoundation/mobility-data-specification/wiki/Web-conference-notes,-2021.10.28-(MDS-Working-Group)) |
| ✅ | October 2021 | Release preparation |

_Status Key:_ 

- ✅ Complete
- 🟡 In Progress
- 🟥 Not Started