#Welcome to the Pladipus wiki!
<img src="https://github.com/compomics/pladipus/wiki/pladipus_logo.jpg" width="200"/><br>
##Content
This wiki consists of the following pages:

* [Manual: extensive howto with screenshots and example usage](https://github.com/compomics/pladipus/wiki/Manual)
* [Settings: guide to configuring Pladipus](https://github.com/compomics/pladipus/wiki/Settings)
* [Example Run/Job Configuration: example to illustrate template/configuration interaction](https://github.com/compomics/pladipus/wiki/Example-job-configuration)
* [Video Tutorial: a video tutorial on the usage of Pladipus](https://github.com/compomics/pladipus/wiki/Video-Tutorial)

----
##The History of Pladipus

Recent efforts to reveal the “Human Proteome” have caused the field of proteomics to gain momentum. Thanks to the contributing research groups (laboratories of Pandey and Kuster), the results of these studies have brought novel insights into transcriptional and translational mechanisms. Despite the data being publicly available, the unprecedented volume and complexity of proteomics data hampers its (re)usage. Specialized infrastructure in the form of a grid or cluster based computation system is required to process large datasets. These solutions are however known to be expensive and require a lot of expert intervening, putting further restraints on the reusability of proteomics data. This phenomenom is not confined to proteomics and occurs in all other data-intensive fields.

The Platform for Distributed Proteomics Software (<b>Pladipus</b>) was developed in response to these challenges. Pladipus is a cheap and accessible grid based computing framework that enables the entire proteomics community to perform large scale reprocessing of public proteomics datasets. It is able to incorporate existing, idle hardware into the processing network, dramatically reducing both the cost and maintenance required. 

The decrease of the total processing time is depending on the size of the machine pool. The more machines that are able to pay their dues, the faster the entire analysis proceeds. Even though the total workload is still enormous, individual machines see no difference between a single search and a behemoth large scale analyses. They are blind to the "bigger picture". As shown in the following graph, when repeating 10 identical searches on various network sizes (each datapoint is the time required by a pladipus network of n size), the total processing time is reduced to waiting for a single analyses, with some overhead related to the networking traffic !<br>
<img src="https://github.com/compomics/pladipus/wiki/Pladipus_Wall_Time.png"/><br>
</br>


----

<font colour="grey">The pladipus logo was created by Elodie Adam (elodie.adam@hotmail.be)</font>