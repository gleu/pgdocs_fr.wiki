# Traduction du manuel de PostgreSQL 14

La traduction actuelle est sur la beta 1. Merci de ne pas ajouter toute modification de la documentation officielle survenue après le tag REL_14_BETA1.

## Comment aider

* Choisir un fichier à traduire
* Mettre son nom ou son pseudo dans la colonne Traducteur correspondant au fichier choisi
* Récupérer le fichier sur le GIT (ou me le demander par mail)
* Traduire les passages en anglais (le diff est disponible sous la forme d'un patch que j'enverrais à qui le demande)
* Me renvoyer le fichier résultat, soit le fichier complet soit un patch soit une PR GitHub.

_Mon adresse mail : guillaume@lelarge.info._

## Tableau des fichiers à mettre à jour

Cette année, pas de lien vers github pour chaque fichier. Je peux fournir un fichier patch contenant le diff entre l'ancienne et la nouvelle version. Ne pas hésiter à me le demander par mail.

Le commit du merge de la beta 1 est disponible sur https://github.com/gleu/pgdocs_fr/commit/c51772abc3e4a7b070885a201d1eb6243b987eae.

| Fichier                             | Nb lignes à traduire | Traducteur |
|:------------------------------------|---------------------:|:-----------|
| amcheck.xml                         |                  199 |  slor          |
| appendix-obsolete-default-roles.xml |                   23 |  slor          |
| arch-dev.xml                        |                   26 |  slor          |
| backup.xml                          |                    9 | gleu       |
| bki.xml                             |                   28 |  slor          |
| brin.xml                            |                  718 |  slor          |
| btree.xml                           |                  117 |            |
| catalogs.xml                        |                  562 |            |
| client-auth.xml                     |                   32 |            |
| config.xml                          |                  668 |            |
| datatype.xml                        |                  137 |            |
| ddl.xml                             |                   10 | gleu       |
| ecpg.xml                            |                  252 |            |
| extend.xml                          |                   44 |            |
| fdwhandler.xml                      |                  263 |            |
| func.xml                            |                 1449 |            |
| gist.xml                            |                  106 |            |
| glossary.xml                        |                   13 |            |
| high-availability.xml               |                   64 | pgstef     |
| hstore.xml                          |                   42 |            |
| indexam.xml                         |                   55 |            |
| indices.xml                         |                   46 |            |
| information_schema.xml              |                  443 |            |
| installation.xml                    |                   35 |            |
| install-binaries.xml                |                   25 |            |
| install-windows.xml                 |                   28 |            |
| json.xml                            |                   99 |            |
| keywords.xml                        |                   13 |            |
| libpq.xml                           |                  699 |            |
| logicaldecoding.xml                 |                  509 |            |
| logical-replication.xml             |                   30 |            |
| maintenance.xml                     |                    6 | gleu       |
| monitoring.xml                      |                  609 |            |
| oldsnapshot.xml                     |                   34 |            |
| pageinspect.xml                     |                   91 |            |
| parallel.xml                        |                   19 |            |
| perform.xml                         |                    7 | gleu       |
| pgstatstatements.xml                |                   94 |            |
| pgsurgery.xml                       |                  108 |            |
| plpgsql.xml                         |                  144 |            |
| postgres-fdw.xml                    |                  233 |            |
| protocol.xml                        |                  408 |            |
| queries.xml                         |                  240 |            |
| query.xml                           |                   24 |            |
| rangetypes.xml                      |                   82 |            |
| ref/alter_collation.xml             |                   17 |            |
| ref/alter_subscription.xml          |                   34 |            |
| ref/alter_table.xml                 |                   53 |            |
| ref/alter_type.xml                  |                    8 |            |
| ref/analyze.xml                     |                   37 |            |
| ref/cluster.xml                     |                   20 |            |
| ref/comment.xml                     |                    3 |            |
| ref/copy.xml                        |                    6 |            |
| ref/create_conversion.xml           |                    8 |            |
| ref/create_function.xml             |                  112 |            |
| ref/create_index.xml                |                   47 |            |
| ref/create_materialized_view.xml    |                    6 |            |
| ref/create_operator.xml             |                    3 |            |
| ref/create_procedure.xml            |                   54 |            |
| ref/create_statistics.xml           |                  108 |            |
| ref/create_subscription.xml         |                   34 |            |
| ref/create_table_as.xml             |                    5 |            |
| ref/create_table.xml                |                   42 |            |
| ref/create_trigger.xml              |                   53 |            |
| ref/create_type.xml                 |                   81 |            |
| ref/declare.xml                     |                   25 |            |
| ref/drop_subscription.xml           |                    4 |            |
| ref/explain.xml                     |                    3 |            |
| ref/grant.xml                       |                    9 |            |
| ref/initdb.xml                      |                   15 |            |
| ref/pg_amcheck.xml                  |                  627 |            |
| ref/pgbench.xml                     |                   90 |            |
| ref/pg_dumpall.xml                  |                    4 |            |
| ref/pg_dump.xml                     |                   60 |            |
| ref/pg_restore.xml                  |                    9 |            |
| ref/psql-ref.xml                    |                  101 |            |
| ref/reindexdb.xml                   |                   10 |            |
| ref/reindex.xml                     |                   71 |            |
| ref/revoke.xml                      |                    1 |            |
| ref/security_label.xml              |                    3 |            |
| ref/select_into.xml                 |                    4 |            |
| ref/select.xml                      |                   62 |            |
| ref/truncate.xml                    |                    3 |            |
| ref/vacuumdb.xml                    |                   45 |            |
| ref/vacuum.xml                      |                   24 |            |
| regress.xml                         |                   39 |            |
| rules.xml                           |                    5 |            |
| runtime.xml                         |                   43 |            |
| sources.xml                         |                    8 |            |
| spgist.xml                          |                   68 |            |
| spi.xml                             |                  604 |            |
| storage.xml                         |                    6 |            |
| test-decoding.xml                   |                   22 |            |
| typeconv.xml                        |                   48 |            |
| uuid-ossp.xml                       |                    3 |            |
| wal.xml                             |                   96 |            |
| xfunc.xml                           |                   59 |            |
| xindex.xml                          |                    7 |            |

## Tableau des fichiers déjà traités

| Fichier                             | Nb lignes à traduire | Traducteur |
|:------------------------------------|---------------------:|:-----------|
| contrib.xml                         |                    3 | gleu       |
| gin.xml                             |                    4 | gleu       |
| lobj.xml                            |                    4 | gleu       |
| pgtrgm.xml                          |                    4 | gleu       |
| plhandler.xml                       |                    4 | gleu       |
| ref/alter_extension.xml             |                    3 | gleu       |
