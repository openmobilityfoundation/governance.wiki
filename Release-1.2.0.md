# 1.2.0 Release Plan

- [Release Notes](https://github.com/openmobilityfoundation/mobility-data-specification/releases/tag/1.2.0-rc1)
- [Release Candidate PR](https://github.com/openmobilityfoundation/mobility-data-specification/pull/702)
- 1.2.0 Milestone: [Issues and Pull Requests](https://github.com/openmobilityfoundation/mobility-data-specification/milestone/13)
- [Working Group Meetings](https://github.com/openmobilityfoundation/mobility-data-specification/wiki/1.2.0-Release-Planning-Meetings)

## Version

According to our semantic versioning, this is a [minor release](https://github.com/openmobilityfoundation/governance/blob/main/technical/ReleaseGuidelines.md#versioning) and includes items that **will not** break the previous functionality of 1.0.0 or 1.1.0, and we add functionality in a backwards compatible manner.

## Features

The 1.2.0 minor release adds digital program Requirements, new options for policies, better GPS telemetry data, and moves Provider Vehicles out of beta.

**Policy Requirements** 
- #[608](https://github.com/openmobilityfoundation/mobility-data-specification/issues/608), PR #[646](https://github.com/openmobilityfoundation/mobility-data-specification/pull/646) - New endpoint in Policy for agencies to describe program requirements digitally to allow operators and the public to see what MDS and GBFS versions, APIs, endpoints, and fields are required.
   - #[507](https://github.com/openmobilityfoundation/mobility-data-specification/issues/507) - Method to Exclude some Provider Fields from Response 
   - #[639](https://github.com/openmobilityfoundation/mobility-data-specification/issues/639) - Retrieve operational zones from operators
   - #[504](https://github.com/openmobilityfoundation/mobility-data-specification/pull/504) - Provider: make Trip 'route' field optional for privacy reasons.

**Policy** 
- PR #[658](https://github.com/openmobilityfoundation/mobility-data-specification/pull/658)
   - #[633](https://github.com/openmobilityfoundation/mobility-data-specification/issues/633) - Add rate options to other rules types
   - #[631](https://github.com/openmobilityfoundation/mobility-data-specification/issues/631) - Support parking fees by duration. 
   - #[689](https://github.com/openmobilityfoundation/mobility-data-specification/issues/689) - Min and max clarity on Rules
   - #[666](https://github.com/openmobilityfoundation/mobility-data-specification/issues/666) - Add a "rate applies when" field to Rules

**Housekeeping** 
- rich telemetry data #[589](https://github.com/openmobilityfoundation/mobility-data-specification/issues/589), #[616](https://github.com/openmobilityfoundation/mobility-data-specification/issues/616), #[73](https://github.com/openmobilityfoundation/mobility-data-specification/pull/73), #[51](https://github.com/openmobilityfoundation/mobility-data-specification/pull/51)
- #[599](https://github.com/openmobilityfoundation/mobility-data-specification/issues/599) - Clarify single object response on policy/geography
- Schema fixes #693
- New Providers: Boaz Bikes, VeoRide, Superpedestrian (URL update)
- Features moved out of beta:
  - #[637](https://github.com/openmobilityfoundation/mobility-data-specification/issues/637) - Provider Vehicles. Includes #[641](https://github.com/openmobilityfoundation/mobility-data-specification/issues/641) - Clarify use cases between MDS Vehicles and GBFS

### Next Release

Some features were considered for this release but have now been moved to [2.0.0](https://github.com/openmobilityfoundation/mobility-data-specification/milestone/12) for scope, development time, or as a breaking change.

**Modes** - to be explored in the new Member Networks
- Support for multiple modes/services in MDS #[574](https://github.com/openmobilityfoundation/mobility-data-specification/issues/574)
- Support for self driving vehicles and delivery robots #[521](https://github.com/openmobilityfoundation/mobility-data-specification/issues/521)
- Carshare Support #[640](https://github.com/openmobilityfoundation/mobility-data-specification/issues/640)
- Passenger services/taxi support #[95](https://github.com/openmobilityfoundation/mobility-data-specification/issues/95)

**Policy Improvements**
- #[621](https://github.com/openmobilityfoundation/mobility-data-specification/issues/621) - Better support for fee schedules
- #[620](https://github.com/openmobilityfoundation/mobility-data-specification/issues/620) - Support utilization policies
- #[619](https://github.com/openmobilityfoundation/mobility-data-specification/issues/619) - Clarify minimum vehicle distribution
- #[618](https://github.com/openmobilityfoundation/mobility-data-specification/issues/618) - Support vehicle distribution by percent
- #[614](https://github.com/openmobilityfoundation/mobility-data-specification/issues/614) - Multimodal support in Policy 

**Other Issues**
- Authorization documentation consistency #[584](https://github.com/openmobilityfoundation/mobility-data-specification/issues/584)
- Agency trips #[550](https://github.com/openmobilityfoundation/mobility-data-specification/issues/550)

## Meetings

List and links of [working group meetings](https://github.com/openmobilityfoundation/mobility-data-specification/wiki/1.2.0-Release-Planning-Meetings). Full details are in the [Working Group Meetings](https://github.com/openmobilityfoundation/mobility-data-specification/wiki#omf-meetings) agendas, and topics are listed in the description of each [OMF public calendar](https://github.com/openmobilityfoundation/mobility-data-specification/wiki#omf-public-calendar) event.  

See a [full list of all release meetings](https://github.com/openmobilityfoundation/mobility-data-specification/wiki/1.2.0-Release-Planning-Meetings).

## Timeline

### Approval

| | Date | Name |
|---|---|---|
| ![#red](https://placeholder.pics/svg/15x15/651010-651010/bb2222/red) | Oct   | Official Release Published |
| ![#yellow](https://placeholder.pics/svg/15x15/c5c555-c5c555/aaaa55/yellow) | Oct   | Board Review and Approval |
| ![#yellow](https://placeholder.pics/svg/15x15/c5c555-c5c555/aaaa55/yellow) | 2021-10-28   | [Start next release work](https://github.com/openmobilityfoundation/governance/wiki/Release-2.0.0) - 2.0 |
| ![#green](https://placeholder.pics/svg/15x15/159500-159500/442222/green) | Oct   | Technology Council Recommend to Board |
| ![#green](https://placeholder.pics/svg/15x15/159500-159500/442222/green) | 2021-10-01   | Technology Council Review |

### Development

| | Date | Name |
|---|---|---|
| ![#green](https://placeholder.pics/svg/15x15/159500-159500/442222/green) | 2021-09-29   | Release Candidate ready |
| ![#green](https://placeholder.pics/svg/15x15/159500-159500/442222/green) | Sep   | RC Finalization |
| ![#green](https://placeholder.pics/svg/15x15/159500-159500/442222/green) | 2021-09-10   | **[Checkpoint 4 - Review](https://github.com/openmobilityfoundation/mobility-data-specification/wiki/Web-conference-notes,-2021.09.16-(MDS-Working-Group))** - WGSC |
| ![#green](https://placeholder.pics/svg/15x15/159500-159500/442222/green) | Jul-Sep  | Decisions and Consensus |
| ![#green](https://placeholder.pics/svg/15x15/159500-159500/442222/green) | 2021-07-22   | **[Checkpoint 3 - Consensus](https://github.com/openmobilityfoundation/governance/wiki/Release-1.2.0-Checkpoint-Consensus)** - WGSC |
| ![#green](https://placeholder.pics/svg/15x15/159500-159500/442222/green) | 2021-04-15  | **[Checkpoint 2 - Midway](https://github.com/openmobilityfoundation/governance/wiki/Release-1.2.0-Checkpoint-Midway)** - WGSC |
| ![#green](https://placeholder.pics/svg/15x15/159500-159500/442222/green) | 2021-03-30 | [MDS 1.1.0 Released](https://github.com/openmobilityfoundation/governance/wiki/Release-1.1.0) |
| ![#green](https://placeholder.pics/svg/15x15/159500-159500/442222/green) | Feb - Jul  | Implementation and Coding |

### Planning

| | Date | Name |
|---|---|---|
| ![#green](https://placeholder.pics/svg/15x15/159500-159500/442222/green) | Feb      | Feature Proposals |
| ![#green](https://placeholder.pics/svg/15x15/159500-159500/442222/green) | 2021-02-09      | **[Checkpoint 1 - Plan](https://github.com/openmobilityfoundation/mobility-data-specification/wiki/Web-conference-notes,-2021.02.11-(Joint-Working-Group))** - WGSC |
| ![#green](https://placeholder.pics/svg/15x15/159500-159500/442222/green) | Jan-Feb    | Set Goals |
| ![#green](https://placeholder.pics/svg/15x15/159500-159500/442222/green) | 2021-01-07       | Release start |

_Status Key:_ 

- ![#green](https://placeholder.pics/svg/15x15/159500-159500/442222/green) Complete
- ![#yellow](https://placeholder.pics/svg/15x15/c5c555-c5c555/aaaa55/yellow) In Progress
- ![#red](https://placeholder.pics/svg/15x15/651010-651010/bb2222/red) Not Started