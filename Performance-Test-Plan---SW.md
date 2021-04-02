This is the test plan verifies the performance of the software. This plan is used to verify that new or changed components meet the pre-determine performance requirements. 

# Table of Contents
<details><summary>Table Of Contents</summary>

- [Introduction](#introduction)
  * [Purpose](#purpose)
  * [Objective](#objective)
- [Project Scope](#project-scope)
  * [Factors of Project Success](#factors-of-project-success)
  * [Limitations, Assumptions and Risks](#limitations-assumptions-and-risks)
- [Resources](#resources)
 * [Tools and Services for Testing](#tools-and-services-for-testing)
 * [Deliverables](#deliverables)
- [Test Definitions](#test-definitions)
  * [Sampler Configurations](#sampler-configurations)
- [Test Cases](#test-cases)
  * [Operation Description](#operation-description)
  * [Action Items](#action-items)
- [Fixes and Code Changes](#fixes-and-code-changes)

</details>

# Introduction
## Purpose
Describe the process to be used to verify that the software behaviors meet a specified time requirement when a new or changed component is implemented. The document also lists the different resources that are needed for a successful performance testing of the software.
## Objective
The purpose of the test plan is to formalize the testing process, plans and approaches to testing, interfacing process with the development team and the project team to achieve a high quality software product.
# Project Scope
## Factors of Project Success
* The software should not include known defects in the critical or high priority categories at the time of the release.
* The software handles the required amount of load and performs the defined behaviors in this document whiteout any errors or performance issues.
## Limitations, Assumptions and Risks
* The late submission of information or delays in document approval by the Customer.
* Changes in the requirements for performance testing during the testing process.
* Ambiguous requirements can increase the risk of insufficient coverage of functionality by performance testing or risks when input test data or test scenario does not reflect actual product requirements or usage.
* A narrow time frame could increase the risk of bugs appearance during performance script development and testing. 
* Lack of communication or expectations between the developers and Customer's may lead to incorrect performance testing results.
# Resources
## Tools and Services For Testing
| Tool                    | Additional Notes                                                  |
|-------------------------|-------------------------------------------------------------------|
| SNL & OHPC Clusters     | Clusters in which certain performance tests will take place       |
| SNL internet connection | To perform the tests on the required platforms and clusters       |
| Jenkins                 | Testing tool for executing performance scripts and review results |
| Performance Scripts     | To execute performance tests                                      |
## Deliverables
| Title                          | Responsible Party | Frequency                              | Delivery method |
|--------------------------------|-------------------|----------------------------------------|-----------------|
| Test Plan                      | LDMS              | Once before testing                    | github          |
| Scenario Performance testing   | LDMS/OGC          | When notified of new version release   | github          |
| Bug Reports                    |                   | After bug detection/functional testing | github/email    |
| Reports on testing results     |                   | After every test                       | github/email    |
| Source code of testing scripts |                   | After all tests                        | github/email    |
# Test Cases
## Definitions
1. Time to completely locally start a sampler daemon with a large list of samplers.
2. Min/Max/Avg/Stddev time to execute a sample operation (over a large number of nodes) for each given sampler.
3. Total time from start to finish for an entire set of samplers on a given wakeup cycle; min/max/avg/stddev across a number of nodes and multiple cycles.
4. Time to start and completely connect and then collect meminfo from L1 + N=100 L0 daemons; same for N=1000.
5. Unit test time for large JSON string parsing.
6. Time to store 10000 set instances to CSV, or any other storage plugin.
7. Time to stop (without kill -9) L1 + 100 L0 configurations.
8. Time for ldms_ls in assorted modes (wide variety of queries to an L1, to an L0) with a given sampler node configuration.

| Test # | Test Case Name                    | Part of System | Plugins Used | Config. Requirements | Transport Plugins | Purpose |
|--------|-----------------------------------|----------------|--------------|----------------------|-------------------|---------|
| 1      | (example) start_multiple_samplers |                |              |                      |                   |         |
| 2      |                                   |                |              |                      |                   |         |
| 3      |                                   |                |              |                      |                   |         |
| 4      |                                   |                |              |                      |                   |         |
| 5      |                                   |                |              |                      |                   |         |
| 6      |                                   |                |              |                      |                   |         |

## Runs and Results
**TEST CASE #1**

| Runs | Test Case Name                    | sampler list | sample:agg Interval | Tested By | Expected Time | Actual Time | Notes |
|------|-----------------------------------|--------------|---------------------|-----------|---------------|-------------|-------|
| 1    | (example) start_multiple_samplers |              |                     |           |               |             |       |
| 2    |                                   |              |                     |           |               |             |       |
| 3    |                                   |              |                     |           |               |             |       |

## Sampler Configurations
# Test Cases
## Operation Description
## Action Items
# Fixes and Code Changes
