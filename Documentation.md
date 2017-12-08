# Documentation
The post important part of the project hierarchy is as follows:
* **General/** - General functions and classes not fitting to any other topic
* **Preprocessor/** - Collection of preprocessor directives
* **Services/** - Implementations of specific web services
  * **Http/** - Things you need to build an HTTP server
* **String/** - Everything about strings
  * **[PeoplezString](PeoplezString)** - Very efficient string implementation getting rid of the memory management overhead
  * **PeoplezStringBuilder** - A construct to efficiently combine strings
* **System/** - Collection of system interactions
  * **Arguments/** - Program argument parser
  * **Commandline/** - Command line interactions
  * **IO/**
    * **Network/**
      * **ConnectionsManager** - Manages network socket operations
      * **(Secure)Socket** - Represents a single network connection
  * **Resources** - Managers sources with high latency (i.e. file content)