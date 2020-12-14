# CLI Version

For demonstration purposes, we also developed a CLI version of the policy verifier. We found that this speaks more to one's imagination then passing unit tests and a bunch of graphs. 


![acme_screenshot](https://github.com/HansvdLaan/GRRBAC-Verifier/blob/master/documentation/images/acme_example_1.PNG)

The CLI can be booted as a jar ```java -jar ./PolicyVerifier.jar [policy file] [-allp]```. By default, all patterns regarding the context-dependent authorization constraints are not initialized. This includes various patterns computing conditional reachability for users. This means that some commands might take longer. However, initialization time is drastically reduced. The parameter ```-allp``` forces the engine to initialize all patterns. More about this trade-off can be found in my thesis. 

An overview of all commands can be obtained through the ```help``` command. To get more information about a command, append help after the command. 
