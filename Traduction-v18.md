# Traduction du manuel de PostgreSQL 18

La traduction actuelle est sur BETA1. Merci de ne pas ajouter toute modification de la documentation officielle survenue après le tag REL_18_BETA1.

## Comment aider

* Choisir un fichier à traduire
* Mettre son nom ou son pseudo dans la colonne Traducteur correspondant au fichier choisi
* Récupérer le fichier sur le GIT (ou me le demander par mail)
* Traduire les passages en anglais (le diff est disponible sous la forme d'un patch que j'enverrais à qui le demande)
* Me renvoyer le fichier résultat, soit le fichier complet soit un patch soit une PR GitHub.

_Mon adresse mail : guillaume@lelarge.info._

## Tableau des fichiers à mettre à jour

Cette année, pas de lien vers github pour chaque fichier. Je peux fournir un fichier patch contenant le diff entre l'ancienne et la nouvelle version. Ne pas hésiter à me le demander par mail.

Le commit du merge de la beta 1 est disponible sur https://github.com/gleu/pgdocs_fr/commit/92ee614.

| Fichier                                     | Nb lignes à traduire | Traducteur     |
|---------------------------------------------|----------------------|----------------|
| postgresql/acronyms.xml                     | 44                   | Matt Cornillon |
| postgresql/amcheck.xml                      | 21                   | gleu           |
| postgresql/auto-explain.xml                 | 8                    | Matt Cornillon |
| postgresql/backup-manifest.xml              | 3                    | gleu           |
| postgresql/biblio.xml                       | 41                   |                |
| postgresql/bloom.xml                        | 24                   | gleu           |
| postgresql/btree-gist.xml                   | 7                    | gleu           |
| postgresql/btree.xml                        | 31                   | Matt Cornillon |
| postgresql/catalogs.xml                     | 89                   |                |
| postgresql/charset.xml                      | 38                   |                |
| postgresql/client-auth.xml                  | 291                  |                |
| postgresql/config.xml                       | 1582                 |                |
| postgresql/contrib-spi.xml                  | 19                   | gleu           |
| postgresql/contrib.xml                      | 2                    | Matt Cornillon |
| postgresql/datatype.xml                     | 22                   | Matt Cornillon |
| postgresql/datetime.xml                     | 39                   |                |
| postgresql/dblink.xml                       | 19                   | gleu           |
| postgresql/ddl.xml                          | 159                  | krysztof       |
| postgresql/dml.xml                          | 36                   | Matt Cornillon |
| postgresql/errcodes-table.xml               | 57                   |                |
| postgresql/event-trigger.xml                | 82                   | Matt Cornillon |
| postgresql/extend.xml                       | 45                   |                |
| postgresql/features-supported.xml           | 6                    | gleu           |
| postgresql/features-unsupported.xml         | 0                    | gleu           |
| postgresql/file-fdw.xml                     | 35                   |                |
| postgresql/filelist.xml                     | 4                    | gleu           |
| postgresql/func.xml                         | 1043                 |                |
| postgresql/gist.xml                         | 80                   |                |
| postgresql/glossary.xml                     | 49                   |                |
| postgresql/high-availability.xml            | 7                    | gleu           |
| postgresql/history.xml                      | 10                   | gleu           |
| postgresql/hstore.xml                       | 0                    | gleu           |
| postgresql/indexam.xml                      | 50                   |                |
| postgresql/indices.xml                      | 59                   |                |
| postgresql/information_schema.xml           | 1                    | gleu           |
| postgresql/installation.xml                 | 131                  |                |
| postgresql/isn.xml                          | 46                   |                |
| postgresql/jit.xml                          | 8                    | gleu           |
| postgresql/keywords-table.xml               | 2187                 |                |
| postgresql/libpq.xml                        | 689                  |                |
| postgresql/lobj.xml                         | 4                    | gleu           |
| postgresql/logical-replication.xml          | 1294                 |                |
| postgresql/ltree.xml                        | 0                    | gleu           |
| postgresql/maintenance.xml                  | 29                   | gleu           |
| postgresql/manage-ag.xml                    | 4                    | gleu           |
| postgresql/monitoring.xml                   | 389                  |                |
| postgresql/mvcc.xml                         | 4                    | gleu           |
| postgresql/oauth-validators.xml             | 417                  |                |
| postgresql/pageinspect.xml                  | 1                    | gleu           |
| postgresql/passwordcheck.xml                | 37                   |                |
| postgresql/perform.xml                      | 183                  |                |
| postgresql/pgbuffercache.xml                | 154                  |                |
| postgresql/pgcrypto.xml                     | 109                  |                |
| postgresql/pglogicalinspect.xml             | 144                  |                |
| postgresql/pgoverexplain.xml                | 187                  |                |
| postgresql/pgstatstatements.xml             | 55                   |                |
| postgresql/planstats.xml                    | 20                   | gleu           |
| postgresql/plpgsql.xml                      | 55                   |                |
| postgresql/pltcl.xml                        | 12                   | gleu           |
| postgresql/postgres-fdw.xml                 | 190                  |                |
| postgresql/postgres.xml                     | 1                    | gleu           |
| postgresql/problems.xml                     | 1                    | gleu           |
| postgresql/protocol.xml                     | 288                  |                |
| postgresql/query.xml                        | 1                    | gleu           |
| postgresql/ref/alter_database.xml           | 2                    | gleu           |
| postgresql/ref/alter_default_privileges.xml | 18                   | Matt Cornillon |
| postgresql/ref/alter_foreign_table.xml      | 3                    | gleu           |
| postgresql/ref/alter_opfamily.xml           | 0                    | gleu           |
| postgresql/ref/alter_publication.xml        | 15                   | gleu           |
| postgresql/ref/alter_sequence.xml           | 32                   |                |
| postgresql/ref/alter_subscription.xml       | 30                   |                |
| postgresql/ref/alter_tablespace.xml         | 1                    | gleu           |
| postgresql/ref/alter_table.xml              | 113                  | Matt Cornillon |
| postgresql/ref/analyze.xml                  | 24                   | gleu           |
| postgresql/ref/checkpoint.xml               | 2                    | Matt Cornillon |
| postgresql/ref/cluster.xml                  | 2                    | gleu           |
| postgresql/ref/copy.xml                     | 73                   |                |
| postgresql/ref/create_collation.xml         | 2                    | gleu           |
| postgresql/ref/create_database.xml          | 6                    | gleu           |
| postgresql/ref/create_extension.xml         | 5                    | gleu           |
| postgresql/ref/create_foreign_table.xml     | 133                  |                |
| postgresql/ref/create_index.xml             | 16                   | gleu           |
| postgresql/ref/create_opclass.xml           | 0                    | gleu           |
| postgresql/ref/create_publication.xml       | 51                   |                |
| postgresql/ref/create_role.xml              | 8                    | gleu           |
| postgresql/ref/create_sequence.xml          | 25                   | gleu           |
| postgresql/ref/create_subscription.xml      | 21                   | gleu           |
| postgresql/ref/create_tablespace.xml        | 2                    | gleu           |
| postgresql/ref/create_table.xml             | 197                  |                |
| postgresql/ref/delete.xml                   | 39                   |                |
| postgresql/ref/drop_owned.xml               | 1                    | gleu           |
| postgresql/ref/explain.xml                  | 10                   | gleu           |
| postgresql/ref/initdb.xml                   | 47                   |                |
| postgresql/ref/insert.xml                   | 53                   |                |
| postgresql/ref/merge.xml                    | 33                   |                |
| postgresql/ref/pg_basebackup.xml            | 1                    | gleu           |
| postgresql/ref/pgbench.xml                  | 4                    | gleu           |
| postgresql/ref/pg_combinebackup.xml         | 31                   |                |
| postgresql/ref/pg_createsubscriber.xml      | 88                   |                |
| postgresql/ref/pg_dumpall.xml               | 205                  |                |
| postgresql/ref/pg_dump.xml                  | 121                  |                |
| postgresql/ref/pg_recvlogical.xml           | 36                   |                |
| postgresql/ref/pg_resetwal.xml              | 19                   | gleu           |
| postgresql/ref/pg_restore.xml               | 147                  |                |
| postgresql/ref/pg_rewind.xml                | 3                    | gleu           |
| postgresql/ref/pgupgrade.xml                | 163                  |                |
| postgresql/ref/pg_verifybackup.xml          | 45                   |                |
| postgresql/ref/prepare.xml                  | 1                    | gleu           |
| postgresql/ref/psql-ref.xml                 | 494                  |                |
| postgresql/ref/reindex.xml                  | 5                    | gleu           |
| postgresql/ref/set.xml                      | 1                    | gleu           |
| postgresql/ref/update.xml                   | 34                   |                |
| postgresql/ref/vacuumdb.xml                 | 16                   | gleu           |
| postgresql/ref/vacuum.xml                   | 14                   | gleu           |
| postgresql/regress.xml                      | 21                   | gleu           |
| postgresql/release-18.xml                   | 3543                 |                |
| postgresql/release.xml                      | 1                    | gleu           |
| postgresql/rules.xml                        | 38                   |                |
| postgresql/runtime.xml                      | 44                   |                |
| postgresql/sepgsql.xml                      | 15                   | gleu           |
| postgresql/spi.xml                          | 9                    | gleu           |
| postgresql/start.xml                        | 3                    | gleu           |
| postgresql/system-views.xml                 | 456                  |                |
| postgresql/tableam.xml                      | 47                   |                |
| postgresql/targets-meson.xml                | 31                   |                |
| postgresql/textsearch.xml                   | 1                    | gleu           |
| postgresql/trigger.xml                      | 11                   | gleu           |
| postgresql/user-manag.xml                   | 192                  |                |
| postgresql/version.xml                      | 2                    | gleu           |
| postgresql/wait_event_types.xml             | 322                  |                |
| postgresql/wal.xml                          | 16                   | gleu           |
| postgresql/xfunc.xml                        | 341                  |                |
| postgresql/xindex.xml                       | 20                   | gleu           |

## Tableau des fichiers déjà traités

| Fichier                                      | Nb lignes à traduire | Traducteur    |
|:---------------------------------------------|---------------------:|:--------------|
