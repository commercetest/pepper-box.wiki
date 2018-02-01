# Introduction
We aim to make the tests relatively easy to configure and run. To do so we use various features and utilities integrated in jmeter. This were confusing for us and might also be confusing for you, so we'd like to explain how the configuration works and how jmeter then uses the information provided by you (or the defaults incorporated in this codebase) so you can use what we've created effectively, reliably and consistently.

# The main components
Here's how to run the test scripts so that we can test the performance of Kafka when producing and consuming messages. This wiki page aims to show the connections between the code, and at least one way to configure various parameters.
# Key ingredients
There are various ingredients that need to be combined for the tests to run and work together. These include:
* The pepper-box sampler, built from this codebase (as it uses various parameters contains specific behaviours),
* The consumer script, currently called [kafka-consumer-timestamp.groovy](https://github.com/commercetest/pepper-box/blob/julianharty/add_ssl_sasl_support/src/groovyscripts/kafka-consumer-timestamp.groovy),
* A JMX Test Plan (generally created locally by whoever is designing the tests),
* Various configuration settings,
* A machine to develop the Test Plan and test it can interact with the kafka system,
* Somewhere to run higher volume tests e.g. on AWS where jmeter is run from the command-line rather than interactively.

# Where to configure settings you're likely to change frequently.
We have designed the project to use a `user.properties` file, such as https://github.com/commercetest/pepper-box/blob/master/user.properties 

TODO add note of the extra optional property `topic.prefix`

# Where to configure parameters seldom revised
This project extends https://github.com/GSLabDev/pepper-box and in turn that's inspired by an earlier project https://github.com/BrightTag/kafkameter using an approach described in the following blog post http://codyaray.com/2014/07/custom-jmeter-samplers-and-config-elements  

# Where to configure parameters not currently supported in this project
In short, you can add additional configuration parameters either directly in the source code or add support for them in one or more of the existing configuration mechanisms.
 
# Configuration settings
See https://github.com/commercetest/pepper-box/wiki/Enabling-and-using-SSL_SASL for general information on how to enable the various settings for SASL_SSL and on deployment. 
## The interactions between the code
The consumer script has been written to share various common settings with the producer. These include the topic name and various security configuration details. NB: Currently (22 Jan 2018) the code isn't fully integrated. See https://github.com/commercetest/pepper-box/issues/7 and check the rest of the issues https://github.com/commercetest/pepper-box/issues for the latest details and plans.
## Using the Consumer script
The script is in this project's `src/groovyscripts` folder. I suggest you copy this into a folder that's local to where you'll run jmeter e.g. in a folder called `./groovyscripts`. This script will need adding to your Test Plan in jmeter. Typically you're likely to do so by creating a new Thread Group and adding a new JSR223 Sampler. Add the filename in the `File Name` section. Alternatively you could copy the script's contents into the Script section. There's a useful 3-part article at https://jmetervn.com/ and particularly part 3 https://jmetervn.com/2017/01/13/jsr223-with-groovy-variables-part-3/ 
## Configuring the Thread Groups
There are several ways to provide configuration details...
1. They can be hand-coded per Sampler
1. They can be added as User Defined Variables and then referenced in each Sampler
1. They can be configured using command-line parameters and again referenced in each Sampler
I recommend the last of these options if you're aiming to run batches of tests with different configurations such as the number of concurrent threads.
### On command-line parameters
Use `jmeter -Jthreadz=7` not `jmeter -Dthreadz=7` if you want the scripts to also be able to access the values specified at the command-line.
In configuration pages (i.e. presented in JMeter's GUI where the user is able to specify User Defined Values, etc) the syntax to access either of these command-line parameters is: `${__P(threadz, 5)}` The `5` is a default parameter that'd be used if jmeter doesn't find the specified parameter.

There's a useful stackoverflow topic on using command-line parameters to configure jmeter tests https://stackoverflow.com/questions/14317715/jmeter-changing-user-defined-variables-from-command-line and a useful guide that you can follow along to learn more about jmeter and the various ways properties can be configured https://www.blazemeter.com/blog/apache-jmeter-properties-customization
# Screenshots
![Screenshot of the possible set of user-defined variables](https://github.com/commercetest/pepper-box/wiki/images/UserDefinedVariables.png)
Example of the relevant User Defined Variables

![Configuring pepper-box's Plain Text generator for approximately 500 bytes](https://github.com/commercetest/pepper-box/wiki/images/PepperBoxPlainTextShortConfiguration.png)
Example of configuring pepper-box's plain text message generator

![Java Request configured to use pepper-box](https://github.com/commercetest/pepper-box/wiki/images/JavaRequestPartConfiguration.png)
Java Request configured to use pepper-box

![Example configuring the Kafka Producer](https://github.com/commercetest/pepper-box/wiki/images/KafkaProducersConfiguration.png)
Example configuring the Kafka Producer

![Example configuring the Kafka Consumer](https://github.com/commercetest/pepper-box/wiki/images/KafkaConsumersConfiguration.png)
Example configuring the Kafka Consumer

**To be continued...**