# Traduction du manuel de PostgreSQL 13

La traduction actuelle est sur la beta 2. Merci de ne pas ajouter toute modification de la documentation officielle survenue après le tag REL_13_BETA2.

## Comment aider

* Choisir un fichier à traduire
* Mettre son nom ou son pseudo dans la colonne Traducteur correspondant au fichier choisi
* Récupérer le fichier sur le GIT (ou me le demander par mail)
* Traduire les passages en anglais (le diff est disponible sous la forme d'un patch que j'enverrais à qui le demande)
* Me renvoyer le fichier résultat, soit le fichier complet soit un patch soit une PR GitHub.

_Mon adresse mail : guillaume@lelarge.info._

## Tableau des fichiers à mettre à jour

Cette année, pas de lien vers github pour chaque fichier. Je peux fournir un fichier patch contenant le diff entre l'ancienne et la nouvelle version. Ne pas hésiter à me le demander par mail.

Le commit du merge de la beta 1 est disponible sur https://github.com/gleu/pgdocs_fr/commit/4906e30e, et celui de la beta 2 est disponible sur https://github.com/gleu/pgdocs_fr/commit/5e195698

| Fichier                         | Nb lignes à traduire | Traducteur     |
|:--------------------------------|:---------------------|:---------------|
| charset.xml                     | 992                  |                |
| color.xml                       | NOUVEAU              |                |
| config.xml                      | 482                  |                |
| datetime.xml                    | 224                  |                |
| func.xml                        | COMPLET              | gleu           |
| fuzzystrmatch.xml               | 6                    | Stéphane Lorek |
| geqo.xml                        | 11                   | frost242       |
| gin.xml                         | 25                   |                |
| gist.xml                        | 160                  |                |
| glossary.xml                    | NOUVEAU              | frost242       |
| intarray.xml                    | 339                  | Stéphane Lorek |
| libpq.xml                       | 228                  |                |
| lobj.xml                        | 76                   |                |
| ltree.xml                       | 230                  |                |
| maintenance.xml                 | 27                   |                |
| mvcc.xml                        | 39                   |                |
| pageinspect.xml                 | 103                  |                |
| perform.xml                     | 50                   |                |
| pgstatstatements.xml            | 255                  |                |
| plperl.xml                      | 40                   |                |
| plpgsql.xml                     | 32                   |                |
| postgres-fdw.xml                | 42                   |                |
| protocol.xml                    | 35                   |                |
| ref/alter_table.xml             | 54                   |                |
| ref/alter_type.xml              | 126                  |                |
| ref/create_database.xml         | 22                   |                |
| ref/create_publication.xml      | 34                   |                |
| ref/create_table.xml            | 51                   |                |
| ref/drop_database.xml           | 33                   |                |
| ref/insert.xml                  | 20                   |                |
| ref/listen.xml                  | 23                   |                |
| ref/pg_dump.xml                 | 30                   |                |
| ref/pg_rewind.xml               | 111                  |                |
| ref/pg_basebackup.xml           | 95                   | krysztophe     |
| ref/pgbench.xml                 | 694                  |                |
| ref/psql-ref.xml                | 204                  |                |
| ref/reindexdb.xml               | 23                   |                |
| ref/vacuum.xml                  | 54                   |                |
| runtime.xml                     | 62                   |                |
| seg.xml                         | 80                   |                |
| spgist.xml                      | 42                   |                |
| spi.xml                         | 21                   |                |
| syntax.xml                      | 48                   |                |
| tablefunc.xml                   | 93                   |                |
| textsearch.xml                  | 20                   |                |
| trigger.xml                     | 25                   |                |
| xfunc.xml                       | 59                   |                |
| xml2.xml                        | 112                  |                |


## Tableau des fichiers déjà traités

