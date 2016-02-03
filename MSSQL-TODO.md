## MSSQL Fork TODOs:

* [ ] Typical engine tests for mssql.pm
* [x] ~~POD for new()’s _driver attr (or do we?)~~ we do, since its public dbd_driver() now
* [ ] Determine DSN/URI logic (e.g. look at discussion in [PR #6](https://github.com/brianmckeen/sqitch/pull/6) and grep for `?how does $uri->dbi_dsn know what $self->driver to use?`)
    * Created `mssql_multi_driver_dsn` branch on [my fork](https://github.com/drmuey/sqitch/tree/mssql_multi_driver_dsn)
    * Forked [URI::db](https://github.com/drmuey/uri-db) for pull request and created branch `mssql_multi_driver_support`.
* [ ] Determine if the `this being necessary seems like a bug, no?` comment is a thing or not.

***

## Relevant URLs

* [Upstream Issue](https://github.com/theory/sqitch/issues/149)
* [Google Groups Discussion](https://groups.google.com/forum/#!topic/sqitch-users/RILseUAHRPY)