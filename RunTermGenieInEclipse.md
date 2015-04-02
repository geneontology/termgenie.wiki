#TermGenie in Eclipse

For development and debugging (including hot code replace), it is necessary to run TermGenie in Eclipse. 
Currently, TermGenie has no direct code dependency to any servlet-aware server. But the recommended and tested server is jetty.

To avoid problems (i.e. WebToolPlattform), every TermGenie instance has a test project. The test project uses an embedded jetty and can be started via a main method.
An ant script is provided to setup the required webapp folder and data (i.e. ontology SCM).

*Update* The parent project contains now a folder (misc/eclipse-launchers) with several eclipse laucher configurations.