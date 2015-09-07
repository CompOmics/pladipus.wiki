#Example configuration
----
###Example template

The following is an example template for a denovoGUI run. 
Note that : <br>
<ul>
    <li>The location of the jar is a parameter that doesn't change, hence it is a run parameter (fixed)</li>
    <li>Input, parameter and output are all declared per task, they are job parameters (variable)</li>
</ul>
<br>

&lt;template run='Example_DenovoGUI' user='pladmin' priority='4'&gt;<br>
&ensp;&lt;steps&gt;<br>
&ensp;&ensp;&lt;step class="com.compomics.pladipus.denovo.processsteps.DenovoGUISetupStep"/&gt;<br>
&ensp;&ensp;&lt;step class="com.compomics.pladipus.denovo.processsteps.DenovoGUIStep"/&gt;<br> 
&ensp;&lt;/steps&gt;<br> 
&ensp;&lt;parameters&gt;<br>
&ensp;&ensp;&lt;run&gt;<br>
&ensp;&ensp;&ensp;&lt;param name='DenovoGUI' value ='/home/compomics/.compomics/pladipus/tools/DenovoGUI-1.7.0/DenovoGUI-1.7.0.jar'/&gt;<br>
&ensp;&ensp;&lt;/run&gt;<br>
&ensp;&ensp;&lt;job&gt;<br>
&ensp;&ensp;&ensp;&lt;param name ='<font color="red">input</font>' default='default'/&gt;<br>
&ensp;&ensp;&ensp;&lt;param name ='<font color="blue">parameterFile</font>' default='default'/&gt;<br>
&ensp;&ensp;&ensp;&lt;param name ='<font color="green">outputFolder</font>' default ='default'/&gt;<br>
&ensp;&ensp;&lt;/job&gt;<br>
&ensp;&lt;/parameters&gt;<br>
&lt;/template&gt;<br>

----
###Example job config
This is what the corresponding TSV file could look like.
Note that : <br>
        <li>Every job parameter is represented in a column in a file. Pladipus will not accept files with missing or additional parameters, except when these are declared in the provided template. </li>
        <li>Every line is internally translated to a job. In this example, there will be n jobs generated for the 'Example_DenovoGUI' run </li>

Example :
    <table cellspacing="25">
        <tr>
            <th><font color="red">input</font></th>
            <th><font color="blue">parameterFile</font></th>
            <th><font color="green">outputFolder</font></th>    
        </tr>
        <tr>
            <td>/mnt/pladipus/data/test_1.mgf</td>
            <td>/mnt/pladipus/data/test_1.par</td>
            <td>/mnt/pladipus/output/result_1/</td>
        </tr>
        <tr>
            <td>/mnt/pladipus/data/test_2.mgf</td>
            <td>/mnt/pladipus/data/test_2.par</td>
            <td>/mnt/pladipus/output/result_2/</td>
        </tr>
        <tr>
            <td>/mnt/pladipus/data/test_3.mgf</td>
            <td>/mnt/pladipus/data/test_3.par</td>
            <td>/mnt/pladipus/output/result_3/</td>
        </tr>
        <tr>
            <td>...</td>
            <td>...</td>
            <td>...</td>
        </tr>
        <tr>
            <td>/mnt/pladipus/data/test_n.mgf</td>
            <td>/mnt/pladipus/data/test_n.par</td>
            <td>/mnt/pladipus/output/result_n/</td>
        </tr>
    </table>

----