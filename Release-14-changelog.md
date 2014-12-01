## Technical Changelog
This final major release for 2014 includes RIF-CS v1.6. 

## Highlights of R14 include:

**Research Data Australia:**
- Enhancement to Research Data Australia display to support RIF-CS 1.6 (CC-979, CC-1027)
- Re-implementation of RDA broken link checking functionality (CC-853)

**ANDS Registry:**
- Implementation of AAF Rapid Connect for the ANDS Registry (CC-1029)
- Enhancement to the Data Source Account's Harvester Settings view to automatically disable or grey-out options that are not applicable to selected harvest method (CC-1017)
- Optimisation of  Harvester Crosswalk configuration process (CC-921)

**Cite My Data**
- Implementation of manual DOI minting functionality (CC-1028)

---
**Installation of this upgrade:**
- Update the ANDS-Registry-Core codebase (either fetch latest tarball or `git fetch && git rebase origin/master`) 
- Update statistics database (`etc/db/mysql/dbs_statistics_r13_r13.3_incr.sql`)
- (optional) Update the ANDS-Registry-Contrib codebase (either fetch latest tarball or `git fetch && git rebase origin/master`)
- (optional) Update the ANDS-RIFCS-API codebase (either fetch latest tarball or git fetch && git rebase origin/master)
