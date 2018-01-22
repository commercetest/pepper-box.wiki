# Introduction
Here's how to run the test scripts so that we can test the performance of Kafka when producing and consuming messages. This wiki page aims to show the connections between the code, and at least one way to configure various parameters.
# Key ingredients
There are various ingredients that need to be combined for the tests to run and work together. These include:
* The pepper-box sampler, built from this codebase (as it uses various parameters contains specific behaviours),
* The consumer script, currently called [kafka-consumer-timestamp.groovy](https://github.com/commercetest/pepper-box/blob/julianharty/add_ssl_sasl_support/src/groovyscripts/kafka-consumer-timestamp.groovy),
* A JMX Test Plan (generally created locally by whoever is designing the tests),
* Various configuration settings,
* A machine to develop the Test Plan and test it can interact with the kafka system,
* Somewhere to run higher volume tests e.g. on AWS where jmeter is run from the command-line rather than interactively.

# Configuration settings
## On command-line parameters
Use `jmeter -Jthreadz=7` not `jmeter -Dthreadz=7` if you want the scripts to also be able to access the values specified at the command-line.
In configuration pages (i.e. presented in JMeter's GUI where the user is able to specify User Defined Values, etc) the syntax to access either of these command-line parameters is: `${__P(threadz, 5)}` The `5` is a default parameter that'd be used if jmeter doesn't find the specified parameter.

## The interactions between the code
The consumer script has been written to share various common settings with the producer. These include the topic name and various security configuration details. NB: Currently (22 Jan 2018) the code isn't fully integrated. See https://github.com/commercetest/pepper-box/issues/7 and check the rest of the issues https://github.com/commercetest/pepper-box/issues for the latest details and plans.

**To be continued...**