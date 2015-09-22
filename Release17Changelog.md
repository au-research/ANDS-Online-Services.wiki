## Technical Changelog
The third major release for 2015 includes a launch of the production version of the ANDS Vocabulary Service, first release of the ANDS Services Reports and a number of  Research Data Australia and ANDS Registry bug fixes and enhancement requests received through the ANDS Service Desk. 

## Highlights of R17 include:
**ANDS Vocabulary Service**
- Migration of all published vocabularies from the old ANDS Vocabulary Catalogue to  Research Vocabularies Australia
- Enhancements to vocabulary portal (MyVocabs, Vocabulary search, Vocabulary CMS, Add Vocabulary, etc.) user interface
- New vocabulary widget support for RIF-CS,  ANZSRC-FOR, ANZSRC-SEO, GCMD

**ANDS Services Reports Phase 1**
ANDS Services Reports is an online self-service reporting tool that enables our partners to understand the value, impact and usage of ANDS Services for their organisation. For their organisation, logged in data source administrators will have access to:
* RDA Statistics - record page views, search statistics, access/download reports, list of popular records, top search terms
* DOI Statistics - number of DOIs minted per data centre, broken links (with a plan to include DOI resolution in the future)
* ANDS Registry reports - quality reports, records breakdown per data source per organisation

**RDA minor improvements and bug fixes**

**RDA record view page:**
* Prevent blank elements from displaying in record's view page (CC-1138)
* Include relatedInfo relationships in 'nested collections' (CC-1134)
* In nested collections view (This dataset is part of a larger collection), allow users to expand the list on the same page instead of opening up a new window (CC-1417)
* Remove display of related groups or researchers under the party record's title/name (related groups or researchers are displayed on the Related Information section of the page)  (CC-1224)

**RDA search minor fixes:**
* Prevent draft related objects from being displayed on the search result page when the title/name contains the search term (CC-1344)
* Hover text will now be made available for all search terms in Current Search box to allow users to review long search terms entered in the Search bar (CC-1228)
* Clear the search term in the Advanced Search when it has been previously cleared in Current Search box (CC-1162)
* Improve the display of the record's text snippets on the search result page (CC-1283)
* Include alternative names in the search index (CC-1413)

**Who Contributes to RDA:**
* added an option to display a list view of all contributors (CC-1222)
* centre-alignment and proper scaling of logos in 'Who Contributes to RDA' (CC-1219)
* Contributor Page:
* removed capitalisation of ANZSRC codes in record's view page (CC-1362)
* Added an option to display all collections under 'Last 5 Collections Added' (CC-857)

**ANDS Registry minor fixes**
* Fix an issue where a user is prevented from saving a record containing empty Dates/DateFrom (CC-1132)
* Re-enable 'Create a draft record' from Manage Records view in the Registry (CC-1206)

---
**Installation of this upgrade:**
- update the ANDS-Registry-Core codebase (either fetch latest tarball or git fetch && git rebase origin/master) 
- (optional)update vocabs database (etc/db/mysql/dbs_vocabs_r15_r16.sql)
- reindex registry contents (via the maintenance dashboard) (no need to re-enrich, index is sufficient)
- (optional)install elasticsearch for analytics package
- (optional) install analytics libraries and index logs, dois and ros

