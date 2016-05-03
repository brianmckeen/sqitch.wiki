## This document reflects the state of Brian’s fork, it appears to have been abandoned so I am moving forward in my fork of this fork: https://github.com/drmuey/sqitch/wiki/MSSQL-TODO

***

## MSSQL Fork TODOs:

* [x] ~~Avoid sqlcmd.exe so it can be run on any system, not just Windows~~ 7dd7456 && 45f1452
* [ ] Typical engine tests for mssql.pm
* [ ] Any new Prereqs to dist
* [x] ~~POD for new()’s _driver attr (or do we?)~~ we do, since its public dbd_driver() now
* [ ] **(done, will check off once [PR #7](https://github.com/brianmckeen/sqitch/pull/7) is merged)** Determine DSN/URI logic (e.g. look at discussion in [PR #6](https://github.com/brianmckeen/sqitch/pull/6) and grep for `?how does $uri->dbi_dsn know what $self->driver to use?`)
    * [Done](https://github.com/brianmckeen/sqitch/pull/7)  ~~Created `mssql_multi_driver_dsn` branch on [my fork](https://github.com/drmuey/sqitch/tree/mssql_multi_driver_dsn)~~
    * [Done](http://search.cpan.org/perldoc?URI%3A%3Amssql) ~~Forked [URI::db](https://github.com/drmuey/uri-db) for pull request and created branch `mssql_multi_driver_support`.~~
* [x] ~~Determine if the `this being necessary seems like a bug, no?` comment is a thing or not.~~ in PR #7 22f643c
* [x] ~~Address `# TODO: is this correct for all 3 $self->dbd_driver()?`~~ in PR #7 274f5f3
* [x] ~~Address `# TODO: deal w/ case sensitivity in these checks e.g. it was given …`~~ in PR #7 e887237
* [x] Should `provider()` and `integrated_security()` return a sane default (or die or ??) if its not configured (i.e. if `$self->sqitch->config->get()` returns nothing)
   * I can connect w/out provider so leave it as nothing
   * integrated_security depends on provider so leave it as nothing and have the logic use a proper default as needed

***

## Relevant URLs

* [Upstream Issue](https://github.com/theory/sqitch/issues/149)
* [Google Groups Discussion](https://groups.google.com/forum/#!topic/sqitch-users/RILseUAHRPY)