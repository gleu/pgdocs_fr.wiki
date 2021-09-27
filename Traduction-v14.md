# Traduction du manuel de PostgreSQL 14

La traduction actuelle est sur la RC1. Merci de ne pas ajouter toute modification de la documentation officielle survenue après le tag REL_14_RC1.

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

Le commit du merge de la beta 2 est disponible sur https://github.com/gleu/pgdocs_fr/commit/9bd7d78618113519a65ef864aa9392299bcf505c.

Le commit du merge de la beta 3 est disponible sur https://github.com/gleu/pgdocs_fr/commit/f32abc94e2451d568cb0569a6abe85c0b7305cdc.

Le commit du merge de la RC 1 est disponible sur https://github.com/gleu/pgdocs_fr/commit/5d6b955c06d2beab5cb49f0a8f9f59aff3571336.

| Fichier                          | Nb lignes à traduire | Traducteur        |
|:---------------------------------|---------------------:|:------------------|

## Tableau des fichiers déjà traités

| Fichier                             | Nb lignes à traduire | Traducteur        |
|:------------------------------------|---------------------:|:------------------|
| contrib.xml                         |                    3 | gleu              |
| gin.xml                             |                    4 | gleu              |
| lobj.xml                            |                    4 | gleu              |
| pgtrgm.xml                          |                    4 | gleu              |
| plhandler.xml                       |                    4 | gleu              |
| ref/alter_extension.xml             |                    3 | gleu              |
| maintenance.xml                     |                    6 | gleu              |
| amcheck.xml                         |                  199 | slor              |
| appendix-obsolete-default-roles.xml |                   23 | slor              |
| high-availability.xml               |                   64 | pgstef            |
| arch-dev.xml                        |                   26 | slor              |
| bki.xml                             |                   28 | slor              |
| brin.xml                            |                  718 | slor              |
| xfunc.xml                           |                   59 | Laetitia          |
| ref/pgbench.xml                     |                   90 | krysztophe        |
| install-binaries.xml                |                   25 | krysztophe        |
| backup.xml                          |                    9 | gleu              |
| ddl.xml                             |                   10 | gleu              |
| perform.xml                         |                    7 | gleu              |
| ref/pg_dump.xml                     |                   60 | krysztophe        |
| logicaldecoding.xml                 |                  509 | gleu              |
| btree.xml                           |                  117 | slor              |
| datatype.xml                        |                  137 | slor              |
| install-windows.xml                 |                   28 | krysztophe        |
| ref/alter_collation.xml             |                   17 | krysztophe        |
| ref/revoke.xml                      |                    1 | robinportigliatti |
| monitoring.xml                      |                  609 | slor              |
| spi.xml                             |                  604 | slor              |
| ref/truncate.xml                    |                    3 | robinportigliatti |
| ref/security_label.xml              |                    3 | robinportigliatti |
| ref/explain.xml                     |                    3 | robinportigliatti |
| ref/create_operator.xml             |                    3 | robinportigliatti |
| information_schema.xml              |                  443 | slor              |
| protocol.xml                        |                  408 | slor              |
| ref/alter_subscription.xml          |                   34 | gleu              |
| ref/initdb.xml                      |                   15 | gleu              |
| uuid-ossp.xml                       |                    3 | robinportigliatti |
| ref/select_into.xml                 |                    4 | gleu              |
| ref/drop_subscription.xml           |                    4 | gleu              |
| rules.xml                           |                    5 | gleu              |
| ref/create_table_as.xml             |                    5 | gleu              |
| ref/create_materialized_view.xml    |                    6 | gleu              |
| ref/copy.xml                        |                    6 | gleu              |
| xindex.xml                          |                    7 | gleu              |
| sources.xml                         |                    8 | gleu              |
| ref/create_conversion.xml           |                    8 | gleu              |
| ref/alter_type.xml                  |                    8 | gleu              |
| ref/pg_restore.xml                  |                    9 | gleu              |
| ref/grant.xml                       |                    9 | gleu              |
| ref/reindexdb.xml                   |                   10 | gleu              |
| keywords.xml                        |                   13 | gleu              |
| glossary.xml                        |                   13 | gleu              |
| storage.xml                         |                   16 | gleu              |
| ref/pg_dumpall.xml                  |                   16 | gleu              |
| parallel.xml                        |                   19 | gleu              |
| ref/cluster.xml                     |                   20 | gleu              |
| ref/call.xml                        |                   21 | gleu              |
| test-decoding.xml                   |                   22 | gleu              |
| query.xml                           |                   24 | gleu              |
| logical-replication.xml             |                   30 | gleu              |
| ref/declare.xml                     |                   30 | gleu              |
| client-auth.xml                     |                   32 | gleu              |
| ref/create_subscription.xml         |                   34 | gleu              |
| oldsnapshot.xml                     |                   34 | gleu              |
| installation.xml                    |                   35 | gleu              |
| ref/drop_routine.xml                |                   36 | gleu              |
| ref/analyze.xml                     |                   37 | gleu              |
| regress.xml                         |                   39 | gleu              |
| hstore.xml                          |                   42 | gleu              |
| runtime.xml                         |                   43 | gleu              |
| extend.xml                          |                   44 | gleu              |
| indices.xml                         |                   46 | gleu              |
| ref/create_index.xml                |                   47 | gleu              |
| typeconv.xml                        |                   48 | gleu              |
| ref/create_trigger.xml              |                   53 | gleu              |
| ref/alter_table.xml                 |                   53 | gleu              |
| ref/create_procedure.xml            |                   54 | gleu              |
| indexam.xml                         |                   55 | gleu              |
| ref/create_table.xml                |                   56 | gleu              |
| libpq.xml                           |                  699 | gleu              |
| catalogs.xml                        |                  562 | gleu              |
| spgist.xml                          |                   68 | gleu              |
| ref/vacuum.xml                      |                   64 | gleu              |
| ref/select.xml                      |                   62 | gleu              |
| ref/vacuumdb.xml                    |                   60 | gleu              |
| queries.xml                         |                  240 | gleu              |
| gist.xml                            |                  106 | gleu              |
| ref/psql-ref.xml                    |                  101 | gleu              |
| json.xml                            |                   99 | gleu              |
| wal.xml                             |                   96 | gleu              |
| pgstatstatements.xml                |                   94 | gleu              |
| pageinspect.xml                     |                   91 | gleu              |
| rangetypes.xml                      |                   82 | gleu              |
| ref/create_type.xml                 |                   81 | gleu              |
| ref/drop_procedure.xml              |                   75 | gleu              |
| ref/reindex.xml                     |                   71 | gleu              |
| plpgsql.xml                         |                  144 | gleu              |
| ref/create_function.xml             |                  112 | gleu              |
| fdwhandler.xml                      |                  263 | slor              |
| ecpg.xml                            |                  252 | slor              |
| ref/create_statistics.xml           |                  108 | gleu              |
| pgsurgery.xml                       |                  108 | gleu              |
| ref/comment.xml                     |                    3 | robinportigliatti |
| ref/pg_amcheck.xml                  |                  627 | gleu              |
| postgres-fdw.xml                    |                  233 |  slor             |
| config.xml                          |                  668 | laetitia          |
