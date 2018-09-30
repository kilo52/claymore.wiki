# Developer Documentation

Although all classes have Javadocs attached to them, additional documentation is being provided here to help you understand how things work and to give some examples on how to use the APIs.

* io-package: Classes responsible for serialization and reading/writing of files
  * [CSVFileReader & CSVFileWriter](https://github.com/kilo52/claymore/wiki/CSV-Files): Working with CSV-files from the filesystem.
  * [DataFrameSerializer](https://github.com/kilo52/claymore/wiki/DataFrameSerializer): Serialization support for DataFrames.
  * [ConfigurationFileHandler](https://github.com/kilo52/claymore/wiki/ConfigurationFileHandler): Support for reading and writing of *.config* files.
  * [PropertiesFileHandler](https://github.com/kilo52/claymore/wiki/PropertiesFileHandler): Simple parser for *.properties* files.
* struct-package: Interfaces and implementations for data structures
  * [DataFrames](https://github.com/kilo52/claymore/wiki/DataFrames): Flexible and generally useful DataFrame implementations
* util-package: Various utility-classes to make life a little bit more convenient
  * [ArgumentParser](https://github.com/kilo52/claymore/wiki/ArgumentParser): A parser for command line arguments.
  * [Chronometer](https://github.com/kilo52/claymore/wiki/Chronometer): A chronometer that can measure time and notify a caller after a predefined amount of time has elapsed.
