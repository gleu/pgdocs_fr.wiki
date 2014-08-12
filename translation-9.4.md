# Traduction du manuel de PostgreSQL 9.4

## Comment aider

* Choisir un fichier à traduire
* Mettre son nom ou son pseudo dans la colonne Traducteur correspondant au fichier choisi
* Récupérer le fichier sur le GIT (ou me le demander par mail)
* Traduire les passages en anglais (le diff est disponible dans le tableau pour retrouver plus rapidement les parties à traduire)
* Me renvoyer le fichier résultat.

_Mon adresse mail : guillaume@lelarge.info._

## Tableau des fichiers à mettre à jour

| Fichier | Nb lignes à traduire | Traducteur |
| ------- | -------------------- | ---------- |
| [func.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/func.xml) | 1555 | |
| [logicaldecoding.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/logicaldecoding.xml) | 560 | rjuju |
| [json.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/json.xml) | 533 | |
| [config.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/config.xml) | 514 | |
| [gin.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/gin.xml) | 407 | |
| [xaggr.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/xaggr.xml) | 371 | |
| [ref/pg_recvlogical.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/ref/pg_recvlogical.xml) | 331 | rjuju |
| [ref/create_aggregate.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/ref/create_aggregate.xml) | 323 | |
| [catalogs.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/catalogs.xml) | 247 | |
| [plperl.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/plperl.xml) | 210 | |
| [protocol.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/protocol.xml) | 196 | |
| [ref/create_view.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/ref/create_view.xml) | 186 | |
| [gist.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/gist.xml) | 178 | |
| [ref/select.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/ref/select.xml) | 150 | |
| [plpgsql.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/plpgsql.xml) | 143 | |
| [lobj.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/lobj.xml) | 143 | |
| [pgbench.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/pgbench.xml) | 139 | |
| [ref/alter_system.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/ref/alter_system.xml) | 125 | |
| [monitoring.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/monitoring.xml) | 120 | |
| [recovery-config.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/recovery-config.xml) | 114 | |
| [syntax.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/syntax.xml) | 103 | |
| [bgworker.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/bgworker.xml) | 102 | |
| [high-availability.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/high-availability.xml) | 97 | |
| [installation.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/installation.xml) | 96 | |
| [ref/alter_table.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/ref/alter_table.xml) | 95 | |
| [datatype.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/datatype.xml) | 94 | |
| [pgstatstatements.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/pgstatstatements.xml) | 92 | |
| [client-auth.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/client-auth.xml) | 91 | |
| [spi.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/spi.xml) | 88 | |
| [spgist.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/spgist.xml) | 87 | |
| [ref/pg_basebackup.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/ref/pg_basebackup.xml) | 87 | |
| [ref/alter_tablespace.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/ref/alter_tablespace.xml) | 75 | |
| [test-shm-mq.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/test-shm-mq.xml) | 72 | |
| [pltcl.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/pltcl.xml) | 72 | |
| [runtime.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/runtime.xml) | 71 | |
| [pgprewarm.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/pgprewarm.xml) | 69 | rjuju |
| [queries.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/queries.xml) | 67 | |
| [ref/alter_aggregate.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/ref/alter_aggregate.xml) | 65 | |
| [regress.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/regress.xml) | 62 | |
| [postgres-fdw.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/postgres-fdw.xml) | 62 | |
| [ref/psql-ref.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/ref/psql-ref.xml) | 61 | |
| [ref/drop_aggregate.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/ref/drop_aggregate.xml) | 58 | |
| [perform.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/perform.xml) | 52 | |
| [libpq.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/libpq.xml) | 51 | |
| [pgcrypto.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/pgcrypto.xml) | 48 | |
| [auto-explain.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/auto-explain.xml) | 47 | |
| [pgstattuple.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/pgstattuple.xml) | 44 | |
| [test-decoding.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/test-decoding.xml) | 43 | |
| [rules.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/rules.xml) | 40 | |
| [ref/copy.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/ref/copy.xml) | 39 | |
| [ref/refresh_materialized_view.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/ref/refresh_materialized_view.xml) | 37 | |
| [dfunc.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/dfunc.xml) | 37 | |
| [backup.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/backup.xml) | 36 | |
| [ref/explain.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/ref/explain.xml) | 35 | |
| [uuid-ossp.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/uuid-ossp.xml) | 34 | |
| [ref/create_tablespace.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/ref/create_tablespace.xml) | 34 | |
| [pgupgrade.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/pgupgrade.xml) | 32 | |
| [maintenance.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/maintenance.xml) | 30 | |
| [storage.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/storage.xml) | 29 | |
| [sslinfo.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/sslinfo.xml) | 27 | |
| [indices.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/indices.xml) | 27 | |
| [ref/pg_restore.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/ref/pg_restore.xml) | 26 | |
| [extend.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/extend.xml) | 26 | |
| [ref/create_table.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/ref/create_table.xml) | 25 | |
| [xfunc.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/xfunc.xml) | 24 | |
| [ref/create_trigger.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/ref/create_trigger.xml) | 23 | |
| [ref/pg_receivexlog.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/ref/pg_receivexlog.xml) | 22 | |
| [fdwhandler.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/fdwhandler.xml) | 22 | |
| [plpython.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/plpython.xml) | 21 | |
| [pageinspect.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/pageinspect.xml) | 21 | |
| [textsearch.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/textsearch.xml) | 20 | rjuju |
| [manage-ag.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/manage-ag.xml) | 19 | rjuju |
| [dblink.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/dblink.xml) | 19 | rjuju |
| [ref/pg_dump.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/ref/pg_dump.xml) | 17 | rjuju |
| [ref/createuser.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/ref/createuser.xml) | 17 | rjuju |
| [sources.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/sources.xml) | 16 | rjuju |
| [ref/set.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/ref/set.xml) | 16 | rjuju |
| [keywords.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/keywords.xml) | 11 | rjuju |
| [filelist.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/filelist.xml) | 11 | rjuju |

