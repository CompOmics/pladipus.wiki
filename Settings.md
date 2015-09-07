# Settings
The configuration can be done using the installer. 
They can also be changed manually, for example when a headless install is required.

* [Pladipus settings](#Pladipus-settings)
* [Advanced settings](#activemq-settings)

## Pladipus settings

The configuration file can be found and edited at <br><br>$USER_HOME/.compomics/pladipus/config/network.properties<br><br>

<ul>
    <table border="1">
        <tr><th></th><th>Database Settings</th><th></th></tr>
        <th>Property</th><th>Definition</th><th>Default value</th>
        <tr><td>db.host</td><td>The hostname or IP-adress of the mySQL server</td><td>localhost</td></tr>
        <tr><td>db.port</td><td>The port that the mySQL-service is listening on</td><td>3306</td></tr>
        <tr><td>db.login</td><td>The account that can connect with both read and create rights to the mySQL database</td><td>root</td></tr>
        <tr><td>db.pass</td><td>The password for the mySQL login (if any)</td><td></td></tr>
        <tr><th></th><th>ActiveMQ Settings</th><th></th></tr>       
        <th>Property</th><th>Definition</th><th>Default value</th>
        <tr><td>AMQ.host</td><td>The hostname or IP-adress of the activeMQ server</td><td>localhost <a href=</td></tr>
        <tr><td>AMQ.port.queue</td><td>The port that the activeMQ-service is listening on to withdraw jobs from the queue</td><td>3389</td></tr>
        <tr><td>AMQ.port.jmx</td><td>The port that is used to access the management console (don't change unless the default port is in use)</td><td>1099</td></tr>
        <tr><td>AMQ.version</td><td>The currently used activeMQ version</td><td>5.11.1</td></tr>
        <tr><td>AMQ.max.retry</td><td>The amount of times a job can be relaunched due to failure before being discarded by the system</td><td>5</td></tr>
        <tr><th></th><th>Other Settings</th><th></th></tr>
        <th>Property</th><th>Definition</th><th>Default value</th>
        <tr><td>logging.level</td><td>The level output that will be displayed on the console</td><td>INFO</td></tr>
        <tr><td>app.classpath</td><td>The folder where pladipus steps will be loaded from<td>$USER_HOME/.compomics/pladipus/external/</td></tr>
    </table><br>
</ul>

## Changing default activeMQ settings

This file can be found at $USER_HOME/.compomics/pladipus/activeMQ/apache-activemq-5.11.1/conf/activemq.xml, however, all changes made to this configuration have to be made in the [Pladipus Settings](#pladipus-settings) as well<br>


<br><b><font color="red">Do only edit these parameters in case the ports are already in use!!!</font></b><br>

<h3> Changing the ActiveMQ port for queues </h3>

<pre>
 1. Locate the following XML-entry in the config file :<br> 
        &lt;transportConnectors&gt;<br>
            &lt;transportConnector name="openwire" uri="tcp://localhost:<font color="red">3389</font>?jms.prefetchPolicy.queuePrefetch=1"/&gt;<br>
        &lt;/transportConnectors&gt;<br>
 2. replace <font color="red">3389</font> with the new, available and open port of your choice 
</pre>


<h3> Changing the ActiveMQ port for the jmx management console </h3>
<pre>
    1. Locate the following XML-entry in the config file :<br> 
        &lt;managementContext&gt;<br> 
            &lt;managementContext connectorPort="<font color="red">1099</font>" createConnector="true"/&gt;<br> 
        &lt;/managementContext&gt;<br> 
    2. Replace <font color="red">1099</font> with the new, available and open port of your choice 
</pre>

