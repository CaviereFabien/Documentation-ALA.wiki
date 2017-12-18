L'indexation des noms a lieu pendant la phase de "traitement" de l'ingestion. Si une liste de contrôle personnalisée/nationale est requise, un nouvel index de nom peut être créé.

## Playbook nameindexer-standalone.yml

En supposant qu'une instance du portail ALA soit en cours d'exécution, que vous ayez besoin d'utiliser votre propre index de noms ou de mettre à jour l'index de noms existant, vous voulez l'exécuter séparément afin de ne pas interrompre le service en cours.

Donc, comme pour le tutoriel de construction d'un index de nom personnalisé, nous partons d'une machine Ubuntu vagrant vanilla (= sans options ; par défaut).

    $ cd ala-install/vagrant/ubuntu
    $ vagrant status

À ce stade, si vous avez une machine vagrant en cours d'exécution, pensez à la détruire et à en démarrer une nouvelle.

    $ vagrant destroy
    $ vagrant up

Assurez-vous que la machine virtuelle est opérationnelle et que vous pouvez vous connecter:

    $ vagrant ssh

Maintenant, exécutez le playbook pour créer l'instance qui construitra nameindexes:

    $ cd ../../ansible
    $ ansible-playbook -i inventories/vagrant nameindexer-standalone.yml --private-key ~/.vagrant.d/insecure_private_key -u root

Où les sources de noms sont stockées:

    $ cd /data/lucene/sources

Allez voir le dossier cible avant de procéder à l'indexation des noms:

    $ ls /data/lucene

Il devrait n'y avoir seulement que des 'sources' en tant que répertoire.

Maintenant, pour créer un index de nom:

    $ sudo nameindexer -dwca /data/lucene/sources/dwca-col-mammals

(A partir du 23 juillet 2014, le propriétaire par défaut de /data est root, vous avez donc besoin de la commande `sudo` pour exécuter nameindexer.)

Notez que le 'dwca-col-mammals' est un répertoire extrait de dwca-col-mammals.zip. Si vous travaillez sur votre propre liste de contrôle au format DwC-A, assurez-vous de l'extraire avant de déclencher le nameindexer. Utiliser la commande `$ nameindexer -help` pour plus d'informations.

Tester la recherche pour voir si l'index de noms a été construit avec succès:

    $ sudo nameindexer -testSearch "Macropus rufus"

Vous devriez voir:

    Search for name
    ID: 6863103
    GUID: urn:lsid:catalogueoflife.org:taxon:d9f7aefa-29c1-102b-9a4a-00304854f820:col20120124
    Classification: "(Desmarest, 1822)",Animalia,Chordata,Mammalia,Diprotodontia,Macropodidae,Macropus
    Scientific name: Macropus rufus
    Authorship: (Desmarest, 1822)
    Rank: SPECIES
    Synonym: null
    Match type: exactMatch

Cela signifie que vous avez un index valide.

Après avoir exécuté la commande ci-dessus, `$ ls/data/lucene`, vous verrez deux nouveaux répertoires:

    namematching
    nmload-tmp

Pour utiliser le nouveau index de noms, vous pouvez compresser ces deux répertoires puis décompresser et remplacer le même sur votre site de production. L'étape suivante consisterait à mettre à jour l'index d'occurrence Solr pour utiliser ce nouvel index de noms.

Si il n'y a seulement que quelques jeux de données avec un nombre plutôt petit (<~ 5m) d'enregistrement, vous devez simplement exécuter :

    biocache> index -dr [druid]

Sinon si c'est plus que cela, vous devriez faire:

    biocache> bulk-processor

## Formats de liste de contrôle pris en charge

@Todo: Texte à ajouter (avec images)

## A propos des homonymes

L'indexation des noms recherche par défaut `/data/lucene/sources/IRMNG_DWC_HOMONYMS` pour analyser les homonymes. Si vous avez d'autres homonymes à détecter, exécutez `nameindexer` avec le drapeau `-irmng` et pointez vers votre propre homonyme DwC-A.

Pour éviter une erreur évidente d'indexation d'homonyme, vous pouvez fournir des indicateurs de taxonomie dans le Collectory-hub lorsque vous modifiez les métadonnées des ressources de données en fournissant un indicateur de taxinomie. L'URL serait `/collectory/dataResource/edit/[druid]?page=%2Fshared%2FeditTaxonomyHints`. (Remplacez [druid] par le vôtre.)