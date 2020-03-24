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
### Target audience: 
Bioinformaticians. Background knowledge required for the recipes. (bash, ontology, etc.) (Eva) 

This recipe is intended for users with, at least, basic command line and docker knowledge that allow them to download and install packages, as well as build and run docker images.

### Introduction
[Ontology lookup service](https://www.ebi.ac.uk/ols/index), OLS, is a repository for biomedical ontologies. It serves as a single point of access to query, browser and navigates different ontologies. OLS supports the [Open Biological and Biomedical Ontology (OBO) Foundry](http://www.obofoundry.org/) guidelines and connected with other ontology services. It provides both web interface and API to search and browser ontologies. TODO: add reference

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


3. Loading ontologies into OLS 

Ontology can be added either by adding the URL to the ontology or loading from disk. Both OBO (DOI:10.25504/FAIRsharing.aa0eat) and [OWL](https://www.w3.org/TR/owl-overview/) ( DOI:10.25504/FAIRsharing.atygwy) formats can be loaded to OLS by adding ontology metadata to the configuration file `ols-config.yaml`. 

3.1. OLS configuration file 

An example configuration file to load OEF ontology into OLS is shown below (from https://www.ebi.ac.uk/ols/docs/installation-guide): 

```
## EFO
# * are required fields

id: efo // short unique id for the ontology *
preferredPrefix: EFO // preferred display name for the ontology
title: Experimental Factor Ontology // Short title of the ontology
uri: http://www.ebi.ac.uk/efo // The ontology URI * description: "The Experimental Factor Ontology (EFO) provides a…​" // Full ontology description
ontology_purl: http://www.ebi.ac.uk/efo/efo.owl // URL to get the ontology from *
homepage: http://www.ebi.ac.uk/efo // homepage of the ontology
mailing_list: efo-users@lists.sourceforge.net // associated mailing list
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
(TODO might not be necessary)
The mandatory ontology metadata includes id, uri, ontology_purl. Other fields, for example, title, preferredPrefix, definition_property, synonym_property, hierarchical_property, reasoner, oboSlims are also re

The required fields are:
|Fields|Description|
|--|--|
|id|Short unique id for the ontology|
|uri|The ontology URL|
|ontology_purl|URL to get the ontology from|

[TODO Check building with minimal fields]

Configuration files for all the ontologies in the EBI OLS, including all ontologies in the [OBO Foundry](http://www.obofoundry.org/), can be directly downloaded through the EBI OLS API using the URL: 

```sh
https://www.ebi.ac.uk/ols/api/ols-config\?ids\=<ontologies-ids-list>
```

For instance, in order to download ontology metadata of EFO and AERO, we use: 

```sh
# e.g. Download ontology metadata of EFO and AERO from the public OLS.
wget -O ols-config.yaml https://www.ebi.ac.uk/ols/api/ols-config\?ids\=aero,efo
```

3.2 Loading ontologies using PURL. 

To add an ontology from a PURL, specify the PURL must be specified in configuration file as follows: `ontology_purl: <PURL>`. For example: 

```
## EFO

  - id: efo
    preferredPrefix: EFO
    title: Experimental Factor Ontology
    uri: http://www.ebi.ac.uk/efo/efo.owl
    description: "The Experimental Factor Ontology (EFO) provides a systematic description of many experimental variables available in EBI databases, and for projects such as the GWAS catalog"
    homepage: https://www.ebi.ac.uk/efo/
    ontology_purl: http://www.ebi.ac.uk/efo/efo.owl
```
  
3.3 Loading ontologies from disk 

[EVA: using GO as an example because MONDO was too big, taking more than half an hour to build and EFO was already used in the previous example] 

To add a local ontology to the service, first copy the ontology file inside the docker directory. In the configuration file `ontology_purl: file:///opt/ols/<filename>.owl`. 

For example, to load the GO ontology from disk, the ontology file `go.owl` is places inside the OLS directory and the following metadata is added to the configuration file `ols-config.yaml`:
```
ontologies:

## GO
  - id: go
    preferredPrefix: GO
    title: Gene Ontology
    uri: file:///opt/ols/go.owl
    description: "The logical structure describing the full complexity of the biology, comprised of the ‘classes’ for the many different kinds of biological functions, the pathways carrying out different biological programs, and the cellular locations where these occur; and equally important, the different types of specific relationships that indicate how each of these classes is related to other classes"
    homepage: http://geneontology.org/
    ontology_purl: file:///opt/ols/go.owl
```

[TODO: understand difference between ols-config.yaml and obo-config.yaml]
(TODO: how to get config from obo foundry. Can't load)

4. Querying through the API.

## Troubleshooting
1. Building process runs out of memory wit the following message:
Exception in thread "cluster-2-127.0.0.1:27017" java.lang.OutOfMemoryError: Java heap space
    This issue can be solved by increasing the maximum heap size used by the Java Virtual Machine. Prior to building the image, inside the Dockerfile, change the parameter “JAVA_OPTS” from:
ENV JAVA_OPTS "-Xmx1g"
to:
ENV JAVA_OPTS "-Xmx2g -Xms
2g"

2. Image building exits with error: `GC overhead limit exceeded` 

In order to fix, change: 

```
ENV JAVA_OPTS "-Xmx2g -Xms1g"
``` 
for 
```
ENV JAVA_OPTS "-Xmx2g -Xms2g"
```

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

Also, the dockerfile needed some modifications in order to accept more than one ontologies. We should make all he files available. Passible as a Fork of the EBISPOT/OLS-docker repo.

Maintenance
Step5: Sustainability of local service.  importing ontology to a service when it is running.(without re-running the docker). (Eva, Fuqi).
