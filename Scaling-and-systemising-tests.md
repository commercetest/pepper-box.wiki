# Context
We'd like to be able to scale our testing and therefore the tests we perform. There is more to testing than test execution, for instance preparing the scripts and test environment, running sanity checks, synchronising the tests and environment, etc. Monitoring of the system and the test nodes is also important to determine aspects such as their workload and any warnings, failures, or other potential problems that may affect or even invalidate the tests. Also - particularly for longer running tests - providing ongoing status and progress information may help the testers and the testing. And after the tests have finished there's the data collection, analysis, and archiving to address.

It's easy (for me at least) to lose track of which tests were run when, what happened, and the logs and results files. Having a consistent method to name and manage files and other artefacts can materially improve the testing experience and the quality (and therefore the value) of the testing. 

# Testing Terms and Concepts
## OFAT and MFAT
* OFAT = change **O**ne **F**actor **A**t A **T**ime
* MFAT = change **M**any **F**actors **A**t A **T**ime

# Applying the concepts
* Make configuration changes easy and consistent to perform and track. For instance, make visible key parameters such as message sizes, the number of topics, the servers, etc. 
* Separate configuration settings primarily related to the environment from those primarily related to the testing.

# Further reading
* Quality Engineering Using Robust Design, by Madhav S. Phadke. The author introduces ways to use and analyse tests which involve many factors.  