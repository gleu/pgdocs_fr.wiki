# Traduction du manuel de PostgreSQL 9.2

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
| [array.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/array.xml) | 14 | guillaume |
| [backup.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/backup.xml) | 18 | guillaume |
| [bgworker.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/bgworker.xml) | 146 | |
| [catalogs.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/catalogs.xml) | 424 | |
| [client-auth.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/client-auth.xml) | 99 | |
| [config.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/config.xml) | 273 | |
| [contrib.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/contrib.xml) | 2 | |
| [datatype.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/datatype.xml) | 4 | |
| [dblink.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/dblink.xml) | 15 | |
| [ddl.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ddl.xml) | 37 | |
| [docguide.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/docguide.xml) | 14 | |
| [ecpg.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ecpg.xml) | 9 | |
| [errcodes.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/errcodes.xml) | 12 | |
| [event-trigger.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/event-trigger.xml) | 610 | |
| [fdwhandler.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/fdwhandler.xml) | 408 | |
| [file-fdw.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/file-fdw.xml) | 1 | |
| [filelist.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/filelist.xml) | 41 | |
| [func.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/func.xml) | 753 | |
| [high-availability.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/high-availability.xml) | 3 | |
| [history.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/history.xml) | 3 | |
| [hstore.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/hstore.xml) | 23 | |
| [install-windows.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/install-windows.xml) | 51 | |
| [installation.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/installation.xml) | 20 | |
| [intro.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/intro.xml) | 1 | |
| [keywords.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/keywords.xml) | 8 | |
| [libpq.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/libpq.xml) | 139 | |
| [lo.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/lo.xml) | 4 | |
| [lobj.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/lobj.xml) | 178 | |
| [maintenance.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/maintenance.xml) | 2 | |
| [monitoring.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/monitoring.xml) | 12 | |
| [mvcc.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/mvcc.xml) | 28 | |
| [pageinspect.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/pageinspect.xml) | 3 | |
| [perform.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/perform.xml) | 9 | |
| [pg_xlogdump.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/pg_xlogdump.xml) | 205 | |
| [pgbench.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/pgbench.xml) | 115 | |
| [pgfreespacemap.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/pgfreespacemap.xml) | 6 | |
| [pgrowlocks.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/pgrowlocks.xml) | 8 | |
| [pgstattuple.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/pgstattuple.xml) | 57 | |
| [pgtestfsync.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/pgtestfsync.xml) | 5 | |
| [pgtesttiming.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/pgtesttiming.xml) | 26 | |
| [pgtrgm.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/pgtrgm.xml) | 38 | |
| [pgupgrade.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/pgupgrade.xml) | 16 | |
| [plpgsql.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/plpgsql.xml) | 178 | |
| [plpython.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/plpython.xml) | 15 | |
| [postgres-fdw.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/postgres-fdw.xml) | 348 | |
| [postgres.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/postgres.xml) | 2 | |
| [protocol.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/protocol.xml) | 217 | |
| [queries.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/queries.xml) | 94 | |
| [rangetypes.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/rangetypes.xml) | 6 | |
| [recovery-config.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/recovery-config.xml) | 2 | |
| [ref/allfiles.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/allfiles.xml) | 9 | |
| [ref/alter_event_trigger.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/alter_event_trigger.xml) | 105 | |
| [ref/alter_extension.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/alter_extension.xml) | 2 | |
| [ref/alter_foreign_table.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/alter_foreign_table.xml) | 18 | |
| [ref/alter_materialized_view.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/alter_materialized_view.xml) | 167 | |
| [ref/alter_role.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/alter_role.xml) | 20 | |
| [ref/alter_rule.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/alter_rule.xml) | 105 | |
| [ref/alter_table.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/alter_table.xml) | 3 | |
| [ref/alter_tablespace.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/alter_tablespace.xml) | 1 | |
| [ref/alter_type.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/alter_type.xml) | 12 | |
| [ref/alter_view.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/alter_view.xml) | 16 | |
| [ref/clusterdb.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/clusterdb.xml) | 13 | |
| [ref/comment.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/comment.xml) | 3 | |
| [ref/copy.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/copy.xml) | 67 | |
| [ref/create_event_trigger.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/create_event_trigger.xml) | 163 | |
| [ref/create_foreign_data_wrapper.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/create_foreign_data_wrapper.xml) | 6 | |
| [ref/create_foreign_table.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/create_foreign_table.xml) | 38 | |
| [ref/create_function.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/create_function.xml) | 9 | |
| [ref/create_index.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/create_index.xml) | 1 | |
| [ref/create_materialized_view.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/create_materialized_view.xml) | 149 | |
| [ref/create_rule.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/create_rule.xml) | 27 | |
| [ref/create_schema.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/create_schema.xml) | 27 | |
| [ref/create_server.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/create_server.xml) | 12 | |
| [ref/create_table.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/create_table.xml) | 24 | |
| [ref/create_table_as.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/create_table_as.xml) | 1 | |
| [ref/create_trigger.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/create_trigger.xml) | 10 | |
| [ref/create_view.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/create_view.xml) | 138 | |
| [ref/drop_event_trigger.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/drop_event_trigger.xml) | 113 | |
| [ref/drop_materialized_view.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/drop_materialized_view.xml) | 114 | |
| [ref/drop_rule.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/drop_rule.xml) | 4 | |
| [ref/grant.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/grant.xml) | 3 | |
| [ref/initdb.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/initdb.xml) | 40 | |
| [ref/notify.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/notify.xml) | 1 | |
| [ref/pg_basebackup.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/pg_basebackup.xml) | 41 | |
| [ref/pg_ctl-ref.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/pg_ctl-ref.xml) | 5 | |
| [ref/pg_dump.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/pg_dump.xml) | 104 | |
| [ref/pg_dumpall.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/pg_dumpall.xml) | 19 | |
| [ref/pg_isready.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/pg_isready.xml) | 213 | |
| [ref/pg_receivexlog.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/pg_receivexlog.xml) | 21 | |
| [ref/pg_resetxlog.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/pg_resetxlog.xml) | 3 | |
| [ref/pg_restore.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/pg_restore.xml) | 3 | |
| [ref/postgres-ref.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/postgres-ref.xml) | 22 | |
| [ref/prepare.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/prepare.xml) | 22 | |
| [ref/psql-ref.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/psql-ref.xml) | 155 | |
| [ref/reassign_owned.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/reassign_owned.xml) | 5 | |
| [ref/refresh_materialized_view.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/refresh_materialized_view.xml) | 113 | |
| [ref/reindexdb.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/reindexdb.xml) | 25 | |
| [ref/security_label.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/security_label.xml) | 2 | |
| [ref/select.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/select.xml) | 207 | |
| [ref/vacuumdb.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/ref/vacuumdb.xml) | 12 | |
| [reference.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/reference.xml) | 9 | |
| [regress.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/regress.xml) | 4 | |
| [release-9.3.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/release-9.3.xml) | 1941 | |
| [release.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/release.xml) | 3 | |
| [rules.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/rules.xml) | 236 | |
| [runtime.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/runtime.xml) | 53 | |
| [sepgsql.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/sepgsql.xml) | 91 | |
| [sources.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/sources.xml) | 56 | |
| [spi.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/spi.xml) | 77 | daamien |
| [storage.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/storage.xml) | 3 | daamien |
| [syntax.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/syntax.xml) | 75 | daamien |
| [wal.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/wal.xml) | 142 | daamien |
| [xfunc.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/xfunc.xml) | 85 | daamien |

## Tableau des fichiers déjà traités

| Fichier | Nb lignes à traduire | Traducteur |
| ------- | -------------------- | ---------- |
| [tcn.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/tcn.xml) | 0 | |
| [version.xml](https://github.com/gleu/pgdocs_fr/commit/6953178ae2b3679219657902d5cb1b1236a3c9cc#postgresql/version.xml) | 2 |  gleu |