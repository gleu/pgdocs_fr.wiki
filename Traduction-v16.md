# Traduction du manuel de PostgreSQL 16

La traduction actuelle est sur la BETA3. Merci de ne pas ajouter toute modification de la documentation officielle survenue après le tag REL_16_BETA3.

## Comment aider

* Choisir un fichier à traduire
* Mettre son nom ou son pseudo dans la colonne Traducteur correspondant au fichier choisi
* Récupérer le fichier sur le GIT (ou me le demander par mail)
* Traduire les passages en anglais (le diff est disponible sous la forme d'un patch que j'enverrais à qui le demande)
* Me renvoyer le fichier résultat, soit le fichier complet soit un patch soit une PR GitHub.

_Mon adresse mail : guillaume@lelarge.info._

## Tableau des fichiers à mettre à jour

Cette année, pas de lien vers github pour chaque fichier. Je peux fournir un fichier patch contenant le diff entre l'ancienne et la nouvelle version. Ne pas hésiter à me le demander par mail.

Le commit du merge de la beta 3 est disponible sur https://github.com/gleu/pgdocs_fr/commit/8a83c309e60fdb30206739abfa6b2dca3a95ad56.

| Fichier                                          | Nb lignes à traduire | Traducteur |
|:-------------------------------------------------|---------------------:|:-----------|
| postgresql/adminpack.xml                         |                    1 | SLOR       |
| postgresql/amcheck.xml                           |                    5 | SLOR       |
| postgresql/arch-dev.xml                          |                    4 | SLOR       |
| postgresql/auto-explain.xml                      |                   35 |            |
| postgresql/backup.xml                            |                   34 |            |
| postgresql/catalogs.xml                          |                  122 |            |
| postgresql/charset.xml                           |                  631 |            |
| postgresql/client-auth.xml                       |                  147 |            |
| postgresql/config.xml                            |                  523 |            |
| postgresql/contrib.xml                           |                   49 |            |
| postgresql/cube.xml                              |                   10 |            |
| postgresql/custom-scan.xml                       |                   18 |            |
| postgresql/datatype.xml                          |                   59 |            |
| postgresql/ddl.xml                               |                   72 |            |
| postgresql/docguide.xml                          |                   76 |            |
| postgresql/ecpg.xml                              |                  301 |            |
| postgresql/extend.xml                            |                   87 |            |
| postgresql/fdwhandler.xml                        |                   15 |            |
| postgresql/features.xml                          |                   17 |            |
| postgresql/func.xml                              |                 1078 |            |
| postgresql/fuzzystrmatch.xml                     |                  167 |            |
| postgresql/glossary.xml                          |                  136 |            |
| postgresql/high-availability.xml                 |                   23 |            |
| postgresql/indexam.xml                           |                   13 |            |
| postgresql/installation.xml                      |                 1425 |            |
| postgresql/install-windows.xml                   |                   31 |            |
| postgresql/json.xml                              |                   13 |            |
| postgresql/libpq.xml                             |                  336 |            |
| postgresql/logicaldecoding.xml                   |                   65 |            |
| postgresql/logical-replication.xml               |                  346 |            |
| postgresql/ltree.xml                             |                   12 |            |
| postgresql/Makefile                              |                   91 |            |
| postgresql/monitoring.xml                        |                 1276 |            |
| postgresql/mvcc.xml                              |                   11 |            |
| postgresql/nls.xml                               |                   23 |            |
| postgresql/pageinspect.xml                       |                   65 |            |
| postgresql/pgbuffercache.xml                     |                  213 |            |
| postgresql/pgcrypto.xml                          |                   40 |            |
| postgresql/pgstatstatements.xml                  |                   19 |            |
| postgresql/pgtrgm.xml                            |                   13 |            |
| postgresql/pgwalinspect.xml                      |                  149 |            |
| postgresql/plpgsql.xml                           |                  127 |            |
| postgresql/postgres-fdw.xml                      |                   98 |            |
| postgresql/protocol.xml                          |                   45 |            |
| postgresql/queries.xml                           |                   13 |            |
| postgresql/ref/alter_publication.xml             |                   12 |            |
| postgresql/ref/alter_role.xml                    |                   27 |            |
| postgresql/ref/alter_subscription.xml            |                   46 |            |
| postgresql/ref/alter_table.xml                   |                   80 |            |
| postgresql/ref/analyze.xml                       |                   34 |            |
| postgresql/ref/copy.xml                          |                   21 |            |
| postgresql/ref/create_collation.xml              |                   48 |            |
| postgresql/ref/create_database.xml               |                   81 |            |
| postgresql/ref/createdb.xml                      |                   14 |            |
| postgresql/ref/create_function.xml               |                   17 |            |
| postgresql/ref/create_publication.xml            |                   25 |            |
| postgresql/ref/create_role.xml                   |                   40 |            |
| postgresql/ref/create_subscription.xml           |                  188 |            |
| postgresql/ref/create_table.xml                  |                   74 |            |
| postgresql/ref/create_type.xml                   |                   11 |            |
| postgresql/ref/createuser.xml                    |                   66 |            |
| postgresql/ref/declare.xml                       |                   16 |            |
| postgresql/ref/explain.xml                       |                   61 |            |
| postgresql/ref/grant.xml                         |                   64 |            |
| postgresql/ref/initdb.xml                        |                  100 |            |
| postgresql/ref/lock.xml                          |                   11 |            |
| postgresql/ref/pg_basebackup.xml                 |                   12 |            |
| postgresql/ref/pgbench.xml                       |                   77 |            |
| postgresql/ref/pg_recvlogical.xml                |                   17 |            |
| postgresql/ref/pg_rewind.xml                     |                   10 |            |
| postgresql/ref/pgupgrade.xml                     |                   10 |            |
| postgresql/ref/pg_verifybackup.xml               |                   15 |            |
| postgresql/ref/pg_waldump.xml                    |                   75 |            |
| postgresql/ref/psql-ref.xml                      |                  359 |            |
| postgresql/ref/release_savepoint.xml             |                   42 |            |
| postgresql/ref/revoke.xml                        |                   18 |            |
| postgresql/ref/select.xml                        |                   12 |            |
| postgresql/ref/set_role.xml                      |                   14 |            |
| postgresql/ref/vacuumdb.xml                      |                   86 |            |
| postgresql/ref/vacuum.xml                        |                   88 |            |
| postgresql/regress.xml                           |                  129 |            |
| postgresql/release-16.xml                        |                 3189 |            |
| postgresql/rules.xml                             |                   21 |            |
| postgresql/runtime.xml                           |                   28 |            |
| postgresql/sources.xml                           |                   20 |            |
| postgresql/spi.xml                               |                   37 |            |
| postgresql/stylesheet-common.xsl                 |                   23 |            |
| postgresql/stylesheet.css                        |                  182 |            |
| postgresql/stylesheet.css.xml                    |                   10 |            |
| postgresql/stylesheet-html-common.xsl            |                  135 |            |
| postgresql/syntax.xml                            |                   46 |            |
| postgresql/system-views.xml                      |                   84 |            |
| postgresql/user-manag.xml                        |                   84 |            |
| postgresql/xact.xml                              |                  206 |            |
| postgresql/xfunc.xml                             |                   10 |            |

