IN order for the performance test automation to work properly, be sure to implement some basic guidelines in order for the mechanism and metrics to work right.

Script
* transactions that are reported on should have at least a number/sring pattern in it: <number><number><underscore>
* load parameters should be configured in a 'user defined variables' component, named WORKLOAD_<workload name> for: productie, duurtest, stresstest
* be sure to define an extra load level Verificatie (WORKLOAD_Verificatie)
workload components will be enabled/disabled automatically depending on the load level that is executed

Test patterns
* loadtest (productie): be sure to execute enough iterations to have all transactions execute for minimum of 100 times
* stresstest: be sure to test at least 30mins, the baseline is taken between 5 and 15mins
* stresstest: be sure to slowly raise the load to ensure the algorythm detects the breakingpoint
* endurance test: be sure to test at least 6 hours