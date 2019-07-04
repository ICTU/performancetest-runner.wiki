## Step 1: check if the testrun was succesfull
Evaluate the lateste loadtest result called "productie"

| ![Was testrun successful](https://github.com/ICTU/performancetest-runner/blob/master/01_Teststraat/documents/images/eval_wasrunsuccessful.png)|
|---|

* Check if metric **Transactions failed** is <10%, which is the number of transactions that returned an HTTP error or the content check did not meet the expectations
* Check if metric **Duration** of the testrun is as expected for this type of test, usually 1 hour
* Visually check if the progress of the test (graph) shows that average response times (blue) are stable, errors (red) are minimal and throughput (black) should be stable during whole test

## Step 2: does the application meet the requirements?
Evaluate the lateste loadtest result called "productie"

| ![Does appliation meet requirements summary](https://github.com/ICTU/performancetest-runner/blob/master/01_Teststraat/documents/images/eval_violations_summary.png) | ![Does appliation meet requirements transactions](https://github.com/ICTU/performancetest-runner/blob/master/01_Teststraat/documents/images/eval_violations_transactions.png) |
| --- | --- |

* Check if metric **Threshold violations** is 0. This number reflects the number of transactions that are marked _red_ in column 'evaluated'. This means that the response time for this transaction exceeds the threshold. All _yellow_ marked transactions are just a warning for the developer, only red's are considered as violations. Report the individual transactions that violated their requirement in a ticket for development

## Step 3: did the application speed improve or degrade?
Evaluate the lateste loadtest result called "productie"

| ![Does application improve summary](https://github.com/ICTU/performancetest-runner/blob/master/01_Teststraat/documents/images/eval_degrade_summary.png) | ![Does application improve transactions](https://github.com/ICTU/performancetest-runner/blob/master/01_Teststraat/documents/images/eval_degrade_transactions.png) |
| --- | --- |

* Check if metric **Baseline warnings** is 0. This is the sum of _red_ flags in column 'Delta'. A delta is marked as _red_ if a transaction is marked yellow or red AND has degraded more than 15% compared to the baseline. Green values are not evaluated in delta-evaluation

| ![Does application improve trend](https://github.com/ICTU/performancetest-runner/blob/master/01_Teststraat/documents/images/eval_degrade_trend.png) |
| --- |

* If some transactions violate the thresholds, check when it started! In the transaction response time history, check at which point in history the violation started and thus which changes are checked in. If tests run on a daily basis, you can easily get to know the pack of changes that are checked in right before that. Check what was changed in that particular testrun, the scope of code changes between tests is limited, this will reduce the time to investigated

## Step 4: will the application keep being stable (endurance)?
Evaluate the latest endurance testresult called "duurtest"

| ![Does application improve trend](https://github.com/ICTU/performancetest-runner/blob/master/01_Teststraat/documents/images/eval_duration_stability_norm.png) |
| --- |

* Check if metric **Trendbreak stability** is 100% (breaks at 100% progress = does not break)
* Visually check if response times and throughput were stable during the full duration of the testrun

## Step 5: to what level can the application be overloaded (stress)?
Evaluate the latest stresstest result called "stresstest"

**Important**: This test is meant to create an overload situation. Many transactions will be marked as red which is normal for this stress test. Do not care about requirement violations for this type of test!

| ![What is breaking point](https://github.com/ICTU/performancetest-runner/blob/master/01_Teststraat/documents/images/eval_stress_trendbreak.png) |
| --- |

* Check if metric **Trendbreak ramp-up** is acceptable. This metric reflects the percentage of max stress load at which the application 'breaks'. Max stress load in this test is usually 2x, 5x or 10x the load used for the loadtest (productie). So if trendbreak is 50% and max stress load is 5x production load, the application is able to handle up to 50%x5=2,5x normal production load. The team can determine if this margin is enough for the test environment
* Visually check if the trendbreak metric is right, in some cases the algorythm used to calculate the trendbreak metric does not draw the right conclusion
* Check if the trendbreak metric is stable compared to previous tests, use the trend graph for this metric
* Please consider that maintenance jobs of any kind running simultaniously on the same hardware could impact this test. Some testruns could be considered 'useless'