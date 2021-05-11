# U.S. General Services Administration
Technology Transformation Services
TTS AI Site


Business Impact Analysis
November 24, 2020

Document Prepared by

| Organization Name | GSA/TTS              |
|-------------------|----------------------|
| Address Line 1    | 1800 F St            |
| Address Line 2    | Suite 4100           |
| City, State Zip   | Washington, DC 20405 |

# Document Revision History

| Version Number | Date       | Description       | Authors                     |
|----------------|------------|-------------------|-----------------------------|
| 1.0            | 2020-11-24 | Initial Version   | Taylor Zajicek              |
|----------------|------------|-------------------|-----------------------------|
| 1.1            | 2021-05-11 | Rename AIP to AIS | Taylor Zajicek              |


---

## Table of Contents

<br>
1. Overview
<br>
1.1 Purpose
<br>
2. System Description
<br>
2.1 AIS System Architecture Diagram
<br>
3. BIA Data Collection
<br>
3.1 Determine Process and System Criticality
<br>
3.1.1 Table - Mission/Business Process Description
<br>
3.2 Identify Outage Impacts and Estimated Downtime
<br>
3.2.1 Table - Outage Impacts
<br>
3.2.2 Table - Mission/Business Impact Category
<br>
3.3 Estimated Downtime
<br>
3.3.1 Table - Estimated Downtime
<br>
3.4 Identify Resource Requirements
<br>
3.4.1 Table - System Resource Requirements
<br>
3.5 Identify Recovery Priorities for System Resources
<br>
3.5.1 Table - RTO Priority Table


---

# 1. Overview

This BIA (Business Impact Analysis) is developed as part of the contingency planning process for AIS.  

## 1.1 Purpose

The purpose of the BIA is to identify and prioritize system components
by correlating them to the mission/business process(es) the system supports,
and using this information to characterize the impact on the process(es) if the system were unavailable.

The BIA is composed of the following three steps:

1. **Determine mission/business processes and recovery criticality.** Mission/business processes supported by the system are identified and the impact of a system disruption to those processes is determined along with outage impacts and estimated downtime. The downtime should reflect the maximum that an organization can tolerate while still maintaining the mission.
1. **Identify resource requirements.** Realistic recovery efforts require a thorough evaluation of the resources required to resume mission/business processes and related interdependencies as quickly as possible. Examples of resources that should be identified include facilities, personnel, equipment, software, data files, system components, and vital records.
1. **Identify recovery priorities for system resources.** Based upon the results from the previous activities, system resources can more clearly be linked to critical mission/business processes. Priority levels can be established for sequencing recovery activities and resources.

