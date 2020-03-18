# Recipe 1.3: How to deploy the service internally

Recipe on how to deploy each service identified in R1.1 locally. Just give one example for now, eg OLS; can add a skeleton for others if needed, with links to their documentation (TODO:delete)

TODO:__TOC__

## Main Objectives:

## Authors :
|Name|Institute|ORCID|Contributions|
|--|--|--|--|
|Fuqi Xu|EMBL-EBI|TODO|TODO|
|Eva Martin | BSC |TODO|TODO |

## Ingredients:
- OLS Docker image 
- OLS documentation: Build a local version of OLS (with Docker)
- OLS Documentation: Build a local version of OLS(without Docker)
## Intro & Background:
Target audience: 
Bioinformaticians. Background knowledge required for the recipes. (bash, ontology, etc.) (Eva)

Ontology lookup service, OLS, is a repository for biomedical ontologies It serves as a single point of access to query, browser and navigates different ontologies. OLS supports the Open Biological and Biomedical Ontology (OBO) Foundry guidelines and connected with other ontology services. It provides both web interface and API to search and browser ontologies. TODO: add reference and links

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

Ontologies in both `.obo` and `.owl` formats can be loaded to OLS by adding ontology metadata to the configuration file `ols-config.yaml`. 

(TODO: how to get config from obo foundry. Can't load)
For public ontologies, the ontology can be added either by adding the ontology URL to the ontology, TODO (TEST e.g. `ontology_purl: http://purl.obolibrary.org/obo/duo.owl` Or manually adding all mandatory metadata to the configuration file (see `ols-config.yaml` for an example). TODO: how to generate ) The EBI OLS includes all ontologies in the OBO foundry, as well as other ontologies. For those included in the public OLS, the ontology metadata can be directly downloaded. 

```sh
# e.g. Download ontology metadata of EFO and AERO from the public OLS.
wget -O ols-config.yaml https://www.ebi.ac.uk/ols/api/ols-config\?ids\=aero,efo
```
To add a local ontology to the service, first copy the ontology file to the current directory, the `ontology_purl: file:///opt/ols/<filename>.owl`

(TODO might not be necessary)
The mandatory ontology metadata includes id, uri, ontology_purl. Other fields, for example, title, preferredPrefix, definition_property, synonym_property, hierarchical_property, reasoner, oboSlims are also re

TODO: add reference
|Fields|Description|
|--|--|
|id|Short unique id for the ontology|
|uri|The ontology URL|
|ontology_purl|URL to get the ontology from|

Below is an example configuration loading EFO into OLS

```
## EFO
# * are required fields

id: efo // short unique id for the ontology *
preferredPrefix: EFO // preferred display name for the ontology
title: Experimental Factor Ontology // Short title of the ontology
uri: http://www.ebi.ac.uk/efo // The ontology URI * description: "The Experimental Factor Ontology (EFO) provides a…​" // Full ontology description
ontology_purl: http://www.ebi.ac.uk/efo/efo.owl // URL to get the ontology from *
homepage: http://www.ebi.ac.uk/efo // homepage of the ontology
mailing_list: efo-users@lists.sourceforge.net // assocaited mailing list
definition_property: // predicates that are used for term definitions
 — http://www.ebi.ac.uk/efo/definition
synonym_property: // prediates used for synonyms
 — http://www.ebi.ac.uk/efo/alternative_term
hierarchical_property: // predicates that are hierarchical (like part of) will be included in default tree view
 — http://purl.obolibrary.org/obo/BFO_0000050
 — http://purl.obolibrary.org/obo/RO_0002202
hidden_property: // any predicates that should be ignored when indexing
 — http://www.ebi.ac.uk/efo/has_flag
base_uri: // base URIs for local terms
 — http://www.ebi.ac.uk/efo/EFO_
reasoner: OWL2 // can be one of OWL2, EL, NONE - deafult is EL
oboSlims: false // contains OBO style slim annotations
```
4. Rebuild the container to update the data
```sh
sudo docker build -t ols .
```

## Troubleshooting
Building process runs out of memory wit the following message:
Exception in thread "cluster-2-127.0.0.1:27017" java.lang.OutOfMemoryError: Java heap space
    This issue can be solved by increasing the maximum heap size used by the Java Virtual Machine. Prior to building the image, inside the Dockerfile, change the parameter “JAVA_OPTS” from:
ENV JAVA_OPTS "-Xmx1g"
to:
ENV JAVA_OPTS "-Xmx2g -Xms
2g"

## Summary (TODO)
The local OLS supports :
- API for retrieving/submitting/updating/querying data.
```sh
#e.g. Retrieving all loaded ontologies
curl -L 'localhost:8080/api/ontologies' -i
```
- Linking to an ontology/ Linking to an ontology term  (TODO not working)
- UI (search/biosolr) (TODO not working)
- Checking for updates in other ontologies (TODO how to test)

Maintenance
Step5: Sustainability of local service.  importing ontology to a service when it is running.(without re-running the docker). (Eva, Fuqi).