| Fichier                         | Nb lignes à traduire | Traducteur     |
|:--------------------------------|:---------------------|:---------------|
| amcheck.xml                     | 21                   | Stéphane Lorek |
| auto-explain.xml                | 20                   | Stéphane Lorek |
| backup-manifest.xml             | NOUVEAU              | Stéphane Lorek |
| btree-gin.xml                   | 6                    | pgstef         |
| btree-gist.xml                  | 6                    | pgstef         |
| high-availability.xml           | 13                   | pgstef         |
| hstore.xml                      | 245                  | krysztophe     |
| catalogs.xml                    | ?                    | gleu           |
| information_schema.xml          | ?                    | gleu           |
| monitoring.xml                  | ?                    | gleu           |
| btree.xml                       | 510                  | Stéphane Lorek |
| citext.xml                      | 14                   | gleu           |
| contrib.xml                     | 10                   | gleu           |
| ddl.xml                         | 13                   | gleu           |
| docguide.xml                    | 7                    | gleu           |
| earthdistance.xml               | 6                    | gleu           |
| tsm-system-rows.xml             | 6                    | gleu           |
| tsm-system-time.xml             | 6                    | gleu           |
| unaccent.xml                    | 6                    | gleu           |
| uuid-ossp.xml                   | 9                    | gleu           |
| vacuumlo.xml                    | 7                    | gleu           |
| pgtrgm.xml                      | 153                  | krysztophe     |
| cube.xml                        | 83                   | Stéphane Lorek |
| datatype.xml                    | 92                   | Stéphane Lorek |
| dict-int.xml                    | 16                   | Stéphane Lorek |
| ref/pg_verifybackup.xml         | NOUVEAU              | krysztophe     |
| extend.xml                      | 213                  | Stéphane Lorek |
| installation.xml                | 625                  | krysztophe     |
| biblio.xml                      | 58                   | gleu           |
| brin.xml                        | 32                   | gleu           |
| btree.xml                       | 72                   | gleu           |
| datatype.xml                    | 6                    | gleu           |
| indices.xml                     | 3                    | gleu           |
| isn.xml                         | 6                    | gleu           |
| json.xml                        | 15                   | gleu           |
| lo.xml                          | 6                    | gleu           |
| logical-replication.xml         | 17                   | gleu           |
| manage-ag.xml                   | 3                    | gleu           |
| monitoring.xml                  | 10                   | gleu           |
| oid2name.xml                    | 7                    | gleu           |
| pgcrypto.xml                    | 8                    | gleu           |
| plpython.xml                    | 3                    | gleu           |
| ref/alter_collation.xml         | 11                   | gleu           |
| ref/alter_function.xml          | 6                    | gleu           |
| ref/alter_index.xml             | 6                    | gleu           |
| ref/alter_materialized_view.xml | 4                    | gleu           |
| ref/alter_opfamily.xml          | 1                    | gleu           |
| ref/alter_statistics.xml        | 16                   | gleu           |
| ref/alter_tablespace.xml        | 6                    | gleu           |
| ref/alter_trigger.xml           | 4                    | gleu           |
| ref/alter_view.xml              | 18                   | gleu           |
| ref/create_conversion.xml       | 7                    | gleu           |
| ref/create_extension.xml        | 18                   | gleu           |
| ref/create_opclass.xml          | 12                   | gleu           |
| ref/create_tablespace.xml       | 14                   | gleu           |
| ref/dropdb.xml                  | 12                   | gleu           |
| ref/explain.xml                 | 13                   | gleu           |
| ref/notify.xml                  | 2                    | gleu           |
| ref/pg_waldump.xml              | 12                   | gleu           |
| ref/pgupgrade.xml               | 12                   | gleu           |
| ref/reindex.xml                 | 6                    | gleu           |
| ref/select.xml                  | 4                    | gleu           |
| ref/update.xml                  | 4                    | gleu           |
| ref/vacuumdb.xml                | 18                   | gleu           |
| ref/values.xml                  | 4                    | gleu           |
| sepgsql.xml                     | 3                    | gleu           |
| tcn.xml                         | 6                    | gleu           |
| xindex.xml                      | 7                    | gleu           |
| xoper.xml                       | 12                   | gleu           |
