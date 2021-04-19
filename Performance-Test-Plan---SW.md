 

# Table of Contents
<details><summary>Table Of Contents</summary>

- [Introduction](#introduction)
  * [Purpose](#purpose)
  * [Objective](#objective)
- [Overview](#overview)
  * [Factors of Performance Success](#factors-of-performance-success)
  * [Limitations, Assumptions and Risks](#limitations-assumptions-and-risks)
- [Resources](#resources)
  * [Tools and Services for Testing](#tools-and-services-for-testing)
  * [Deliverables](#deliverables)
- [Test Cases](#test-cases)
  * [Definitions](#definitions)
  * [Runs and Results](#runs-and-results)
- [Fixes and Code Changes](#fixes-and-code-changes)

</details>

# Introduction
This is the test plan verifies the performance of the software. This plan is used to verify that new or changed components meet the pre-determine performance requirements.
## Purpose
Describe the process to be used to verify that the software behaviors meet a specified time requirement when a new or changed component is implemented. The document also lists the different resources that are needed for a successful performance testing of the software.
## Objective
The purpose of the test plan is to formalize the testing process, plans and approaches to testing, interfacing process with the development & project team(s) to achieve a high quality software product.
# Overview
* For any new test case, please provide the description in the [Definitions](#definitions) section. Then add this test case to the test table after the list of test cases and fill out the required fields. 
* If you would like to perform multiple tests (i.e. more than 1), please create a customized table for this test case under [Runs and Results](#runs-and-results) where each new test has it's own row. Otherwise, under [Runs and Results](#runs-and-results), please provide the time to run this test case, the expected/desired time limit and any notes you may have similar to following format:
  * _Testing only 1 behavior:_
    - _**Test Case #x**_
      - _**Total Time:** Time to perform X behavior._
      - _**Notes:**_
  * _Testing 2 or more behaviors:_
    - _**Test Case #x**_
      - _**X Time:** Time to perform X behavior in the test case._
      - _**Y Time:** Time to perform Y behavior in the test case._
      - _**Total Time:** Total Time to perform all behaviors (X + Y)._
      - _**Desired/Expected Time:** Expected or Desired time to perform all behaviors (X + Y)._
      - _**Notes:**_
## Factors of Testing Success
* The software should not include known defects in the critical or high priority categories at the time of the release.
* The software handles the required amount of load and performs the defined behaviors in this document without errors.
* All test cases (behaviors) are completed within the performance times defined in this document.
## Limitations, Assumptions and Risks
* Changes in the requirements for performance testing during the testing process.
* Ambiguous requirements can increase the risk of insufficient performance testing or risks when input test data or test scenario does not reflect actual software requirements or usage.
* A narrow time frame could increase the risk of bugs appearance during performance script development and testing. 
* Lack of communication or expectations between the developers may lead to incorrect performance testing results.
# Resources
## Tools and Services For Testing
| Tool                    | Additional Notes                                                  |
|-------------------------|-------------------------------------------------------------------|
| ldms-test/tada          | Test infrastructure to perform the tests                          |
| Docker                  | Container tool to execute the performance tests                   |
| Github                  | To report and record testing results and modify test scripts      |
| Jenkins                 | Testing tool for executing performance scripts and review results |
| Performance Scripts     | Write performance tests                                           |

## Deliverables
| Title                          | Party    | Frequency                              | Delivery method |
|--------------------------------|----------|----------------------------------------|-----------------|
| Test Plan                      | LDMS     | Once before testing                    | github          |
| Scenario Performance Testing    | LDMS/OGC | When notified of new version release   | github          |
| Bug Reports                    |          | After bug detection/functional testing | github/email    |
| Reports on testing results     |          | After every test                       | github/email    |
| Assertion Results              |          | After all tests                        | github          |
| Source code of testing scripts |          | After all tests                        | github/email    |

# Test Cases
This section contains information about all test cases and behavior runs such as the description, setup, results, purpose and any additional notes.
## Definitions
[1.](#test-case-1) Time to completely locally start a sampler daemon with a large list of samplers.

[2.](#test-case-2) Min/Max/Avg/Stddev time to execute a sample operation (over a large number of nodes) for each given sampler.

[3.](#test-case-3) Total time from start to finish for an entire set of samplers on a given wakeup cycle; min/max/avg/stddev across a number of nodes and multiple cycles.

[4.](#test-case-4) Time to start and completely connect and then collect meminfo from L1 + N=100 L0 daemons; same for N=1000.

[5.](#test-case-5) Unit test time for large JSON string parsing.

[6.](#test-case-6) Time to store 10000 set instances to CSV, or any other storage plugin.

[7.](#test-case-7) Time to stop (without kill -9) L1 + 100 L0 configurations.

[8.](#test-case-8) Time for ldms_ls in assorted modes (wide variety of queries to an L1, to an L0) with a given sampler node configurations.

9. And more....

| Test # | Name | Part of System | Plugins Used | Config. | Transport Plugins | Purpose |
|--------|------|----------------|--------------|---------|-------------------|---------|
| 1      |      |                |              |         |                   |         |
| 2      |      |                |              |         |                   |         |
| 3      |      |                |              |         |                   |         |
| 4      |      |                |              |         |                   |         |
| 5      |      |                |              |         |                   |         |
| 6      |      |                |              |         |                   |         |
| 7      |      |                |              |         |                   |         |
| 8      |      |                |              |         |                   |         |
| 9      |      |                |              |         |                   |         |
| 10     |      |                |              |         |                   |         |

_**Table abbreviations:**_ 
  - _**Number of Runs**: Total number of repeats for a single test run (i.e. same setup)._
  - _**Name**: Name of the performance script or application used._
  - _**Sampler List**: From the description of test case #1, this will contain the list of samplers used in the sampler operation._
  - _**Plugins Used**: The type of plugin used/required to perform this test case._
  - _**Config.**: Plugin configurations used/required to perform this test case._
  - _**Transport Plugins**: What (if any) transport plugins were used._

## Runs and Results
### TEST CASE #1
| Test # | Number of Runs | sampler list | Interval | Tested By | Expected Time | Total Time | Notes |
|--------|----------------|--------------|----------|-----------|---------------|-------------|-------|
| 1      |                |              |          |           |               |             |       |
| 2      |                |              |          |           |               |             |       |
| 3      |                |              |          |           |               |             |       |

_**Table abbreviations:**_ 
  - _**Number of Runs**: Total number of repeats for a single test run (i.e. same setup)._
  - _**Name**: Name of the performance script or application used._
  - _**Sampler List**: From the description of test case #1, this will contain the list of samplers used in the sampler operation._
  - _**Interval**: The interval of the sampler and/or aggregator used (samp:agg --> 100000:150000)._
  - _**Tested By**: The testing environment this was performed in (i.e. MC- make check/make installcheck; LT- ldms-test; J - Jenkins; etc.)_

### TEST CASE #2

| sampler             | Test # | Total Runs | Nodes Used | Interval | Max | Min | Std. Dev |
|---------------------|--------|------------|------------|----------|-----|-----|----------|
| app_info            | 1      |            |            |          |     |     |          |
|                     | 2      |            |            |          |     |     |          |
|                     | 3      |            |            |          |     |     |          |
|                     | 4      |            |            |          |     |     |          |
| aries_mmr           | 1      |            |            |          |     |     |          |
|                     | 2      |            |            |          |     |     |          |
|                     | 3      |            |            |          |     |     |          |
|                     | 4      |            |            |          |     |     |          |
| array_example       | 1      |            |            |          |     |     |          |
|                     | 2      |            |            |          |     |     |          |
|                     | ...    |            |            |          |     |     |          |
| clock               |        |            |            |          |     |     |          |
| cray_power_sampler  |        |            |            |          |     |     |          |
| cray_system_sampler |        |            |            |          |     |     |          |
| dstat               |        |            |            |          |     |     |          |
| filesingle          |        |            |            |          |     |     |          |
| generic_sampler     |        |            |            |          |     |     |          |
| grp_test            |        |            |            |          |     |     |          |
| hello_sampler       |        |            |            |          |     |     |          |
| ibm_occ             |        |            |            |          |     |     |          |
| ibnet               |        |            |            |          |     |     |          |
| job_info            |        |            |            |          |     |     |          |
| kgnilnd             |        |            |            |          |     |     |          |
| jobid               |        |            |            |          |     |     |          |
| edac                |        |            |            |          |     |     |          |
| lnet_stats          |        |            |            |          |     |     |          |
| loadavg             |        |            |            |          |     |     |          |
| lustre2_client      |        |            |            |          |     |     |          |
| llnl-lustre-*       |        |            |            |          |     |     |          |
| meminfo             |        |            |            |          |     |     |          |
| msr_interlagos      |        |            |            |          |     |     |          |
| opa2                |        |            |            |          |     |     |          |
| papi_sampler        |        |            |            |          |     |     |          |
| perfevent           |        |            |            |          |     |     |          |
| procdiskstats       |        |            |            |          |     |     |          |
| procinterrupts      |        |            |            |          |     |     |          |
| procnetdev          |        |            |            |          |     |     |          |
| procnfs             |        |            |            |          |     |     |          |
| procstat            |        |            |            |          |     |     |          |
| sampler_atasmart    |        |            |            |          |     |     |          |
| shm                 |        |            |            |          |     |     |          |
| slurm_sampler       |        |            |            |          |     |     |          |
| switchx             |        |            |            |          |     |     |          |
| switchx_eth         |        |            |            |          |     |     |          |
| synthetic           |        |            |            |          |     |     |          |
| sysclassib          |        |            |            |          |     |     |          |
| syspapi             |        |            |            |          |     |     |          |
| test_sampler        |        |            |            |          |     |     |          |
| tx2mon              |        |            |            |          |     |     |          |
| variable            |        |            |            |          |     |     |          |
| vmstat              |        |            |            |          |     |     |          |

__**Table abbreviations:**_
- _**Test #**: Number of tests (1, 2, 3...)_
- _**Total Runs**: Number of runs per test._
- _**Nodes Used**: Number of nodes used for the sample operation (test)._
- _**Interval**: Sample interval used/set for the sample operation (test)._
- _**Max**: Maximum Time to run the sampler across all runs._
- _**Min**: Minimum time to run the sampler across all runs._
- _**Std. Dev** : Standard Deviation of sample operation (test)._

# Fixes and Code Changes
Please provide any changes or fixes that need to be made for each test case that did not meet the performance requirements.
## Test Cases
### Code Changes
1.  
2.
3.
4.
5.
### Setup Changes
1.
2.
3. 
### Configuration Changes
1.
2.
3.
 

