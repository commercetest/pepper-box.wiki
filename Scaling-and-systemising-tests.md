# Context
We'd like to be able to scale our testing and therefore the tests we perform. There is more to testing than test execution, for instance preparing the scripts and test environment, running sanity checks, synchronising the tests and environment, etc. Monitoring of the system and the test nodes is also important to determine aspects such as their workload and any warnings, failures, or other potential problems that may affect or even invalidate the tests. Also - particularly for longer running tests - providing ongoing status and progress information may help the testers and the testing. And after the tests have finished there's the data collection, analysis, and archiving to address.

It's easy (for me at least) to lose track of which tests were run when, what happened, and the logs and results files. Having a consistent method to name and manage files and other artefacts can materially improve the testing experience and the quality (and therefore the value) of the testing. 
# Guarding against invalidating tests
Generally we're likely to have various expectations or assumptions about things that will hold true for the duration of a test. These may include practical aspects such as the machines having enough disk space. Our tests may be compromised or invalidated if these expectations / assumptions fail, especially during the actual testing. Furthermore they may be hard to discern during the testing and we may waste lots of time and frustration trying to deal with their effects. Our credibility may also suffer...

Note: for some tests we may actually want things to go wrong such as testing the effects of a Kafka node running out of storage for the log files. However we're unlikely to want nodes to fail during other tests :)

To help reduce the likelihood of invalidating tests we can run various checks and preliminary tests. We may also use heuristics such as requiring a minimum of 30% and 1GB of available space per node. These heuristics may be worth tweaking for your project, tests, and environment. For instance a large volume, long running test may justify a larger safety margin of available storage.
# Testing Terms and Concepts
## OFAT and MFAT
* OFAT = change **O**ne **F**actor **A**t A **T**ime
* MFAT = change **M**any **F**actors **A**t A **T**ime

# Applying the concepts
* Make configuration changes easy and consistent to perform and track. For instance, make visible key parameters such as message sizes, the number of topics, the servers, etc. 
* Separate configuration settings primarily related to the environment from those primarily related to the testing.

# Further reading
* Quality Engineering Using Robust Design, by Madhav S. Phadke. The author introduces ways to use and analyse tests which involve many factors.  
* A 3 part series with tips and advice on applying a performance reporting / performance engineering approach. The series focuses on jmeter and web rather than generic processes or Kafka so expect to adapt the advice and approach. [Part 1 of the articles](https://www.blazemeter.com/blog/testing-making-your-performance-engineering-more-efficient-part-1)