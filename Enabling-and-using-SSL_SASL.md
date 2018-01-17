Pepper-box's [README](https://github.com/commercetest/pepper-box/blob/master/README.md) provides the context for this wiki page i.e. please follow the instructions there to build and add pepper-box to jmeter.

Notes: I built the code for jmeter version 3.2 (which uses log4j) and kafka 0.10.2.1 (as I experienced runtime issues when I tried building for 0.11). I hope we'll be able to build, deploy and run pepper-box for recent and current releases of both jmeter and kafka, for now if you use the same settings I did you may avoid some problems. Once you have a working environment then it's easier and more fruitful to explore using newer releases. Check the kafka Apache release notes for and (in-)compatibility issues.

Summary of steps:
* [Download](https://archive.apache.org/dist/jmeter/binaries/) and unpack apache jmeter 3.2 (if necessary) `tar xvf apache-jmeter3.2.tar`
* Build pepper-box using the instructions in the README and copy `pepper-box-1.0.jar` to `./lib/ext/` of where you've unpacked jmeter e.g. `~/apache-jmeter3.2/`
* assuming you're using a terminal window (as you're likely to do to run a full test), add jmeter to the path e.g. `export PATH=``pwd``/bin:$PATH` (replace the double back-ticks around `pwd` with single back-ticks, they're a workaround so the command is displayed here.)
* Start jmeter and create a test script that incorporates a Pepper Box Config and a Java Sampler that uses the pepper-box Sampler (using the instructions in the README)
* Configure both. Details of what parameters to include for `SSL_SASL` follow this section
* Save the configuration file.
* Tip: start a consumer that's correctly configured to use `SSL_SASL` (for now that's outside the scope of this wiki page). This will enable you to see the messages produced by pepper-box as they arrive.
* Run the test in jmeter. Tip: consider setting the log level to DEBUG in jmeter especially if things don't seem to be working. The log can be viewed in jmeter, or by reading the log file that's being created, typically called `jmeter.log` in the same folder that jmeter was started in. 


