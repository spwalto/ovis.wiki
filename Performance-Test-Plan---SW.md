 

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
The purpose of the test plan is to formalize the testing process, plans and approaches to testing, interfacing process with the development team and the project team to achieve a high quality software product.
# Project Scope
* For any new test case, please provide the description in the [[Definitions]] section. Then add this test case to the test table after the list of test cases and fill out the required fields. 
* If you would like to test multiple runs, please create a customized table for this test case under [[Runs and Results]].
 
## Factors of Project Success
* The software should not include known defects in the critical or high priority categories at the time of the release.
* The software handles the required amount of load and performs the defined behaviors in this document whiteout any errors or performance issues.
## Limitations, Assumptions and Risks
* Changes in the requirements for performance testing during the testing process.
* Ambiguous requirements can increase the risk of insufficient coverage of functionality by performance testing or risks when input test data or test scenario does not reflect actual product requirements or usage.
* A narrow time frame could increase the risk of bugs appearance during performance script development and testing. 
* Lack of communication or expectations between the developers may lead to incorrect performance testing results.
# Resources
## Tools and Services For Testing
| Tool                    | Additional Notes                                                  |
|-------------------------|-------------------------------------------------------------------|
| SNL & OHPC Clusters     | Clusters in which certain performance tests will take place       |
| SNL internet connection | To perform the tests on the required platforms and clusters       |
| Jenkins                 | Testing tool for executing performance scripts and review results |
| Performance Scripts     | To execute performance tests                                      |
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
## Definitions
1. Time to completely locally start a sampler daemon with a large list of samplers.
2. Min/Max/Avg/Stddev time to execute a sample operation (over a large number of nodes) for each given sampler.
3. Total time from start to finish for an entire set of samplers on a given wakeup cycle; min/max/avg/stddev across a number of nodes and multiple cycles.
4. Time to start and completely connect and then collect meminfo from L1 + N=100 L0 daemons; same for N=1000.
5. Unit test time for large JSON string parsing.
6. Time to store 10000 set instances to CSV, or any other storage plugin.
7. Time to stop (without kill -9) L1 + 100 L0 configurations.
8. Time for ldms_ls in assorted modes (wide variety of queries to an L1, to an L0) with a given sampler node configuration.s
9. And more....

| Test # | Test Case Name                    | Part of System | Plugins Used | Config. Requirements | Transport Plugins | Purpose |
|--------|-----------------------------------|----------------|--------------|----------------------|-------------------|---------|
| 1      | (example) start_multiple_samplers |                |              |                      |                   |         |
| 2      |                                   |                |              |                      |                   |         |
| 3      |                                   |                |              |                      |                   |         |
| 4      |                                   |                |              |                      |                   |         |
| 5      |                                   |                |              |                      |                   |         |
| 6      |                                   |                |              |                      |                   |         |
| 7      |                                   |                |              |                      |                   |         |
| 8      |                                   |                |              |                      |                   |         |
| 9      |                                   |                |              |                      |                   |         |
| 10     |                                   |                |              |                      |                   |         |


## Runs and Results
**TEST CASE #1**
| Runs | Name                              | sampler list | sample:agg Interval | Tested By | Expected Time | Actual Time | Notes |
|------|-----------------------------------|--------------|---------------------|-----------|---------------|-------------|-------|
| 1    | (example) start_multiple_samplers |              |                     |           |               |             |       |
| 2    |                                   |              |                     |           |               |             |       |
| 3    |                                   |              |                     |           |               |             |       |

**TEST CASE #2**

