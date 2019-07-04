## Step 1: check if the testrun was succesfull
Evaluate the lateste loadtest result called "productie"

| ![Was testrun successful](https://github.com/ICTU/performancetest-runner/blob/master/01_Teststraat/documents/images/eval_wasrunsuccessful.png)|
|---|

* Fault percentage (Transactions failed) should be <10%
* Duration of the test (Duration) is as expected for this type of test
* The progress of the test (graph) should show that average response times (blue) are stable, errors (red) should be minimal and throughput (black) should be stable during whole test

## Step 2: does the application meet the requirements?
Evaluate the lateste loadtest result called "productie"

| ![Does appliation meet requirements summary](https://github.com/ICTU/performancetest-runner/blob/master/01_Teststraat/documents/images/eval_violations_summary.png) | ![Does appliation meet requirements transactions](https://github.com/ICTU/performancetest-runner/blob/master/01_Teststraat/documents/images/eval_violations_transactions.png) |
| --- | --- |

* Number of threshold violations (Threshold violations) should be 0. This number reflects the number of transactions that are marked _red_ in column 'evaluated'. This means that these transactions exceed the maximum value of response time for that transaction. All _yellow_ marked transactions are just a warning for the developer, they are not considered as violations. Report the individual transactions that violated their requirement in a ticket for development.

## Step 3: did the application speed improve or degrade?
Evaluate the lateste loadtest result called "productie"

| ![Does application improve summary](https://github.com/ICTU/performancetest-runner/blob/master/01_Teststraat/documents/images/eval_degrade_summary.png) | ![Does application improve transactions](https://github.com/ICTU/performancetest-runner/blob/master/01_Teststraat/documents/images/eval_degrade_transactions.png) |
| --- | --- |

* Check if metric **Baseline warnings** is 0. This number reflects the number of transactions that have degraded compared to previous release (baseline) is 0. This is the sum of _red_ flags in column 'Delta', reflecting response times that are yellow or red and have degraded more than 15% compared to baseline. Green is safe, no delta-evaluation is done on that transactions.

| ![Does application improve trend](https://github.com/ICTU/performancetest-runner/blob/master/01_Teststraat/documents/images/eval_degrade_trend.png) |
| --- |

* If some transactions violate the thresholds, check when it started! In the transaction response time history, check at which point in history the violation started and thus which changes are checked in. If tests run on a daily basis, you can easily get to know the pack of changes that are checked in right before that. Check what was changed in that particular testrun, the scope of code changes between tests is limited, this will reduce the time to investigated.

Step 4: will the application keep being stable in the long run (endurance)?
Evaluate the latest endurance testresult called "duurtest"

| ![Does application improve trend](https://github.com/ICTU/performancetest-runner/blob/master/01_Teststraat/documents/images/eval_duration_stability_norm.png) |
| --- |

* Check if metric **Trendbreak stability** is 100% (breaks at 100% progress = does not break)
* Visually check if response times and throughput were stable during the full duration of the testrun.

Step 5: to what extend can the application be overloaded (stress)?
Evaluate the latest stresstest result called "stresstest"

**Important**: this test is meant to break the application. Many transactions will be colored red, do not care about requirement violations for this type of test!

TODO