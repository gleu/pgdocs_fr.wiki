# Traduction du manuel de PostgreSQL 10

## Comment aider

* Choisir un fichier à traduire
* Mettre son nom ou son pseudo dans la colonne Traducteur correspondant au fichier choisi
* Récupérer le fichier sur le GIT (ou me le demander par mail)
* Traduire les passages en anglais (le diff est disponible dans le tableau pour retrouver plus rapidement les parties à traduire)
* Me renvoyer le fichier résultat.

_Mon adresse mail : guillaume@lelarge.info._

## Tableau des fichiers à mettre à jour

Attention, les liens github sont une aide pour savoir ce qu'il faut traduire mais il est important de regarder tout le fichier pour s'assurer qu'aucune partie à traduire n'a été oubliée.

| Fichier | Nb lignes à traduire | Traducteur |
| ------- | -------------------- | ---------- |
| [postgresql/high-availability.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/high-availability.xml) | 124 | superette |
| [postgresql/installation.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/installation.xml) | 273 | superette |
| [postgresql/logical-replication.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/logical-replication.xml) | 490 | superette |
| [postgresql/monitoring.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/monitoring.xml) | 764 | superette |
| [postgresql/ref/psql-ref.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/psql-ref.xml) | 448 | anthony |
| [postgresql/runtime.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/runtime.xml) | 318 | anthony |
| [postgresql/spgist.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/spgist.xml) | 62 | anthony |
| [postgresql/spi.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/spi.xml) | 520 | anthony |

## Tableau des fichiers déjà traités

