![acme_screenshot](https://github.com/HansvdLaan/GRRBAC-Verifier/blob/master/documentation/images/acme_example_1.PNG)

For demonstration purposes, we also developed a CLI version of the policy verifier.

The CLI can be booted as a jar ```java -jar ./PolicyVerifier.jar [policy file] [-allp]```. 

The parameter ```-allp``` forces the engine to initialize all patterns. By default, all patterns regarding the context-dependent authorization constraints are not initialized. This includes various patterns computing conditional reachability for users. This drastically reduced initialization time, however it means that some commands might take longer as they might use patterns which have not yet been initialized. More about this trade-off can be found in my thesis. 

The CLI has a few important limitations. As it was developed for demonstration purposes, it is not feature complete. The CLI only allows for modifications to the authorization model and the building toplogy, not the authentication model! Furthermore, the CLI is also slower then our headless prototype verification engine. This is because a limitation in the underlying engine (see: [link](https://bugs.eclipse.org/bugs/show_bug.cgi?id=568963)). 


