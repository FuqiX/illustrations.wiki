# Recipe 1.3: How to deploy the service internally

Recipe on how to deploy each service identified in R1.1 locally. Just give one example for now, eg OLS; can add a skeleton for others if needed, with links to their documentation

TODO:__TOC__

## Main Objectives:

## Graphical Overview of the FAIRification Recipe Objectives:

## Authors (please add your name):
|Name|Institute|ORCID|Contributions|
|--|--|--|--|
|Fuqi Xu|EMBL-EBI|TODO|TODO|

## Ingredients:
- OLS Docker image 
- OLS documentation: Build a local version of OLS (with Docker)
- OLS Documentation: Build a local version of OLS(without Docker)
## Intro & Background:
Target audience: 
Bioinformaticians. Background knowledge required for the recipes. (bash, ontology, etc.) (Eva)

Ontology lookup service, OLS, is a repository for biomedical ontologies It serves as a single point of access to query, browser and navigates different ontologies. OLS supports the Open Biological and Biomedical Ontology (OBO) Foundry guidelines and connected with other ontology services. It provides both web interface and API to search and browser ontologies. TODO: add reference

## Step by step guide:

1. Installing dependencies

|Software|Version|Description|Installation|
|--|--|--|--|
|Git|TODO >=2.17.1|Get the versioned source file|Official guide(TODO add link)|
|Docker| TODO >=18.09.9|Deliver software in containers |Official guide(TODO add link)|

2. Set up OLS in local environment

```sh
## Download OLS docker image
git clone https://github.com/EBISPOT/OLS-docker
cd OLS-docker

##  Start docker
sudo snap services
sudo snap start docker

## Build OLS docker image
sudo docker build -t ols .

## Run OLS docker image at port 8080
sudo docker run -d -p 80:80 -t ols
```

The local OLS service can be accessed at http://localhost:8080/index 


3. Import ontologies

OLS supports loading ontologies in both `.obo` and `.owl` formats. The ontologies can be loaded by adding ontology metadata to the configuration file `ols-config.yaml`. For public ontologies, the ontology can be added either by adding the ontology URL to the ontology, e.g. `ontology_purl: http://purl.obolibrary.org/obo/duo.owl` Or manually adding all mandatory metadata to the configuration file (see `ols-config.yaml` for an example).  Local ontologies can be added by setting `ontology_purl: file:///opt/ols/<filename>.owl`

The required files include 

```
# Example1: importing ontology using URL
echo ontology_purl: http://purl.obolibrary.org/obo/mondo.owl  >> ols-config.yaml
```
4. Rebuild the container to update the data

## Troubleshooting
Building process runs out of memory wit the following message:
Exception in thread "cluster-2-127.0.0.1:27017" java.lang.OutOfMemoryError: Java heap space
    This issue can be solved by increasing the maximum heap size used by the Java Virtual Machine. Prior to building the image, inside the Dockerfile, change the parameter “JAVA_OPTS” from:
ENV JAVA_OPTS "-Xmx1g"
to:
ENV JAVA_OPTS "-Xmx2g -Xms
2g"




Features-to-be-tested:
Linking to an ontology
Linking to an ontology term 
API for retrieving/submitting/updating/querying data.
UI (search/biosolr), list of all ontologies, 
Checking for updates in other ontologies
Ontology import and export
Maintenance
Step5: Sustainability of local service.  importing ontology to a service when it is running.(without re-running the docker). (Eva, Fuqi).

References:
1.     Documentation < Ontology Lookup Service < EMBL-EBI [Internet]. [cited 2020 Mar 9]. Available from: https://www.ebi.ac.uk/ols/docs/website
Côté, Richard, Florian Reisinger, Lennart Martens, Harald Barsnes, Juan Antonio Vizcaino, and Henning Hermjakob. ‘The Ontology Lookup Service: Bigger and Better’. Nucleic Acids Research 38, no. Web Server issue (July 2010): W155-160. https://doi.org/10.1093/nar/gkq331.
‘Documentation < Ontology Lookup Service < EMBL-EBI’. Accessed 9 March 2020. https://www.ebi.ac.uk/ols/docs/website.

