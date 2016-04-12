## Technical Changelog
The first major release for 2016 includes ......... 

## Highlights of R19 include:

**Research Data Australia (RDA)**
- R
- I
- R

**Cite My Data (DOI) service**
- U
- A
- M

**Research Vocabularies Australia (RVA)**
- D
- D
- D

**ANDS Registry**
- I
- M
- M
- A

---
**Installation of this upgrade:**
- update the ANDS-Registry-Core codebase (either fetch latest tarball or git fetch && git rebase origin/master) 
- update registry database (dbs_vocabs_r18_to_r19_incr.sql)
- RDA Solr schema has been changed. Deploy newest version; it is the file etc/misc/solrschema_r15.xml
- (optional)Vocabs Solr schema has been changed. Deploy newest version (from applications/portal/vocabs/etc/schema.xml to /usr/local/solr-4.10.4/example/solr/vocabs/conf/schema.xml). Restart Solr. Reindex: 
- (optional)update the ANDS-Harvester codebase 
- (optional)Start the harvester: service ands-harvester start
