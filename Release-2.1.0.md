# 2.1.0 Release Plan

**Approved and Published July 7, 2026.**

- 2.1.0 Milestone: [All Issues and Pull Requests](https://github.com/openmobilityfoundation/mobility-data-specification/milestone/17)
   - [Release branch](https://github.com/openmobilityfoundation/mobility-data-specification/tree/release-2.1.0)
   - [Release Pull Request](https://github.com/openmobilityfoundation/mobility-data-specification/pull/979)
   - [Release Notes](https://github.com/openmobilityfoundation/mobility-data-specification/releases/tag/2.1.0-rc1) (candidate)
- [Working Group Meetings](https://github.com/openmobilityfoundation/mobility-data-specification/wiki/2.1.0-Release-Planning-Meetings)

## Top Features

1. **Modes Overhaul**: Clear support for many existing and new services, modes, vehicles, and programs
1. **Incidents and Crashes**: New endpoint to capture crashes and incidents like unplanned stops, remote takeovers, ADS dis/engagement, tip overs, harsh braking/acceleration, near misses, vandalism, and theft
1. **Delivery**:  Full support for delivery of goods, food, packages, and freight, including sidewalk robots and app/gig deliveries
1. **Transit fixed route**: Support for bus/shuttle/fixed route/fleets and connecting to GTFS trips, stops, and schedules
1. **For-hire Autonomous Vehicles**: Clearer that MDS fully supports autonomous for-hire services (robotaxis), both sending and receiving data, and special understanding stopping and operational events
1. **Real-time Digital Policy**: Better real-time solutions and geofencing down to the second, and a new push option
1. **Enforcement and Violations**: Understand, record, and connect to reports and resolutions

## Version

According to our semantic versioning, this is a [minor release](https://github.com/openmobilityfoundation/governance/blob/main/technical/ReleaseGuidelines.md#versioning) and includes items that **will not break** the previous functionality of 2.x.

## Features

The 2.1.0 release may include the following features.

**General**

1. Connections to CDS and other specs with External References [#731](https://github.com/openmobilityfoundation/mobility-data-specification/issues/731), PR #[946](https://github.com/openmobilityfoundation/mobility-data-specification/pull/946)
1. Move 2021 Stops, Metrics, Jurisdiction out of Beta #[638](https://github.com/openmobilityfoundation/mobility-data-specification/issues/638), #[671](https://github.com/openmobilityfoundation/mobility-data-specification/issues/671), #[673](https://github.com/openmobilityfoundation/mobility-data-specification/issues/673)
1. Custom Attributes #[984](https://github.com/openmobilityfoundation/mobility-data-specification/pull/984)

**Provider/Agency**

1. Add lifecycle operations service start and end to Vehicles [#899](https://github.com/openmobilityfoundation/mobility-data-specification/issues/899), PR #[931](https://github.com/openmobilityfoundation/mobility-data-specification/pull/931)
1. Clarify start, stop, cancel, end events #[758](https://github.com/openmobilityfoundation/mobility-data-specification/issues/758) 
1. Clarify relationship between Vehicles and Vehicles/status #[955](https://github.com/openmobilityfoundation/mobility-data-specification/pull/955)
1. Multiple /vehicles requests at once #[924](https://github.com/openmobilityfoundation/mobility-data-specification/issues/924)

**New Feature**

1. Incident and crash information, both historic and real-time, for all Modes [#613](https://github.com/openmobilityfoundation/mobility-data-specification/issues/613), PR #[944](https://github.com/openmobilityfoundation/mobility-data-specification/pull/944)
   1. Includes enforcement and violation information if relevant

**Policy**

1. Improved support for real-time Policy for emergency response [#906](https://github.com/openmobilityfoundation/mobility-data-specification/issues/906) 
   1. PR #[928](https://github.com/openmobilityfoundation/mobility-data-specification/pull/928)
   1. Option to push Policy PR #[951](https://github.com/openmobilityfoundation/mobility-data-specification/pull/951)
1. Clarify Policy can require Authorization #[915](https://github.com/openmobilityfoundation/mobility-data-specification/issues/915), PR #[949](https://github.com/openmobilityfoundation/mobility-data-specification/pull/949)
1. Rule unit of distance travelled #[908](https://github.com/openmobilityfoundation/mobility-data-specification/issues/908), PR #[950](https://github.com/openmobilityfoundation/mobility-data-specification/pull/950)
1. Add geographies to Policy Requirements #[873](https://github.com/openmobilityfoundation/mobility-data-specification/issues/873), PR #[930](https://github.com/openmobilityfoundation/mobility-data-specification/pull/930)

**Passenger Services**

1. Clearer support for AV taxis (aka robotaxis) within Passenger Services mode [#905](https://github.com/openmobilityfoundation/mobility-data-specification/issues/905)
1. Support for busses, commuter shuttles, fixed route operations, fleets #[927](https://github.com/openmobilityfoundation/mobility-data-specification/pull/927)

**Car Share**

1. More details in car share mode 
   1. New car type field [#869](https://github.com/openmobilityfoundation/mobility-data-specification/issues/869)
   1. More vehicle attributes [#870](https://github.com/openmobilityfoundation/mobility-data-specification/issues/870)

**Delivery**

1. Support for general food, goods, package delivery #[957](https://github.com/openmobilityfoundation/mobility-data-specification/issues/957), #[959](https://github.com/openmobilityfoundation/mobility-data-specification/pull/959)

**Modes**

1. Clearly defining and expanding scope of modes to various services. Includes new mode names: Micromobility, Passenger, Fleet, and Delivery.

_These improvements stem from on-the-ground experience, learnings, and needs of OMF member cities and companies._

## Meetings

Full details are in the [Working Group Meetings](https://github.com/openmobilityfoundation/mobility-data-specification/wiki#omf-meetings) agendas, and topics are listed in the description of each [OMF public calendar](https://github.com/openmobilityfoundation/mobility-data-specification/wiki#omf-public-calendar) event.  

See a [full list of all release meetings](https://github.com/openmobilityfoundation/mobility-data-specification/wiki/2.1.0-Release-Planning-Meetings).

## Timeline

### Approval

| | Date | Name |
|---|---|---|
| 🟥 | TBD   | Start next release work |
| ✅ | July 7 2026 | Official Release Published |
| ✅ | Jun 1 2026 | Board Approval |
| ✅ | May and June | Board Review |
| ✅ | Apr 27 2026 | Technology Council Recommend to Board |
| ✅ | Apr 15 2026 | Technology Council Review |
| ✅ | Apr 14 2026 | WGSC Recommend to Tech Council |

### Development

| | Date | Name |
|---|---|---|
| ✅ | Mar  | Release Candidate ready |
| ✅ | Mar  | European engagement |
| ✅ | Feb 26 | Checkpoint 4 - Review - WGSC |
| ✅ | Jan/Feb 2026   | RC Finalization |
| ✅ | Sep  | Decisions and Consensus |
| ✅ | Aug 2025 | Checkpoint 3 - Consensus - WGSC |
| ✅ | Jun 2025 | Checkpoint 2 - Midway - WGSC |
| ✅ | Oct 2024 - Aug 2025  | Implementation and Coding |

### Planning

| | Date | Name |
|---|---|---|
| ✅ | Sep - Dec      | Feature Proposals |
| ✅ | 2024-09-19 | [Checkpoint 1 - Plan](https://github.com/openmobilityfoundation/governance/wiki/Release-2.1.0-Checkpoint-Plan) - WGSC |
| ✅ | Jun - Aug    | Set Goals |
| ✅ | 2024-06-06     | [Release start](https://github.com/openmobilityfoundation/mobility-data-specification/wiki/Web-conference-notes,-2024.06.06-(MDS-Working-Group)) |
| ✅ | June 2024 | Release preparation |

_Status Key:_ 

- ✅ Complete
- 🟡 In Progress
- 🟥 Not Started