## Installing the framework

Installing Pladipus can be easily done by running the pladipus installer [here](http://genesis.ugent.be/pladipus/download/Pladipus-installer-0.3.0.jar) and follow the on screen messages. 

In the case of a headless installation : 

* Download the correct version for your operating system : 

[Linux](http://genesis.ugent.be/pladipus/download/pladipus-linux) | [Windows](http://genesis.ugent.be/pladipus/download/pladipus-windows) 

* Extract the folder contents in the user home directory (for example : `C:\Users\Kenneth` for Windows or `/home/Kenneth` for Linux)

For further details on how to correctly configure pladipus, please consult the [wiki](https://github.com/compomics/pladipus/wiki/Settings) and the [troubleshooting page](https://github.com/compomics/pladipus/wiki/Troubleshooting). For further questions, feel free to  [contact the developers](mailto:kenneth.verheggen@ugent.be)

Please consult the manual on how to install and setup a pladipus network.

* Start the activeMQ server by double clicking the executable file that was created on your desktop during the installation. Alternatively, you can run the following command : 

`java -jar $USER_HOME/.compomics/pladipus/activeMQ/apache-activemq-5.11.1/bin/activemq.jar start`

* Verify that the mySQL server is running


* Launch the Pladipus management console by double clicking the generated shortcut on the desktop or by executing the following command

`java -jar $USER_HOME/.compomics/pladipus/Pladipus-execution-0.3.0/Pladipus-execution-0.3.0.jar`

----

# Pladipus Demo

A preconfigured setup is available online. In order to launch the run, please download the following files : 

*[Example template file](http://genesis.ugent.be/pladipus/examples/sequence_database_search/configuration/example_template.xml)

*[Example job configuration file](http://genesis.ugent.be/pladipus/examples/sequence_database_search/configuration/example_configuration.tsv)




----