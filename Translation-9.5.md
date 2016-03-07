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
| [ref/pgtesttiming.xml](https://github.com/gleu/pgdocs_fr/commit/ca99907170ea0c7b3f1de5fa63f0c22b3fcc4136#postgresql/ref/pgtesttiming.xml) | 302 | Éric (_mais j'y travaillerais en fin de semaine - rendu prévu samedi prochain - si trop long ne pas hésiter à reprendre la main_)|
| [tablesample-method.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/tablesample-method.xml) | 302 | Éric |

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
| [plpgsql.xml](https://github.com/gleu/pgdocs_fr/commit/ca99907170ea0c7b3f1de5fa63f0c22b3fcc4136#postgresql/plpgsql.xml) | 128 | Éric |
| [pgstattuple.xml](https://github.com/gleu/pgdocs_fr/commit/ca99907170ea0c7b3f1de5fa63f0c22b3fcc4136#postgresql/pgstattuple.xml) | 135 | Éric |
| [libpq.xml](https://github.com/gleu/pgdocs_fr/commit/ca99907170ea0c7b3f1de5fa63f0c22b3fcc4136#postgresql/libpq.xml) | 170 | Éric |
| [queries.xml](https://github.com/gleu/pgdocs_fr/commit/ca99907170ea0c7b3f1de5fa63f0c22b3fcc4136#postgresql/queries.xml) | 175 | Éric |
| [ddl.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/ddl.xml) | 429 | Éric |
| [event-trigger.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/event-trigger.xml) | 793 | Éric |
| [func.xml](https://github.com/gleu/pgdocs_fr/commit/ca99907170ea0c7b3f1de5fa63f0c22b3fcc4136#postgresql/func.xml) | 1133 | Éric |
| [trigger.xml](https://github.com/gleu/pgdocs_fr/commit/ca99907170ea0c7b3f1de5fa63f0c22b3fcc4136#postgresql/trigger.xml) | 33 | Éric |
| [ref/pgbench.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/ref/pgbench.xml) | 1186 | flavie |
| [ref/create_role.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/ref/create_role.xml) | 17 | gleu |
| [install-windows.xml](https://github.com/gleu/pgdocs_fr/commit/ca99907170ea0c7b3f1de5fa63f0c22b3fcc4136#postgresql/install-windows.xml) | 23 | gleu |
| [recovery-config.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/recovery-config.xml) | 33 | gleu |
| [catalogs.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/catalogs.xml) | 603 | Éric |
| [ref/pgupgrade.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/ref/pgupgrade.xml) | 721 | Éric |
| [pgstatstatements.xml](https://github.com/gleu/pgdocs_fr/commit/ca99907170ea0c7b3f1de5fa63f0c22b3fcc4136#postgresql/pgstatstatements.xml) | 39 | gleu |
| [rangetypes.xml](https://github.com/gleu/pgdocs_fr/commit/ca99907170ea0c7b3f1de5fa63f0c22b3fcc4136#postgresql/rangetypes.xml) | 40 | gleu |
| [ref/create_domain.xml](https://github.com/gleu/pgdocs_fr/commit/ca99907170ea0c7b3f1de5fa63f0c22b3fcc4136#postgresql/ref/create_domain.xml) | 40 | gleu |
| [fdwhandler.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/fdwhandler.xml) | 436 | Éric |
| [ref/insert.xml](https://github.com/gleu/pgdocs_fr/commit/ca99907170ea0c7b3f1de5fa63f0c22b3fcc4136#postgresql/ref/insert.xml) | 492 | Éric |
| [json.xml](https://github.com/gleu/pgdocs_fr/commit/ca99907170ea0c7b3f1de5fa63f0c22b3fcc4136#postgresql/json.xml) | 42 | gleu |
| [client-auth.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/client-auth.xml) | 46 | gleu |
| [ref/pg_dump.xml](https://github.com/gleu/pgdocs_fr/commit/ca99907170ea0c7b3f1de5fa63f0c22b3fcc4136#postgresql/ref/pg_dump.xml) | 50 | gleu |
| [ref/create_index.xml](https://github.com/gleu/pgdocs_fr/commit/ca99907170ea0c7b3f1de5fa63f0c22b3fcc4136#postgresql/ref/create_index.xml) | 51 | gleu |
| [wal.xml](https://github.com/gleu/pgdocs_fr/commit/ca99907170ea0c7b3f1de5fa63f0c22b3fcc4136#postgresql/wal.xml) | 51 | gleu |
| [ref/update.xml](https://github.com/gleu/pgdocs_fr/commit/ca99907170ea0c7b3f1de5fa63f0c22b3fcc4136#postgresql/ref/update.xml) | 60 | gleu |
| [tsm-system-rows.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/tsm-system-rows.xml) | 64 | gleu |
| [tsm-system-time.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/tsm-system-time.xml) | 66 | gleu |
| [syntax.xml](https://github.com/gleu/pgdocs_fr/commit/ca99907170ea0c7b3f1de5fa63f0c22b3fcc4136#postgresql/syntax.xml) | 71 | gleu |
| [ref/alter_foreign_table.xml](https://github.com/gleu/pgdocs_fr/commit/ca99907170ea0c7b3f1de5fa63f0c22b3fcc4136#postgresql/ref/alter_foreign_table.xml) | 74 | gleu |
| [user-manag.xml](https://github.com/gleu/pgdocs_fr/commit/ca99907170ea0c7b3f1de5fa63f0c22b3fcc4136#postgresql/user-manag.xml) | 74 | gleu |
| [datatype.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/datatype.xml) | 76 | gleu |
| [mvcc.xml](https://github.com/gleu/pgdocs_fr/commit/ca99907170ea0c7b3f1de5fa63f0c22b3fcc4136#postgresql/mvcc.xml) | 77 | gleu |
| [ref/pg_receivexlog.xml](https://github.com/gleu/pgdocs_fr/commit/ca99907170ea0c7b3f1de5fa63f0c22b3fcc4136#postgresql/ref/pg_receivexlog.xml) | 77 | gleu |
| [ref/create_table.xml](https://github.com/gleu/pgdocs_fr/commit/ca99907170ea0c7b3f1de5fa63f0c22b3fcc4136#postgresql/ref/create_table.xml) | 80 | gleu |
| [postgres-fdw.xml](https://github.com/gleu/pgdocs_fr/commit/ca99907170ea0c7b3f1de5fa63f0c22b3fcc4136#postgresql/postgres-fdw.xml) | 85 | gleu |
| [ref/alter_table.xml](https://github.com/gleu/pgdocs_fr/commit/ca99907170ea0c7b3f1de5fa63f0c22b3fcc4136#postgresql/ref/alter_table.xml) | 88 | gleu |
| [replication-origins.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/replication-origins.xml) | 97 | gleu |
| [xtypes.xml](https://github.com/gleu/pgdocs_fr/commit/ca99907170ea0c7b3f1de5fa63f0c22b3fcc4136#postgresql/xtypes.xml) | 98 | gleu |
| [gist.xml](https://github.com/gleu/pgdocs_fr/commit/ca99907170ea0c7b3f1de5fa63f0c22b3fcc4136#postgresql/gist.xml) | 103 | gleu |
| [ref/pgtestfsync.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/ref/pgtestfsync.xml) | 114 | gleu |
| [ref/create_foreign_table.xml](https://github.com/gleu/pgdocs_fr/commit/ca99907170ea0c7b3f1de5fa63f0c22b3fcc4136#postgresql/ref/create_foreign_table.xml) | 115 | gleu |
| [config.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/config.xml) | 353 | Éric |
| [ref/select.xml](https://github.com/gleu/pgdocs_fr/commit/ca99907170ea0c7b3f1de5fa63f0c22b3fcc4136#postgresql/ref/select.xml) | 116 | gleu |
| [monitoring.xml](https://github.com/gleu/pgdocs_fr/commit/ca99907170ea0c7b3f1de5fa63f0c22b3fcc4136#postgresql/monitoring.xml) | 342 | Éric |
| [ref/psql-ref.xml](https://github.com/gleu/pgdocs_fr/commit/ca99907170ea0c7b3f1de5fa63f0c22b3fcc4136#postgresql/ref/psql-ref.xml) | 118 | gleu |
| [storage.xml](https://github.com/gleu/pgdocs_fr/commit/ca99907170ea0c7b3f1de5fa63f0c22b3fcc4136#postgresql/storage.xml) | 142 | gleu |
| [ref/pgarchivecleanup.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/ref/pgarchivecleanup.xml) | 201 | gleu |
| [pageinspect.xml](https://github.com/gleu/pgdocs_fr/commit/ca99907170ea0c7b3f1de5fa63f0c22b3fcc4136#postgresql/pageinspect.xml) | 205 | gleu |
| [custom-scan.xml](https://github.com/gleu/pgdocs_fr/commit/363ecec73bb8e85672d04868aef76ccd0fe0485f#postgresql/custom-scan.xml) | 342 | Éric |