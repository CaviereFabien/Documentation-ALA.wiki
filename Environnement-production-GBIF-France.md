## Introduction

The Atlas of Living France portal (ALF portal) can be found here : http://portail.gbif.fr/

The Atlas of Living France was launch officially on May, the 28th 2016 and was etablish to answers the consultation needs about data from GBIF French data holders. 3 sections are available on it : collections/dataset , occurence search and spatial portal. The spatial portal was launch on June, the 10th 2016 and is the second build on an ALA environment, after the Australian one. 

The spatial portal official introduction can be found here : [Le portail national du GBIF France](http://formation.gbif.fr/main/document/showinframes.php?cidReq=10ANSDUGBIFFRANCE10JUIN2016&id_session=0&gidReq=0&gradebook=0&origin=&id=8) (French video)

One person, Marie-Elise Lecoq, was in charge of the portal development for 2015-2016. Fabien Caviere was occasionnaly helping on the portal (mostly for the translation) since February 2016. Almost 50% time of the GBIF dev team was on the portal development.

## Architecture

The portal is hosting on the France-Grilles servers ; France-Grilles is a part of the [EGI network](www.egi.eu).
The portal architecture is divise between several Virtual Machine (see diagram) : this was made this way because of the SOLR and Cassandra setup and requirements. 

Since we are an country with an UTF8 language, a certain amont on change is necessary on the code to adapt the French language specification for the portal. See the [GBIF France github](https://github.com/gbiffrance) for more informations about that.

## Diagram

This is current production environment of GBIF France for the occurrence research engine (generic-hub) and metadata portal (collectory) architecture. 

![GBIF France architecture](https://github.com/gbiffrance/documentation/blob/master/screenshot/GBIF_France_architecture.PNG)

Because of a incoming migration on France-Grilles servers, the VMs name will change but the global architecture will remains the same.

## Mains local points to this portal

The portal will soon ingest Benin:
- all Beninese data (datasets, data providers and institutions) will be inserted in the French portal
- Data will be available with the Beninese style on the french portal
- the portal will have a display to display [French data](https://github.com/gbiffrance/gbiffrance-layout) and Beninese data

## Stats

@Todo : stats to add (data estimation ; what about in 5 years)