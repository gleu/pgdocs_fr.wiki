# Traduction du manuel de PostgreSQL 9.5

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
| [lobj.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/lobj.xml) | 1 | |
| [ref/create_role.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/ref/create_role.xml) | 17 | |
| [install-windows.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/install-windows.xml) | 23 | |
| [xfunc.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/xfunc.xml) | 27 | |
| [recovery-config.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/recovery-config.xml) | 33 | |
| [trigger.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/trigger.xml) | 33 | |
| [pgstatstatements.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/pgstatstatements.xml) | 39 | |
| [rangetypes.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/rangetypes.xml) | 40 | |
| [ref/create_domain.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/ref/create_domain.xml) | 40 | |
| [json.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/json.xml) | 42 | |
| [client-auth.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/client-auth.xml) | 46 | |
| [ref/pg_dump.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/ref/pg_dump.xml) | 50 | |
| [ref/create_index.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/ref/create_index.xml) | 51 | |
| [wal.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/wal.xml) | 51 | |
| [ref/update.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/ref/update.xml) | 60 | |
| [tsm-system-rows.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/tsm-system-rows.xml) | 64 | |
| [tsm-system-time.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/tsm-system-time.xml) | 66 | |
| [syntax.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/syntax.xml) | 71 | |
| [ref/alter_foreign_table.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/ref/alter_foreign_table.xml) | 74 | |
| [user-manag.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/user-manag.xml) | 74 | |
| [datatype.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/datatype.xml) | 76 | |
| [mvcc.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/mvcc.xml) | 77 | |
| [ref/pg_receivexlog.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/ref/pg_receivexlog.xml) | 77 | |
| [ref/create_table.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/ref/create_table.xml) | 80 | |
| [postgres-fdw.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/postgres-fdw.xml) | 85 | |
| [ref/alter_table.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/ref/alter_table.xml) | 88 | |
| [replication-origins.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/replication-origins.xml) | 97 | |
| [xtypes.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/xtypes.xml) | 98 | |
| [gist.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/gist.xml) | 103 | |
| [ref/pgtestfsync.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/ref/pgtestfsync.xml) | 114 | |
| [ref/create_foreign_table.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/ref/create_foreign_table.xml) | 115 | |
| [ref/select.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/ref/select.xml) | 116 | |
| [ref/psql-ref.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/ref/psql-ref.xml) | 118 | |
| [plpgsql.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/plpgsql.xml) | 128 | |
| [pgstattuple.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/pgstattuple.xml) | 135 | |
| [storage.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/storage.xml) | 142 | |
| [libpq.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/libpq.xml) | 170 | |
| [queries.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/queries.xml) | 175 | |
| [ref/pgarchivecleanup.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/ref/pgarchivecleanup.xml) | 201 | |
| [pageinspect.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/pageinspect.xml) | 205 | |
| [ref/pgtesttiming.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/ref/pgtesttiming.xml) | 302 | |
| [tablesample-method.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/tablesample-method.xml) | 302 | |
| [custom-scan.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/custom-scan.xml) | 342 | |
| [monitoring.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/monitoring.xml) | 342 | |
| [config.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/config.xml) | 353 | |
| [ddl.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/ddl.xml) | 429 | |
| [fdwhandler.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/fdwhandler.xml) | 436 | |
| [ref/insert.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/ref/insert.xml) | 492 | |
| [catalogs.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/catalogs.xml) | 603 | |
| [ref/pgupgrade.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/ref/pgupgrade.xml) | 721 | |
| [event-trigger.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/event-trigger.xml) | 793 | |
| [func.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/func.xml) | 1133 | |
| [ref/pgbench.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/ref/pgbench.xml) | 1186 | flavie |


## Tableau des fichiers déjà traités

| Fichier | Nb lignes à traduire | Traducteur |
| ------- | -------------------- | ---------- |
| [brin.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/brin.xml) | 859 | flavie |
| [pgarchivecleanup.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/pgarchivecleanup.xml) | 228 | flavie |
| [ref/alter_policy.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/ref/alter_policy.xml) | 147 | flavie |
| [ref/create_transform.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/ref/create_transform.xml) | 223 | flavie |
| [ref/drop_policy.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/ref/drop_policy.xml) | 117 | flavie |
| [ref/drop_transform.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/ref/drop_transform.xml) | 130 | flavie |
| [ref/import_foreign_schema.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/ref/import_foreign_schema.xml) | 181 | flavie |
| [ref/pg_rewind.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/ref/pg_rewind.xml) | 278 | flavie |
| [ref/pg_xlogdump.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/ref/pg_xlogdump.xml) | 254 | flavie |