This document is used to build the AIS [Information Security Contingency Plan (ISCP)](https://docs.google.com/document/d/11A2qgMz6qn11dd_NIR0tPoDkF0AYSJDD/edit#) 🔒  and is included as a key component of the ISCP.
It also may be used to support the development of other contingency plans associated with the system, including, but not limited to, a Disaster Recovery Plan or Incident Response Plan.

# 2. System Description

AIS is a content management system designed and created to support TTS AI CoP members.
AIS is managed and operated by the AI CoE.
The current version of the AIS application is live at https://strapi-api-host-prod.app.cloud.gov/.

AIS’s architecture is represented as follows:

## 2.1 AIS System Architecture Diagram

![AIS System Architecture Diagram](./assets/2020-11-24_1448.png)

# 3. BIA Data Collection

The AIS application team collected the information in this BIA.  
No client communication was needed; all pertinent information was gathered internally.

## 3.1 Determine Process and System Criticality

**Step one of the BIA process** - Working with input from users, managers, mission/business process owners, and other internal or external points of contact (POC), identify the specific mission/business processes that depend on or support the information system.

Table 3.1.1 lists the mission/business processes dependent upon AIS for support.



###### Table 3.1.1 Mission/Business Process Description




| Mission/Business Process                       | Description                                                                 |
|------------------------------------------------|-----------------------------------------------------------------------------|
| Public users can view the AI Body of Knowledge | Public users can view the AI Body of Knowledge                              |
| Authenticated users can view AI Use Cases      | **Primary use of AIS.** Authenticated users can view AI Use Cases and media |
| Content Authors can edit their own content     | Content Authors can edit their own content                                  |
| Content Editors can edit all content           | Content Editors can edit all content                                        |


## 3.2 Identify Outage Impacts and Estimated Downtime

This section identifies and characterizes the types of impact categories that a system disruption is likely to create in addition to those identified by the FIPS 199 impact level, as well as the estimated downtime that the organization can tolerate for a given process. 
Impact categories should be created and values assigned to these categories in order to measure the level or type of impact a disruption may cause.

##### Table 3.2.1 Outage Impacts

The following impact categories represent important areas for consideration in the event of a disruption or impact.


| Impact Category                                | Severe | Moderate | Minimal |
|------------------------------------------------|--------|----------|---------|
| Public users can view the AI Body of Knowledge |        |          | x       |
| Authenticated users can view AI Use Cases      |        | x        |         |
| Content Authors can edit their own content     |        | x        |         |
| Content Editors can edit all content           |        | x        |         |


The table below summarizes the impact on each mission/business process if AIS were unavailable, based on the following criteria:

##### Table 3.2.2 Mission/Business Impact Category

| Mission/Business Process                       | User Satisfaction | Policy Compliance | Reputational Impact | Impact   |
|------------------------------------------------|-------------------|-------------------|---------------------|----------|
| Public users can view the AI Body of Knowledge | Minimal           | Minimal (TODO)    | Moderate            | Moderate |
| Authenticated users can view AI Use Cases      | Minimal           | Minimal (TODO)    | Moderate            | Moderate |
| Content Authors can edit their own content     | Minimal           | Minimal (TODO)    | Moderate            | Moderate |
| Content Editors can edit all content           | Minimal           | Minimal (TODO)    | Moderate            | Moderate |

### 3.3 Estimated Downtime 

Working directly with mission/business process owners, departmental staff, managers, and other stakeholders, estimate the downtime factors for consideration as a result of a disruptive event.

* **Maximum Tolerable Downtime (MTD).** The MTD represents the total amount of time leaders/managers are willing to accept for a mission/business process outage or disruption and includes all impact considerations. Determining MTD is important because it could leave continuity planners with imprecise direction on (1) selection of an appropriate recovery method, and (2) the depth of detail which will be required when developing recovery procedures, including their scope and content.
* **Recovery Time Objective (RTO).** RTO defines the maximum amount of time that a system resource can remain unavailable before there is an unacceptable impact on other system resources, supported mission/business processes, and the MTD. Determining the information system resource RTO is important for selecting appropriate technologies that are best suited for meeting the MTD.
* **Recovery Point Objective (RPO).** The RPO represents the point in time, prior to a disruption or system outage, to which mission/business process data must be recovered (given the most recent backup copy of the data) after an outage.

The table below identifies the MTD, RTO, and RPO (as applicable) for the organizational mission/business processes that rely on AIS. Values for MTDs and RPOs are expected to be specific time frames, identified in hourly increments (i.e., 8 hours, 36 hours, 97 hours, etc.).

##### 3.3.1 Table - Estimated Downtime

| Mission/Business Process                       | MTD      | RTO      | RPO      |
|------------------------------------------------|----------|----------|----------|
| Public users can view the AI Body of Knowledge | 48 hours | 24 hours | 24 hours |
| Authenticated users can view AI Use Cases      | 48 hours | 24 hours | 24 hours |
| Content Authors can edit their own content     | 48 hours | 24 hours | 24 hours |
| Content Editors can edit all content           | 48 hours | 24 hours | 24 hours |

The estimated downtime objectives mentioned above are performance metrics and may relate to Service Level Agreements specified in Terms of Service agreements.

## 3.4 Identify Resource Requirements

The following table identifies the resources that compose AIS including hardware, software, and other resources such as data files.

###### 3.4.1 Table - System Resource Requirements

Reference the [Table 10-2 Software Assets](https://docs.google.com/document/d/11A2qgMz6qn11dd_NIR0tPoDkF0AYSJDD/edit#) 🔒  in the AIS LATO SSP.

A complete list of plugins, extensions, and third party libraries 
can be reviewed under the AIS repository on Github: https://github.com/gsa/ai-experience-sharing-platform   
AIS uses a 3rd party dependency scanning service called CodeQJ to identify CVEs, Versions, and for 3rd party packages and libraries. 
Access to which can be granted on a need to know basis.

It is assumed that all identified resources support the mission/business processes 
identified in Section 3.1 unless otherwise stated.

## 3.5 Identify Recovery Priorities for System Resources

The table below lists the order of recovery for AIS resources. 
The table also identifies the expected time for recovering the resource following a "worst case" (complete rebuild/repair or replacement) disruption.

##### 3.5.1 Table - RTO Priority

| Priority | System Resource/Component | Recovery Time Objective |
|----------|---------------------------|-------------------------|
| 1        | Cloud.gov                 | 24 hours                |
| 2        | Login.gov                 | 24 hours                |
| 3        | Database                  | 12 hours                |
| 4        | Amazon S3                 | 12 hours                |
| 5        | Web app 1-2               | 4 hours                 |

