# Traduction du manuel de PostgreSQL 9.6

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
| [generic-wal.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/generic-wal.xml) | 161 | superette|
| [textsearch.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/textsearch.xml) | 288 | mtl |

## Tableau des fichiers déjà traités

| Fichier | Nb lignes à traduire | Traducteur |
| ------- | -------------------- | ---------- |
| [ecpg.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/ecpg.xml) | 1 | gleu |
| [ref/notify.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/ref/notify.xml) | 5 | gleu |
| [unaccent.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/unaccent.xml) | 6 | gleu |
| [ref/pg_rewind.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/ref/pg_rewind.xml) | 7 | gleu |
| [tablefunc.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/tablefunc.xml) | 8 | gleu |
| [docguide.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/docguide.xml) | 9 | gleu |
| [xfunc.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/xfunc.xml) | 9 | gleu |
| [ref/copy.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/ref/copy.xml) | 11 | gleu |
| [wal.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/wal.xml) | 11 | gleu |
| [ref/alter_table.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/ref/alter_table.xml) | 12 | gleu |
| [pgcrypto.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/pgcrypto.xml) | 13 | gleu |
| [ref/create_table.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/ref/create_table.xml) | 14 | gleu |
| [storage.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/storage.xml) | 16 | gleu |
| [auto-explain.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/auto-explain.xml) | 17 | gleu |
| [ref/alter_materialized_view.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/ref/alter_materialized_view.xml) | 17 | gleu |
| [gin.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/gin.xml) | 18 | gleu |
| [sslinfo.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/sslinfo.xml) | 19 | gleu |
| [ref/alter_trigger.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/ref/alter_trigger.xml) | 20 | gleu |
| [ref/alter_index.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/ref/alter_index.xml) | 21 | gleu |
| [ref/pg_dump.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/ref/pg_dump.xml) | 21 | gleu |
| [ref/pg_basebackup.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/ref/pg_basebackup.xml) | 24 | gleu |
| [array.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/array.xml) | 27 | gleu |
| [ref/postgres-ref.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/ref/postgres-ref.xml) | 28 | gleu |
| [installation.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/installation.xml) | 29 | gleu |
| [ref/select.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/ref/select.xml) | 30 | gleu |
| [spgist.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/spgist.xml) | 31 | gleu |
| [ref/alter_function.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/ref/alter_function.xml) | 32 | gleu |
| [ref/alter_operator.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/ref/alter_operator.xml) | 32 | gleu |
| [protocol.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/protocol.xml) | 38 | gleu |
| [datatype.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/datatype.xml) | 40 | gleu |
| [extend.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/extend.xml) | 41 | gleu |
| [custom-scan.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/custom-scan.xml) | 42 | gleu |
| [ref/create_extension.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/ref/create_extension.xml) | 42 | gleu |
| [mvcc.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/mvcc.xml) | 31 | gleu |
| [ref/create_function.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/ref/create_function.xml) | 38 | gleu |
| [ref/pg_restore.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/ref/pg_restore.xml) | 42 | gleu |
| [logicaldecoding.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/logicaldecoding.xml) | 43 | gleu |
| [plpython.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/plpython.xml) | 47 | gleu |
| [user-manag.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/user-manag.xml) | 51 | Stefan |
| [pageinspect.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/pageinspect.xml) | 52 | gleu |
| [maintenance.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/maintenance.xml) | 57 | gleu |
| [runtime.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/runtime.xml) | 62 | gleu |
| [pltcl.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/pltcl.xml) | 73 | gleu |
| [postgres-fdw.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/postgres-fdw.xml) | 78 | gleu |
| [bgworker.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/bgworker.xml) | 84 | gleu |
| [libpq.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/libpq.xml) | 92 | gleu |
| [backup.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/backup.xml) | 142 | Stefan |
| [gist.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/gist.xml) | 52 | gleu |
| [high-availability.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/high-availability.xml) | 76 | gleu |
| [ref/create_aggregate.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/ref/create_aggregate.xml) | 101 | gleu |
| [client-auth.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/client-auth.xml) | 108 | gleu |
| [pgvisibility.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/pgvisibility.xml) | 111 | superette |
| [sources.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/sources.xml) | 114 | gleu |
| [pgtrgm.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/pgtrgm.xml) | 120 | gleu |
| [indexam.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/indexam.xml) | 142 | gleu |
| [indices.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/indices.xml) | 190 | gleu |
| [bloom.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/bloom.xml) | 223 | superette |
| [catalogs.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/catalogs.xml) | 267 | gleu |
| [ref/drop_access_method.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/ref/drop_access_method.xml) | 113 | mtl |
| [ref/create_access_method.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/ref/create_access_method.xml) | 121 | mtl |
| [plpgsql.xml](https://github.com/gleu/pgdocs_fr/commit/0b7e7189f5f8b5fbb04230684598fe4104742767#postgresql/plpgsql.xml) | 29 | gleu |
| [ref/prepare.xml](https://github.com/gleu/pgdocs_fr/commit/0b7e7189f5f8b5fbb04230684598fe4104742767#postgresql/ref/prepare.xml) | 30 | gleu |
| [pgvisibility.xml](https://github.com/gleu/pgdocs_fr/commit/0b7e7189f5f8b5fbb04230684598fe4104742767#postgresql/pgvisibility.xml) | 50 | gleu |
| [bloom.xml](https://github.com/gleu/pgdocs_fr/commit/0b7e7189f5f8b5fbb04230684598fe4104742767#postgresql/bloom.xml) | 148 | gleu |
| [fdwhandler.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/fdwhandler.xml) | 342 | gleu |
| [config.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/config.xml) | 501 | gleu |
| [monitoring.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/monitoring.xml) | 850 | gleu |
| [func.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/func.xml) | 1052 | gleu |
| [ref/pg_resetxlog.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/ref/pg_resetxlog.xml) | 170 | gleu |
| [cube.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/cube.xml) | 242 | gleu |
| [ref/pgbench.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/ref/pgbench.xml) | 310 | gleu |
| [ref/psql-ref.xml](https://github.com/gleu/pgdocs_fr/commit/a3e5c10#postgresql/ref/psql-ref.xml) | 356 | gleu |