## Tableau des fichiers déjà traités

| Fichier | Nb lignes à traduire | Traducteur |
| ------- | -------------------- | ---------- |
| [ref/create_database.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/ref/create_database.xml) | 10 | gleu |
| [ref/alter_view.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/ref/alter_view.xml) | 9 | gleu |
| [install-windows.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/install-windows.xml) | 9 | gleu |
| [ref/create_rule.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/ref/create_rule.xml) | 8 | gleu |
| [ref/select_into.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/ref/select_into.xml) | 7 | gleu |
| [ref/set_constraints.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/ref/set_constraints.xml) | 6 | gleu |
| [ref/rollback.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/ref/rollback.xml) | 6 | gleu |
| [ref/pg_ctl-ref.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/ref/pg_ctl-ref.xml) | 6 | gleu |
| [ref/create_function.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/ref/create_function.xml) | 6 | gleu |
| [ref/pg_resetxlog.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/ref/pg_resetxlog.xml) | 5 | gleu |
| [array.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/array.xml) | 13 | rjuju |
| [docguide.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/docguide.xml) | 11 | rjuju |
| [file-fdw.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/file-fdw.xml) | 15 | rjuju |
| [information_schema.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/information_schema.xml) | 11 | rjuju |
| [mvcc.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/mvcc.xml) | 15 | rjuju |
| [pg_xlogdump.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/pg_xlogdump.xml) | 15 | rjuju |
| [ref/alter_extension.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/ref/alter_extension.xml) | 16 | rjuju |
| [ref/comment.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/ref/comment.xml) | 15 | rjuju |
| [ref/discard.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/ref/discard.xml) | 15 | rjuju |
| [ref/pg_dumpall.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/ref/pg_dumpall.xml) | 15 | rjuju |
| [ref/security_label.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/ref/security_label.xml) | 16 | rjuju |
| [ref/set_transaction.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/ref/set_transaction.xml) | 13 | rjuju |
| [ref/vacuum.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/ref/vacuum.xml) | 10 | rjuju |
| [ref/vacuumdb.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/ref/vacuumdb.xml) | 24 | rjuju |
| [trigger.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/trigger.xml) | 10 | rjuju |
| [xindex.xml](https://github.com/gleu/pgdocs_fr/commit/5a03d759de49c05c9a86f83f383044ea6579e914#postgresql/xindex.xml) | 13 | rjuju |