| Fichier | Nb lignes à traduire | Traducteur |
| ------- | -------------------- | ---------- |
| [postgresql/catalogs.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/catalogs.xml) | 1109 | gleu |
| [postgresql/acronyms.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/acronyms.xml) | 10 | rjuju |
| [postgresql/advanced.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/advanced.xml) | 25 | rjuju |
| [postgresql/amcheck.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/amcheck.xml) | 274 | rjuju |
| [postgresql/backup.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/backup.xml) | 80 | rjuju |
| [postgresql/brin.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/brin.xml) | 28 | rjuju |
| [postgresql/extend.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/extend.xml) | 64 | rjuju |
| [postgresql/fdwhandler.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/fdwhandler.xml) | 14 | rjuju |
| [postgresql/file-fdw.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/file-fdw.xml) | 55 | rjuju |
| [postgresql/gin.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/gin.xml) | 354 | rjuju |
| [postgresql/indexam.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/indexam.xml) | 90 | rjuju |
| [postgresql/mvcc.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/mvcc.xml) | 10 | rjuju |
| [postgresql/pageinspect.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/pageinspect.xml) | 266 | rjuju |
| [postgresql/parallel.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/parallel.xml) | 93 | rjuju |
| [postgresql/pgbuffercache.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/pgbuffercache.xml) | 5 | rjuju |
| [postgresql/pgfreespacemap.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/pgfreespacemap.xml) | 5 | rjuju |
| [postgresql/pgrowlocks.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/pgrowlocks.xml) | 6 | rjuju |
| [postgresql/pgstatstatements.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/pgstatstatements.xml) | 43 | rjuju |
| [postgresql/pgstattuple.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/pgstattuple.xml) | 108 | rjuju |
| [postgresql/pgvisibility.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/pgvisibility.xml) | 5 | rjuju |
| [postgresql/postgres-fdw.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/postgres-fdw.xml) | 41 | rjuju |
| [postgresql/queries.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/queries.xml) | 10 | rjuju |
| [postgresql/recovery-config.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/recovery-config.xml) | 20 | rjuju |
| [postgresql/ref/alter_collation.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/alter_collation.xml) | 56 | rjuju |
| [postgresql/ref/alter_default_privileges.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/alter_default_privileges.xml) | 14 | rjuju |
| [postgresql/ref/alter_function.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/alter_function.xml) | 24 | rjuju |
| [postgresql/ref/alter_opfamily.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/alter_opfamily.xml) | 8 | rjuju |
| [postgresql/ref/alter_policy.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/alter_policy.xml) | 7 | rjuju |
| [postgresql/ref/alter_publication.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/alter_publication.xml) | 153 | rjuju |
| [postgresql/ref/alter_sequence.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/alter_sequence.xml) | 61 | rjuju |
| [postgresql/ref/analyze.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/analyze.xml) | 7 | rjuju |
| [postgresql/ref/comment.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/comment.xml) | 8 | rjuju |
| [postgresql/ref/alter_statistics.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/alter_statistics.xml) | 118 | rjuju |
| [postgresql/ref/alter_subscription.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/alter_subscription.xml) | 217 | rjuju |
| [postgresql/ref/copy.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/copy.xml) | 17 | rjuju |
| [postgresql/ref/create_cast.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/create_cast.xml) | 7 | rjuju |
| [postgresql/ref/create_collation.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/create_collation.xml) | 52 | rjuju |
| [postgresql/ref/create_database.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/create_database.xml) | 32 | rjuju |
| [postgresql/ref/create_foreign_table.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/create_foreign_table.xml) | 26 | rjuju |
| [postgresql/ref/create_index.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/create_index.xml) | 33 | rjuju |
| [postgresql/ref/create_language.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/create_language.xml) | 16 | rjuju |
| [postgresql/ref/create_opclass.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/create_opclass.xml) | 5 | rjuju |
| [postgresql/ref/create_policy.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/create_policy.xml) | 38 | rjuju |
| [postgresql/ref/create_publication.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/create_publication.xml) | 216 | rjuju |
| [postgresql/ref/create_role.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/create_role.xml) | 29 | rjuju |
| [postgresql/ref/create_sequence.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/create_sequence.xml) | 35 | rjuju |
| [postgresql/ref/create_server.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/create_server.xml) | 14 | rjuju |
| [postgresql/custom-scan.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/custom-scan.xml) | 13 | rjuju |
| [postgresql/keywords.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/keywords.xml) | 21 | rjuju |
| [postgresql/ref/create_statistics.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/create_statistics.xml) | 184 | rjuju |
| [postgresql/ref/create_subscription.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/create_subscription.xml) | 278 | rjuju |
| [postgresql/ref/create_table.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/create_table.xml) | 317 | rjuju |
| [postgresql/ref/create_transform.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/create_transform.xml) | 12 | rjuju |
| [postgresql/ref/create_trigger.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/create_trigger.xml) | 99 | rjuju |
| [postgresql/ref/create_user_mapping.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/create_user_mapping.xml) | 14 | rjuju |
| [postgresql/ref/create_view.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/create_view.xml) | 7 | rjuju |
| [postgresql/ref/createdb.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/createdb.xml) | 10 | rjuju |
| [postgresql/information_schema.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/information_schema.xml) | 17 | rjuju|
| [postgresql/ref/delete.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/delete.xml) | 3 | rjuju |
| [postgresql/ref/drop_aggregate.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/drop_aggregate.xml) | 11 | rjuju |
| [postgresql/ref/drop_function.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/drop_function.xml) | 41 | rjuju |
| [postgresql/ref/drop_operator.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/drop_operator.xml) | 9 | rjuju |
| [postgresql/ref/createuser.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/createuser.xml) | 23 | rjuju |
| [postgresql/config.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/config.xml) | 521 | rjuju |
| [postgresql/datatype.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/datatype.xml) | 162 | rjuju |
| [postgresql/ecpg.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ecpg.xml) | 36 | rjuju |
| [postgresql/func.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/func.xml) | 1041 | rjuju |
| [postgresql/ref/explain.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/explain.xml) | 16 | rjuju |
| [postgresql/ref/grant.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/grant.xml) | 45 | rjuju |
| [postgresql/ref/initdb.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/initdb.xml) | 23 | rjuju |
| [postgresql/install-windows.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/install-windows.xml) | 139 | rjuju |
| [postgresql/libpq.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/libpq.xml) | 176 | rjuju |
| [postgresql/logicaldecoding.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/logicaldecoding.xml) | 70 | rjuju |
| [postgresql/perform.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/perform.xml) | 234 | rjuju |
| [postgresql/planstats.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/planstats.xml) | 142 | rjuju |
| [postgresql/plpython.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/plpython.xml) | 75 | rjuju |
| [postgresql/pltcl.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/pltcl.xml) | 312 | rjuju |
| [postgresql/ref/alter_table.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/alter_table.xml) | 209 | rjuju |
| [postgresql/ref/alter_type.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/alter_type.xml) | 78 | rjuju |
| [postgresql/ref/pg_recvlogical.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/pg_recvlogical.xml) | 40 | rjuju|
| [postgresql/ref/drop_publication.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/drop_publication.xml) | 108 | rjuju |
| [postgresql/ref/drop_statistics.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/drop_statistics.xml) | 99 | rjuju |
| [postgresql/ref/drop_subscription.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/drop_subscription.xml) | 106 | rjuju |
| [postgresql/ref/insert.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/insert.xml) | 60 | rjuju |
| [postgresql/ref/pg_basebackup.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/pg_basebackup.xml) | 133 | rjuju |
| [postgresql/ref/pg_ctl-ref.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/pg_ctl-ref.xml) | 220 | rjuju |
| [postgresql/ref/pg_dump.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/pg_dump.xml) | 67 | rjuju |
| [postgresql/ref/pg_dumpall.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/pg_dumpall.xml) | 45 | rjuju |
| [postgresql/ref/pg_receivewal.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/pg_receivewal.xml) | 57 | rjuju |
| [postgresql/docguide.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/docguide.xml) | 632 | rjuju |
| [postgresql/ddl.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ddl.xml) | 1094 | rjuju |
| [postgresql/charset.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/charset.xml) | 178 | nah-ko |
| [postgresql/client-auth.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/client-auth.xml) | 120 | nah-ko |
| [postgresql/ref/pg_restore.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/pg_restore.xml) | 36 | anthony |
| [postgresql/ref/pgbench.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/pgbench.xml) | 135 | anthony |
| [postgresql/ref/truncate.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/truncate.xml) | 8 | anthony |
| [postgresql/ref/update.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/update.xml) | 25 | anthony |
| [postgresql/ref/vacuum.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/ref/vacuum.xml) | 5 | anthony |
| [postgresql/regress.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/regress.xml) | 11 | anthony |
| [postgresql/storage.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/storage.xml) | 25 | anthony |
| [postgresql/syntax.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/syntax.xml) | 21 | anthony |
| [postgresql/trigger.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/trigger.xml) | 72 | anthony |
| [postgresql/typeconv.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/typeconv.xml) | 50 | anthony |
| [postgresql/user-manag.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/user-manag.xml) | 36 | anthony |
| [postgresql/wal.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/wal.xml) | 30 | anthony |
| [postgresql/protocol.xml](https://github.com/gleu/pgdocs_fr/commit/4f59562#postgresql/protocol.xml) | 1553 | gleu |
