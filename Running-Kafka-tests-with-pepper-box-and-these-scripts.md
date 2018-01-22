# Introduction
Here's how to run the test scripts so that we can test the performance of Kafka when producing and consuming messages. This wiki page aims to show the connections between the code, and at least one way to configure various parameters.
## On command-line parameters
Use `jmeter -Jthreadz=7` not `jmeter -Dthreadz=7` if you want the scripts to also be able to access the values specified at the command-line.
In configuration pages (i.e. presented in JMeter's GUI where the user is able to specify User Defined Values, etc) the syntax to access either of these command-line parameters is: `${__P(threadz, 5)}` The `5` is a default parameter that'd be used if jmeter doesn't find the specified parameter.
## The interactions between the scripts
The consumer script has been written to share various common settings with the producer. These include the topic name and various security configuration details. NB: Currently (22 Jan 2018) the code isn't fully integrated. See https://github.com/commercetest/pepper-box/issues/7 and check the rest of the issues https://github.com/commercetest/pepper-box/issues for the latest details and plans.

**To be continued...**