## Tableau des fichiers déjà traités

| Fichier                                          | Nb lignes à traduire | Traducteur |
|:-------------------------------------------------|---------------------:|:-----------|
| postgresql/acronyms.xml                          |                   21 | SLOR       |
| postgresql/appendix-obsolete-recovery-config.xml |                    5 | SLOR       |
| postgresql/archive-modules.xml                   |                   27 | SLOR       |
| postgresql/ref/pg_dump.xml                       |                   95 | Pierrick   |
| postgresql/auth-delay.xml                        |                    3 | gleu       |
| postgresql/basebackup-to-shell.xml               |                    3 | gleu       |
| postgresql/basic-archive.xml                     |                    4 | gleu       |
| postgresql/bgworker.xml                          |                    7 | gleu       |
| postgresql/bloom.xml                             |                    6 | gleu       |
| postgresql/btree-gin.xml                         |                    4 | gleu       |
| postgresql/btree-gist.xml                        |                    3 | gleu       |
| postgresql/citext.xml                            |                    6 | gleu       |
| postgresql/contrib-spi.xml                       |                    5 | gleu       |
| postgresql/custom-rmgr.xml                       |                    6 | gleu       |
| postgresql/dblink.xml                            |                    3 | gleu       |
| postgresql/dfunc.xml                             |                    0 | gleu       |
| postgresql/dict-int.xml                          |                    4 | gleu       |
| postgresql/dict-xsyn.xml                         |                    3 | gleu       |
| postgresql/earthdistance.xml                     |                    3 | gleu       |
| postgresql/external-projects.xml                 |                    1 | gleu       |
| postgresql/file-fdw.xml                          |                    1 | gleu       |
| postgresql/filelist.xml                          |                    2 | gleu       |
| postgresql/geqo.xml                              |                    1 | gleu       |
| postgresql/history.xml                           |                    1 | gleu       |
| postgresql/hstore.xml                            |                    9 | gleu       |
| postgresql/intagg.xml                            |                    3 | gleu       |
| postgresql/intarray.xml                          |                    6 | gleu       |
| postgresql/isn.xml                               |                    7 | gleu       |
| postgresql/jit.xml                               |                    1 | gleu       |
| postgresql/lobj.xml                              |                    5 | gleu       |
| postgresql/lo.xml                                |                    5 | gleu       |
| postgresql/maintenance.xml                       |                    2 | gleu       |
| postgresql/manage-ag.xml                         |                    0 | gleu       |
| postgresql/oldsnapshot.xml                       |                    2 | gleu       |
| postgresql/passwordcheck.xml                     |                    1 | gleu       |
| postgresql/perform.xml                           |                    5 | gleu       |
| postgresql/pgfreespacemap.xml                    |                    4 | gleu       |
| postgresql/pgprewarm.xml                         |                    4 | gleu       |
| postgresql/pgrowlocks.xml                        |                    5 | gleu       |
| postgresql/pgstattuple.xml                       |                    3 | gleu       |
| postgresql/pgsurgery.xml                         |                    3 | gleu       |
| postgresql/pgvisibility.xml                      |                    3 | gleu       |
| postgresql/planstats.xml                         |                    1 | gleu       |
| postgresql/plpython.xml                          |                    6 | gleu       |
| postgresql/postgres.xml                          |                    1 | gleu       |
| postgresql/problems.xml                          |                    3 | gleu       |
| postgresql/ref/allfiles.xml                      |                    0 | gleu       |
| postgresql/ref/alter_aggregate.xml               |                    5 | gleu       |
| postgresql/ref/alter_collation.xml               |                    5 | gleu       |
| postgresql/ref/alter_conversion.xml              |                    6 | gleu       |
| postgresql/ref/alter_database.xml                |                    4 | gleu       |
| postgresql/ref/alter_domain.xml                  |                    5 | gleu       |
| postgresql/ref/alter_foreign_table.xml           |                    6 | gleu       |
| postgresql/ref/alter_function.xml                |                    6 | gleu       |
| postgresql/ref/alter_group.xml                   |                    5 | gleu       |
| postgresql/ref/alter_large_object.xml            |                    4 | gleu       |
| postgresql/ref/alter_materialized_view.xml       |                    5 | gleu       |
| postgresql/ref/alter_opclass.xml                 |                    5 | gleu       |
| postgresql/ref/alter_operator.xml                |                    5 | gleu       |
| postgresql/ref/alter_procedure.xml               |                    5 | gleu       |
| postgresql/ref/alter_schema.xml                  |                    2 | gleu       |
| postgresql/ref/alter_sequence.xml                |                    5 | gleu       |
| postgresql/ref/alter_server.xml                  |                    2 | gleu       |
| postgresql/ref/alter_statistics.xml              |                    2 | gleu       |
| postgresql/ref/alter_tablespace.xml              |                    2 | gleu       |
| postgresql/ref/alter_type.xml                    |                    2 | gleu       |
| postgresql/ref/alter_view.xml                    |                    2 | gleu       |
| postgresql/ref/cluster.xml                       |                    4 | gleu       |
| postgresql/ref/comment.xml                       |                    2 | gleu       |
| postgresql/ref/commit.xml                        |                    1 | gleu       |
| postgresql/ref/create_domain.xml                 |                    5 | gleu       |
| postgresql/ref/create_schema.xml                 |                    2 | gleu       |
| postgresql/ref/create_statistics.xml             |                    9 | gleu       |
| postgresql/ref/create_tablespace.xml             |                    0 | gleu       |
| postgresql/ref/create_trigger.xml                |                    2 | gleu       |
| postgresql/ref/drop_role.xml                     |                    1 | gleu       |
| postgresql/ref/drop_subscription.xml             |                    1 | gleu       |
| postgresql/ref/dropuser.xml                      |                    5 | gleu       |
| postgresql/reference.xml                         |                    0 | gleu       |
| postgresql/ref/pg_checksums.xml                  |                    1 | gleu       |
| postgresql/ref/pg_receivewal.xml                 |                    4 | gleu       |
| postgresql/ref/postgres-ref.xml                  |                    3 | gleu       |
| postgresql/ref/reindex.xml                       |                    8 | gleu       |
| postgresql/ref/rollback_to.xml                   |                    2 | gleu       |
| postgresql/ref/rollback.xml                      |                    4 | gleu       |
| postgresql/release.xml                           |                    1 | gleu       |
| postgresql/rowtypes.xml                          |                    2 | gleu       |
| postgresql/seg.xml                               |                    7 | gleu       |
| postgresql/sepgsql.xml                           |                    8 | gleu       |
| postgresql/sourcerepo.xml                        |                    2 | gleu       |
| postgresql/sslinfo.xml                           |                    3 | gleu       |
| postgresql/standalone-install.xml                |                    3 | gleu       |
| postgresql/stylesheet-fo.xsl                     |                    6 | gleu       |
| postgresql/stylesheet-html-nochunk.xsl           |                    3 | gleu       |
| postgresql/stylesheet.xsl                        |                    5 | gleu       |
| postgresql/tablefunc.xml                         |                    8 | gleu       |
| postgresql/tcn.xml                               |                    1 | gleu       |
| postgresql/test-decoding.xml                     |                    1 | gleu       |
| postgresql/tsm-system-rows.xml                   |                    3 | gleu       |
| postgresql/tsm-system-time.xml                   |                    3 | gleu       |
| postgresql/unaccent.xml                          |                    4 | gleu       |
| postgresql/uuid-ossp.xml                         |                    4 | gleu       |
| postgresql/version.xml                           |                    2 | gleu       |
| postgresql/wal.xml                               |                    5 | gleu       |
| postgresql/xml2.xml                              |                    8 | gleu       |
| postgresql/xoper.xml                             |                    6 | gleu       |
