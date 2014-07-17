## Technical Changelog
The second major release for 2014 includes a rewrite of the ANDS Harvester software,a rewrite of the Data Source Settings page of ANDS Registry and new and improved data citation export functionality, as well as several other performance tweaks and bug fixes.

## Highlights of R13 include:
- Rewrite of the Data Source Settings page of ANDS Registry 
- Rewrite of the ANDS Harvester software
- Implementation of an export to Endnote function from view pages

---
**Installation of this upgrade:**
- update the ANDS-Registry-Core codebase (either fetch latest tarball or git fetch && git rebase origin/master) 
- install and configure the ANDS-Harvester codebase (Further instructions here)
- install python 
- update registry database (etc/db/mysql/dbs_registry_r12_r13_incr.sql)
- update SOLR schema to R12 (check etc/misc/solrschema_r13.xml)
- reindex registry contents (via the maintenance dashboard) (no need to re-enrich, index is sufficient)
- run harvest update script  (via the maintenance dashboard) 
- run datasource update script  (via the maintenance dashboard) 
- (optional) update the ANDS-Registry-Contrib codebase (either fetch latest tarball or git fetch && git rebase origin/master)

## ANDS Registry - General
- 

## ANDS Portal - General
- 


## Other (Miscellaneous)
- 
