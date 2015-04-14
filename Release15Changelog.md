## Technical Changelog
The First major release for 2015. 

## Highlights of R15 include:

**Research Data Australia:**

-My RDA, where a registered user can save searches and bookmark records of interest
-Improved workflow to search, refine, appraise and get data
-Enhanced geospatial (map) searches and search results
-New focus on open data
-More advanced search including Boolean
-New grants sub-portal  

**ANDS Registry:**



---
**Installation of this upgrade:**


- Update the ANDS-Registry-Core codebase (either fetch latest tarball or `git fetch && git rebase origin/master`) 
- Update  roles database (`etc/db/mysql/dbs_roles_r14_r15.sql`)
- Update  roles database (`etc/db/mysql/dbs_registry_r14_r15.sql`)
- Update  roles database (`etc/db/mysql/dbs_portal_r14_r15.sql`)
- Create new solr index
