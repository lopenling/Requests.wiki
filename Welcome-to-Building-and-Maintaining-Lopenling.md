## Introduction

The purpose of this document is to provide a sufficiently detailed yet concise overview of the Lopenling from the perspective of building it and maintaining it. 

## 1. Background

The background information can be learned [here](https://github.com/lopenling/Requests/wiki/Initial-Briefing).

## 2. Contributors

- [@mikkokotila](https://github.com/mikkokotila)
- [@mcsneaky](https://github.com/mcsneaky)
- [@sidrun](https://github.com/sidrun)
- [@lobsam](https://github.com/lobsam)

## 3. Resource Allocation

### 3.1. Definitions

Engineering Stages are stages that describe the phase in which a particular product specification is in. There are three stages in total:

- Request for Work (RFW)
- Request for Comments (RFC)
- Work Order (WO)   

**Request for Work** is a detailed product specification, which is submitted following a standard template. The shorthand is RFW.

**Request for Comments** is a detailed engineering specification, which the R&D Department submits following a standard template, based on the underlying RFW. The shorthand is RFC.

**Work Order** is the final stage before an engineering specification described in the underlying RFC becomes allocated in the next starting Engineering Cycle. The shorthand is WO. Work order is the matured RFC, and does not introduce any new artifacts.

**Work ID** is a single ID that is used to identify connections between various stages in the resource allocation process. The shorthand is WID.

**Engineering Cycle** is a period, usually defined in time (e.g. 3 months) during which work is conducted in preparation for a demo day that concludes each Engineering Cycle.

**Sanity** is an internal resource allocation observability dashboard.

### 3.2. Overview 

Resource allocation falls into four categories: 

- Work Orders   
- Issue Resolution
- Maintenance and Process Automation
- Experiments
 
#### 3.2.1 Work Orders

In any given time window, the great majority of available R&D resources are allocated based on product specifications making their way from an RFW to RFC and reaching the WO stage. 

100% of material changes to Lopenling solutions result from a given product specification reaching the WO stage and that WO having been fulfilled. There are no other means to cause material changes to Lopenling solutions.  

As outlined elsewhere in this document, knowing what to build depends on receiving RFWs, which are the the basis for the RFCs eventually reaching maturity as WOs. Related approaches are explained in the below sections.

Any task that is expected to take more than 4 hours to complete, which is most tasks, must be independent RFWs. Smaller tasks are bundled meaningfully into a single thematically consistent RFW. Thematic consistency here refers to how the specifications can be fulfilled by an engineer by working on one part of the system. Specifications for different parts of the system must generally be their own RFW.

There are two acceptable types of RFWs: 

- **Type-A**  which re-arranges or extends something that is already built
- **Type-B**  which creates something entirely new

Mixing the two types in a single RFW is strictly prohibited and will be automatically disqualified from progressing to the RFC stage.

In Type-B RFWs, it’s strictly prohibited to introduce something conceptually new that depends on something else conceptually new, where the concept is not the same for the two new things. Such a case will have to be handled in two separate RFWs, which will be fulfilled one after the other, and the one fulfilled prior to the second one, can’t have any dependency, functional, conceptual, or otherwise, with the second one. In such cases, all dependent RFWs must be posted simultaneously.

A very simple way to think about both types is that they have to be "self-sustained". Each RFW, before it is moved towards being expressed as an RFC, has to be able to stand on its own, without any other Request being fulfilled, except for those that are stated to be in the same group of RFWs, all linked with each other.

For example, an RFW must focus on either frontend or backend, but can’t be focused on both. In the case where major changes are required in both frontend and backend for a particular underlying product specification, it must be split to separate RFWs (minimally, one for frontend and one for backend). In such cases, the frontend-focused RFW can’t be submitted earlier than the underlying non-Frontend RFW/s.

#### 3.2.2. Issue Resolution

When issues arise, and they warrant prompt unplanned action, these will be handled accordingly. Support channels are provided for the purpose of notifying the maintainers of relevant issues. There are two kinds of issues: 

- Regular issues
- Fires

##### 3.2.2.1. Regular Issues

Regular issues are handled periodically through the standard resource allocation process described in this section. 

##### 3.2.2.2. Fires

Fires are issues that require immediate attention. There are three ratings for fires with respect to the severity of the issue: 

- The most severe, marked as: 🔥🔥🔥
- Moderate severity, marked as: 🔥🔥
- Minor severity, marked as: 🔥   

The meaning of the severity ratings can be understood as:

- In the case of 🔥, action must be taken promptly, but there is a low probability of an adverse effect on business 
- In the case of 🔥🔥, there is a medium probability of an adverse effect on business 
- In the case of 🔥🔥🔥,  there is a critical threat to the business or imminent threat to one 

Some specific examples of the way in which severity is assessed:

- Any interruption in business-critical services is 🔥🔥🔥
- Any data integrity issue results is 🔥🔥
- Any interruption in data collection results is 🔥🔥🔥
- Any interruption in data integrity monitoring results is 🔥🔥🔥
- Any data leak or other critical security issue results is 🔥🔥🔥
- Any interruption limiting login access to ACME solutions is 🔥🔥

Status updates for fires  are available for fires through [https://status.acme.com](https://status.acme.com)

#### 3.2.3. Maintenance and Process Automation

Development resources are regularly allocated to various maintenance activities, as well as process automation-related activities. Process Automation allocations mainly focus on improving system visibility and stability, reducing overall operational risk and cost, as well as removing dependency on humans. 

Maintenance and Process Automation priorities are expressed in individual production repositories and the Housekeeping repository in an issue titled “Non-Request Priorities”, each repository having its own issue with this title.

#### 3.2.4. Experiments

Development resources are occasionally allocated to experimenting with new technologies and methods, such as delivery mechanisms, datastores, and other approaches that support the scope of R&D responsibilities.

### 3.3. Engineering Cycle 

Engineering cycles are counted in half years.

### 3.4. Process Outline

#### 3.4.1. Request Process

1. RFW is submitted on Github
2. RFW is evaluated, and various communications may take place
3. RFC is created with a corresponding WID
4. RFC is evaluated, and various communications may take place
    
NOTE: Any changes that result in the evaluation process and various related communications are recorded in the request only if it changes the specification. Both RFW and RFC are for the purpose of a self-contained record of specification and its evolution, not a record of various related communications. 

#### 3.4.2. Work Order Process

5. Work becomes mutually agreed
6. There is a seven-day cooling period, during which nothing happens
7. The specification becomes WO and is sealed to prevent any alteration
8. WO becomes visible in Sanity

NOTE: Changes beyond the 5th step should be used very sparingly. For most requests, it should never happen.

### 3.5. Timing

It is very difficult to estimate how long a given WO takes to fulfill, and ample time should be reserved for all engineering work. This is particularly true for requests that have a large scope or scope where something that has not been done previously is within the scope. 

RFWs for the subsequent Engineering Cycle must be submitted at least 90 days before the start of the cycle. 

### 3.6. Quality Assessment

The efficiency of resource allocation in the R&D department can be objectively evaluated through quality assessment. This is primarily done through the evaluation of two aspects:

- Specification fulfilment Rate (%)
- Defect Rate (#)

#### 3.6.1. Specification Fulfillment Rate

This is to be understood as the overlap between the agreed-up specification, and the completed work. 

#### 3.6.2. Defect Rate

This is to be understood in two ways; the number of fulfilled WOs with defects, and the total number of defects per WO. 

## 4. Observability

The observability of R&D resource allocation can be understood through units of work, which are called Commits. Commits are the footprint of the actual work, made at least daily to origin/remote by each developer, and represent everything that has been produced. One or more 

Commits make up Pull Requests, which are material changes to the codebase and go through various quality control and other procedures.

Pull Requests make up completed Work Orders, which are the actually fulfilled specifications, received in form of RFWs. 

The Engineering Cycle is made up of Work Orders. The Engineering Cycle consists of works described in Section 3.2. above. 

### ![](https://lh6.googleusercontent.com/4TT0R8Gu1adTxmSsrnPjoOmYf-yn_Okxa7SJrrFe_c2bdIiBXcD-DaThNaiVmxi65wFDfmwvXhiFDQeuaki6UoVtqOEeLnWBNPzf1Ykk-AusnbSsVl04_kn-koZEnmkKii5-6iq1dwi8cR32L_MTjA)

### 4.1. Observation Horizons

Several observation horizons are provided for observability of resource allocation in R&D. The horizons differ mainly in terms of the time window each associate with - from yearly to daily - and in the granularity, each horizon provides - from rough grain to highly granular. The five observation horizons, from the broadest to the most specific are provided below.

- Roadmap
- Engineering Cycle
- Work Order
- Pull Request
- Commit

#### 4.1.1. Roadmap

The Roadmap Horizon provides an annual view of resource allocation. The level of granularity is rough, for example, “[solution] implementation to support [strategic objective]”.

#### 4.1.2. Engineering Cycle

The Engineering Cycle Horizon provides a half year view of resource allocation. The level of granularity is somewhat more refined than Roadmap Horizon i.e., Engineer Cycle items may be further broken down into Work Orders.

The Engineering Cycle Horizon is visible in Sanity. In addition, canonical information about the related Work Orders is available in the corresponding RFWs and RFCs.

#### 4.1.3. Work Order

The Work Order Horizon in terms of the time window it represents depends on the particular Work Order. But generally speaking, the horizon provides a month-to-month view of resource allocation. The level of granularity is somewhat more refined than Engineering Cycle Horizon i.e. Work Order items may be further broken down into Pull Requests.

The Work Order Horizon is visible in Sanity. In addition, canonical information about the related Work Orders is available in the corresponding RFWs and RFCs.

#### 4.1.4. Pull Request

The Pull Request  Horizon in terms of the time window it represents depends on the particular Pull Request. But generally speaking, the horizon provides a week-to-week view into resource allocation. The level of granularity is somewhat more refined than Work Order Horizon, i.e., Pull Request items may be further broken down into Commits.

The Pull Request Horizon is visible in Sanity. In addition, canonical information about the related Work Orders is available in the corresponding RFWs and RFCs.

#### 4.1.5. Commit

The Commit  Horizon represents a daily time horizon; developers commit code at least once per day on the Work Orders they are working on. The level of granularity is the highest attainable; Commit items may be further broken down into their actual contents, i.e., the material code contributions associated with the commit.

The Commit Horizon is visible in Sanity. In addition, canonical information about the related Work Orders is available in the corresponding RFWs and RFCs.
