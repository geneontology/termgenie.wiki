TermGenie is a multi-module project. It separates different task into their own sub-projects.

##1 - TermGenie-Parent
Use maven to have single point for major parts of the configuration. This includes compiler settings and other build parameters.

TermGenie makes use of the advanced dependency management of Maven to specify versions and exclusions for library dependencies. 

Furthermore, the parent project contains a folder with eclipse specific settings, including code style and launchers.

##2 - Core
The TermGenieCore project defines the core data structures and interfaces of TermGenie.

One fundamental task in TermGenie is the handling of ontologies. Although the loading is done via APIs (owl-api), there is still the need to specify the required ontologies, and handling of reloading and caching of ontology files. The later one is especially important for a consistent and reliable test environment.

The API for loading of ontologies is provided by [OWLTools](https://github.com/owlcollab/owltools). It is available on github and is mostly maintained by [BerkeleyBOP](http://www.berkeleybop.org/). owlools is a wrapper on top of the OWL-API. It includes also the reasoner dependency (ELK) used in TermGenie.

###2.1 Resource Management and Locking
To guarantee the correctness of the results, it is necessary to control the access to shared resources. In TermGenie there are currently three type of resources which are controlled with access locks:  ontologies, reasoners, and the ontology id handler.

All managed resources cannot/shouldn't be access directly. They have managers, which marshal the individual tasks, requesting such a resource.

In TermGenie, it is more important to produce consistent results, than to have a high through-put. 
As there are very few concurrent users, exclusive locks are used in these managers. They are implemented using the Java Semaphore with fair and binary settings.
For tasks requesting more than one resources, there is a special manager to avoid potential deadlocks.

###2.2 Inversion of Control
TermGenie uses the [guice](https://github.com/google/guice) Inversion of Control (IOC) and Dependency Injection framework for managing the creation of objects and its dependencies.

This approach minimize the need for factories and other hard-coded dependencies. This allows easy testing and modular configurations.

###2.3 Events

To reduce code dependencies, we use the event-bus framework [simpleeventbus](http://code.google.com/p/simpleeventbus/). It removes the need to directly register users as part of the observer pattern. Instead the user implements an event listener and registers it at the event bus.

In TermGenie the main event is the change of an ontology.

##3 - Rules
Implements the rules to generate new terms. TermGenieRulesDynamic makes use of patterns provided from a configuration. The current engine uses JavaScript to interpret these rules. An XML-based configuration is used, as it provides a schema file (xsd) for verification.

The js rule engine provides a set of convenience methods to simplify the scripting of term generation rules. The methods are specified in the interface TermGenieScriptFunctions.

But a term generation rule is more than the script. It defines a set of input fields, ontologies and other required building blocks. These inputs can be used in the js scripts to generate labels, synonyms, definitions (logic and textual) or relations.

The engine employs the reasoner to verify the proposed new classes, including the automatic generation of relations. The relations are inferred from class equivalence axioms in Manchester style OWL syntax.

##4 - Auto-Completion
Using the Lucene-API to create an in-memory index of term-label and term-identifiers for fast auto-completion. Furthermore, it is possible to restrict searches to custom-branches of ontologies. 

Advantage: 
 * Full control over what is in the index
 * Easy update and adding of new ontologies

Disadvantage: Every TermGenie instance has its own index with and needs more memory.
(The additional memory usage for the index is not a problem. The in-memory ontology representation will always be bigger.)
The index-implementation uses a reasoner to infer the relevant class-subsets starting from a set of root terms. 

##5 - Commit

Every (verified) ontology change needs to be committed to some sort of repository before becoming globally available. But potentially every target ontology needs a different adapter. Thus, the commit is separated into an API and multiple implementation modules. This allows to add additional implementation and re-use existing adapters (i.e. SVN).

Currently there are three modules:
 * *Commit-API* Define interfaces and data objects to describe and execute a commit operation.
 * *Commit-Core* Re-usable parts of the commit process, independent of the SCM implementation
 * ~~*CVS* Adapter for handling operations on a CVS repository.~~ (Support for CVS has been removed)
 * *SVN* Adapter for handling operations on a SVN repository
 * *Git* Adapter for handling operations on a Git (GitHub) repository
 * *GO* GeneOntology specific operations for a commit using a CVS or SVN repository

##6 - UserManagement

The TermGenieUserManagement projects defines in its API the minimal data we manage for each user. The main identifier for a user is an e-mail address.

For GO, there is the TermGenieUserManagement-GeneOntology project,  which makes use of additional files from the GOC. It retrieves additional user data such as screen name and commit user name.

##7 - Persistence

Although the main data of TermGenie is represented in the ontologies. There is the need to store additional information. This includes the used and available identifiers for new ontology terms and the history of committed terms for managing purpose and to avoid committing terms multiple times due to a time-lag in publishing changes to the public version.

The storing of data is done using an ORM framework. The chosen implementation is [OpenJPA](http://openjpa.apache.org/). It is a light-weight alternative to Hibernate, relying mostly on annotations and a single configuration file.

To provide a stand-alone version (no requirement for an external database for production or testing), embedded database back-ends are used to store the data. Currently, there are two implementations configured: hslqdb, h2. However, sqlite and derby seem to have problems with openjpa.
The derby/javadb engine was removed, due to problems with the mapping of strings into the appropriate db-schema (varchar too long).

If necessary, it is possible to use mysql or postgresql. OpenJPA has adapters for both database management systems.

##8 - WebApplications

TermGenie is a web applications. It follows a simple client-server architecture. 

The client is the TermGenie website running in a browser using JavaScript and JSON-RPC to communicate with the server.

The Server has two task: 
 1. Delivering the web page and JavaScript files for the browser, and 
 1. Handle JSON-RPC requests. Map requests and its parameters to their corresponding Java implementations and function calls.

To simplify the code TermGenie uses an extended [json-rpc](http://code.google.com/p/json-rpc/) version. It provides a light-weight JSON-RPC server implementation as Java servlet and a JavaScript library for clients.

Although limited in its mapping, it provides clean JavaScript objects, which are simple to handle.

The authentication for users is handled via [Persona (prev. known as BrowserID)](https://login.persona.org/). The authorization is handled via a config file in json format. Additional user management is done in the TermGenieUserManagement module.

###7.1 TermGenieJQuery

The TermGenieJQuery project is the implementation of the TermGenie web application. It uses the jQuery JavaScript library to create and handle the dynamic parts of the website.

The project is configured with a minimal set of ontologies and rules, to allow fast testing during the development.

###7.2 Spins
Web applications derived from the TermGenieJQuery project are called spins. The projects are created using the 'war overlay' feature from maven. This allows to re-use all resources from the TermGenieJQuery. 

Only the resources unique or changed in the spin need to be in the project. It eliminates the need to copy resources by hand.

The following spins provide term generation for a single target ontology: TermGenieWebAppCL, TermGenieWebAppGO, TermGenieWebAppHPO, TermGenieWebAppMP, TermGenieWebAppOBA, TermGenieWebAppEnvo