| sampler                                                             | Test Case/Tested By | Platform | Configuration | Part of System | Test Matrix  |
|---------------------------------------------------------------------|---------------------|----------|---------------|----------------|--------------|
| Ideal Case                                                          |                     |          |               |                |              |
| [[app_info\| Performance Runs#app_info]]                            |                     |          |               |                |              |
| [[aries_mmr\| Configuration Options#aries_mmr]]                     |                     |          |               |                |              |
| [[array_example\| Configuration Options#array_example]]             |                     |          |               |                |              |
| [[clock \| Configuration Options#clock ]]                           |                     |          |               |                |              |
| [[cray_power_sampler\| Configuration Options#cray_power_sampler]]   |                     |          |               |                |              |
| [[cray_system_sampler\| Configuration Options#cray_system_sampler]] |                     |          |               |                |              |
| [[dstat\| Configuration Options#dstat]]                             |                     |          |               |                |              |
| [[filesingle \| Configuration Options#filesingle ]]                 |                     |          |               |                |              |
| [[generic_sampler\| Configuration Options#generic_sampler]]         |                     |          |               |                |              |
| [[grp_test\| Configuration Options#grp_test]]                       |                     |          |               |                |              |
| [[hello_sampler\| Configuration Options#hello_sampler]]             |                     |          |               |                |              |
| [[ibm_occ\| Configuration Options#ibm_occ]]                         |                     |          |               |                |              |
| [[ibnet\| Configuration Options#ibnet]]                             |                     |          |               |                |              |
| _sampler_                                                           |                     |          |               |                |              |
| [[job_info\| Configuration Options#job_info]]                       |                     |          |               |                |              |
| [[kgnilnd\| Configuration Options#kgnilnd]]                         |                     |          |               |                |              |
| [[jobid\| Configuration Options#jobid]]                             |                     |          |               |                |              |
| [[edac\| Configuration Options#edac]]                               |                     |          |               |                |              |
| [[lnet_stats\| Configuration Options#lnet_stats]]                   |                     |          |               |                |              |
| [[loadavg\| Configuration Options#loadavg]]                         |                     |          |               |                |              |
| [[lustre2_client\| Configuration Options#lustre2_client]]           |                     |          |               |                |              |
| [[llnl-lustre-* \| Configuration Options#llnl-lustre-*]]            |                     |          |               |                |              |
| [[meminfo\| Configuration Options#meminfo]]                         |                     |          |               |                |              |
| [[msr_interlagos\| Configuration Options#msr_interlagos]]           |                     |          |               |                |              |
| [[opa2\| Configuration Options#opa2]]                               |                     |          |               |                |              |
| [[papi_sampler\| Configuration Options#papi_sampler]]               |                     |          |               |                |              |
| [[perfevent\| Configuration Options#perfevent]]                     |                     |          |               |                |              |
| [[procdiskstats\| Configuration Options#procdiskstats]]             |                     |          |               |                |              |
| _sampler_                                                           |                     |          |               |                |              |
| [[procinterrupts\| Configuration Options#procinterrupts]]           |                     |          |               |                |              |
| [[procnetdev\| Configuration Options#procnetdev]]                   |                     |          |               |                |              |
| [[procnfs\| Configuration Options#procnfs]]                         |                     |          |               |                |              |
| [[procstat\| Configuration Options#procstat]]                       |                     |          |               |                |              |
| [[sampler_atasmart\| Configuration Options#sampler_atasmart]]       |                     |          |               |                |              |
| [[shm\| Configuration Options#shm]]                                 |                     |          |               |                |              |
| [[slurm_sampler\| Configuration Options#slurm_sampler]]             |                     |          |               |                |              |
| [[switchx\| Configuration Options#switchx]]                         |                     |          |               |                |              |
| [[switchx_eth\| Configuration Options#switchx_eth]]                 |                     |          |               |                |              |
| [[synthetic\| Configuration Options#synthetic]]                     |                     |          |               |                |              |
| [[sysclassib\| Configuration Options#sysclassib]]                   |                     |          |               |                |              |
| [[syspapi\| Configuration Options#syspapi]]                         |                     |          |               |                |              |
| [[test_sampler\| Configuration Options#test_sampler]]               |                     |          |               |                |              |
| [[tx2mon\| Configuration Options#tx2mon]]                           |                     |          |               |                |              |
| [[variable\| Configuration Options#variable]]                       |                     |          |               |                |              |
| [[vmstat\| Configuration Options#vmstat]]                           |                     |          |               |                |              |
|                                                                     |                     |          |               |                |              |

| sampler             | Run # | Node # | Interval | Max  | Min  | Std. Dev |
|---------------------|-------|--------|----------|------|------|----------|
| app_info            |       |        |          |      |      |          |
| aries_mmr           |       |        |          |      |      |          |
| array_example       |       |        |          |      |      |          |
| clock               |       |        |          |      |      |          |
| cray_power_sampler  |       |        |          |      |      |          |
| cray_system_sampler |       |        |          |      |      |          |
| dstat               |       |        |          |      |      |          |
| filesingle          |       |        |          |      |      |          |
| generic_sampler     |       |        |          |      |      |          |
| grp_test            |       |        |          |      |      |          |
| hello_sampler       |       |        |          |      |      |          |
| ibm_occ             |       |        |          |      |      |          |
| ibnet               |       |        |          |      |      |          |
| job_info            |       |        |          |      |      |          |
| kgnilnd             |       |        |          |      |      |          |
| jobid               |       |        |          |      |      |          |
| edac                |       |        |          |      |      |          |
| [[lnet_stats        |       |        |          |      |      |          |
| loadavg             |       |        |          |      |      |          |
| lustre2_client      |       |        |          |      |      |          |
| llnl-lustre-*       |       |        |          |      |      |          |
| meminfo             |       |        |          |      |      |          |
| msr_interlagos      |       |        |          |      |      |          |
| opa2                |       |        |          |      |      |          |
| papi_sampler        |       |        |          |      |      |          |
| perfevent           |       |        |          |      |      |          |
| procdiskstats       |       |        |          |      |      |          |
| procinterrupts      |       |        |          |      |      |          |
| procnetdev          |       |        |          |      |      |          |
| procnfs             |       |        |          |      |      |          |
| procstat            |       |        |          |      |      |          |
| sampler_atasmart    |       |        |          |      |      |          |
| shm                 |       |        |          |      |      |          |
| slurm_sampler       |       |        |          |      |      |          |
| switchx             |       |        |          |      |      |          |
| switchx_eth         |       |        |          |      |      |          |
| synthetic           |       |        |          |      |      |          |
| sysclassib          |       |        |          |      |      |          |
| syspapi             |       |        |          |      |      |          |
| test_sampler        |       |        |          |      |      |          |
| tx2mon              |       |        |          |      |      |          |
| variable            |       |        |          |      |      |          |
| vmstat              |       |        |          |      |      |          |

**Table abbreviations:** 
- __Run #__: Number of runs (1, 2, 3...)
- __Node #__: Number of nodes used for the sample operation (run).
- __Interval__: Sample interval used/set for the sample operation (run).
- __Max__: Maximum Time to run the sampler.
- __Min__: Minimum time to run the sampler.
- __Std. Dev__ : Standard Deviation of sample operation.


##TODO create a separate page called performance runs and use the following table format:
Sampler	Number of Nodes	sample:agg Interval	Min Time	Max Time	Standard Deviation	Notes


## Sampler Configurations
# Test Cases
## Operation Description
## Action Items
# Fixes and Code Changes
