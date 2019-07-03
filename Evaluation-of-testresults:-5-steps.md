## Step 1: check if the testrun was succesfull

| ![Was testrun successful](https://github.com/ICTU/performancetest-runner/blob/master/01_Teststraat/documents/images/eval_wasrunsuccessful.png)|
|---|

* Fault percentage (Transactions failed) should be <10%
* Duration of the test (Duration) is as expected for this type of test
* The progress of the test (graph) should show that average response times (blue) are stable, errors (red) should be minimal and throughput (black) should be stable during whole test

## Step 2: does the application meet the requirements?

| ![Does appliation meet requirements summary](https://github.com/ICTU/performancetest-runner/blob/master/01_Teststraat/documents/images/eval_violations_summary.png) | ![Does appliation meet requirements transactions](https://github.com/ICTU/performancetest-runner/blob/master/01_Teststraat/documents/images/eval_violations_transactions.png) |
| --- | --- |

* Number of threshold violations (Threshold violations) should be 0. This number reflects the number of transactions that are marked _red_ in column 'evaluated'. This means that these transactions exceed the maximum value of response time for that transaction. All _yellow_ marked transactions are just a warning for the developer, they are not considered as violations. Report the individual transactions that violated their requirement in a ticket for development.

Step 3: did the application improve or degrade in terms of speed?

Step 4: will the application keep being stable in the long run (endurance)?

Step 5: to what extend can the application be overloaded (stress)?