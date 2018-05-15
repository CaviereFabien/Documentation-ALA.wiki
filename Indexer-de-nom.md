L'indexation des noms a lieu pendant la phase de "traitement" de l'ingestion. Si une liste de contrôle personnalisée/nationale est requise, un nouvel index de nom peut être créé.

## Playbook nameindexer-standalone.yml

En supposant que vous ayez une instance du portail ALA qui soit en cours d'exécution, lorsque vous ayez besoin d'utiliser votre propre index de noms ou de mettre à jour l'index de noms existant, vous souhaitez l'exécuter séparément afin de ne pas interrompre le service en cours.

Donc, comme dans le tutoriel de construction d'un index de nom personnalisé, nous partons d'une boîte Ubuntu vanilla vagrant.

    $ cd ala-install/vagrant/ubuntu
    $ vagrant status

À ce stade, si vous avez une boîte vagrant en cours d'exécution, pensez à la détruire et à en commencer une nouvelle.

    $ vagrant destroy
    $ vagrant up

Assurez-vous que la boîte virtuelle est opérationnelle et que vous pouvez vous connecter :

    $ vagrant ssh

Maintenant, exécutez le playbook pour créer l'instance qui va construire nameindexes :

    $ cd ../../ansible
    $ ansible-playbook -i inventories/vagrant nameindexer-standalone.yml --private-key ~/.vagrant.d/insecure_private_key -u root

Endroit où les sources de nom sont stockées:

    $ cd /data/lucene/sources

Regardez dans le dossier cible avant d'indexer les noms :

    $ ls /data/lucene

Il ne doit y avoir qu'un seul répertoire 'sources'.

Maintenant, pour créer un index de nom :

    $ sudo nameindexer -dwca /data/lucene/sources/dwca-col-mammals

(As 23 Jul 14, the default owner of /data is root so you need sudo to run nameindexer.)

Notice that here the 'dwca-col-mammals' is a directory extracted from dwca-col-mammals.zip. If you are working on your own checklist in DwC-A format, make sure you extract it before fire the nameindexer. Do `$ nameindexer -help` for more information.

Test search to see if the name index has been built successfully:

    $ sudo nameindexer -testSearch "Macropus rufus"

And you should see:

    Search for name
    ID: 6863103
    GUID: urn:lsid:catalogueoflife.org:taxon:d9f7aefa-29c1-102b-9a4a-00304854f820:col20120124
    Classification: "(Desmarest, 1822)",Animalia,Chordata,Mammalia,Diprotodontia,Macropodidae,Macropus
    Scientific name: Macropus rufus
    Authorship: (Desmarest, 1822)
    Rank: SPECIES
    Synonym: null
    Match type: exactMatch

That means you've got a working index.

After running the command above, `$ ls /data/lucene`, you'll see two new directories:

    namematching
    nmload-tmp

To use the new name index, you can zip these two directories and unzip and replace the same one on your production site. The next step would be to update the occurrence Solr index to use this new name index.

If only a few datasets with a rather small number (< ~5m) of record, you would simply run:

    biocache> index -dr [druid]

But if it's more than that, you should do:

    biocache> bulk-processor

## Supported checklist formats

@Todo : Text to add (mayby images as well)

## About homonyms

The name indexing by default looks for `/data/lucene/sources/IRMNG_DWC_HOMONYMS` to analyse homonyms. If you have alternative homonyms to detect against, run `nameindexer` with `-irmng` flag and point to your own extracted homonym DwC-A.

To avoid obvious homonym indexing error, you can provide taxonomy hints in the Collectory-hub when you edit the metadata of data resources by providing a taxonomy hint. The URL would be `/collectory/dataResource/edit/[druid]?page=%2Fshared%2FeditTaxonomyHints`. (Replace [druid] with your own.)