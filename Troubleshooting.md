# Troubleshooting tips
Here are bits and pieces I've discovered. I hope they'll help you find and fix problems sooner

Here is an obscure error message:
```
[centos@jmeter01 apache-jmeter-3.2]$ time JVM_ARGS="-Xms512m -Xmx4096m" jmeter -t jmeter-script-aws1.jmx -Jthreadz=10 -Jiterationz=10 -n
Error in NonGUIDriver java.lang.IllegalArgumentException: Problem loading XML from:'/data/apache-jmeter-3.2/jmeter-script-aws1.jmx', missing class com.thoughtworks.xstream.converters.ConversionException: 
---- Debugging information ----
cause-exception     : com.thoughtworks.xstream.converters.ConversionException
cause-message       : 
first-jmeter-class  : org.apache.jmeter.save.converters.HashTreeConverter.unmarshal(HashTreeConverter.java:67)
class               : org.apache.jmeter.save.ScriptWrapper
required-type       : org.apache.jorphan.collections.ListedHashTree
converter-type      : org.apache.jmeter.save.ScriptWrapperConverter
path                : /jmeterTestPlan/hashTree/hashTree/hashTree[3]/com.gslab.pepper.config.plaintext.PlainTextConfigElement
line number         : 309
version             : 3.2 r1790748
```

After lots of puzzling over the _contents_ of the `jmx` file I finally realised that the pepper-box jar file was missing from the `apache-jmeter-3.2/lib/ext/` folder on this machine (I have several machines I'm working on). The fix once I realised, was simple - copy the missing file to the correct location `cp ~/pepper-box/target/pepper-box-1.0.jar lib/ext/` on my machine. 