Service Release 10.3 provides significant improvements to the reusability of ANDS Software, including a new Developer Toolbox (containing extensive documentation of ANDS widgets and Web Services) and an overhaul of the installation, configuration and community contribution framework of the open source registry software. Further, this update includes a substantial rewrite of our vocabulary service infrastructure, a new "Research Grants API" and improvements to the SEO-friendliness of the portal (Research Data Australia). This service release also includes more than 20 minor bug fixes. 

---

**Installation of this upgrade:**
- update the arms/src codebase (`git fetch && git rebase origin/master`)
- create statistics database (`dbs_statistics_r10.2_to_r10.3.sql`)
- update SOLR schema (check `etc/misc/scolrschema_r10.xml`)
- reindex registry contents (via the `maintenance` dashboard)

---

### ANDS Developer Toolbox
- Created a new `/developers/` application to house documentation specific to reuse of ANDS software (CC-633)
- Documented all widgets with examples, use cases, screenshots, downloads 
- Documented all web services APIs with examples, architectures, query responses, etc. 


### ANDS Registry - Web Services
- Added support for extRif to be downloaded from `/getExtRif/` REST API
- Added a new `/getGrants/` API to query information related to NHMRC & ARC grants (CC-547)
- Changed some of the default configuration parameters for Collection Registry API
- Added a new branded HTML front-end to the Vocabulary Service
- Redesigned the entire Vocabulary Service API to provide consistency
- Added `skos:collection` support to the Vocabulary Service 


### ANDS Registry - Widget Library
- Added new Widget Library portal for all of ANDS's reusable web widgets
   - Added an automatic versioning and Zip library to ensure download is created on-the-fly, with latest source
   - Added minified CSS and javascript to widget downloads 
- refactored ORCID lookup widget to add significant customisation options and remove dependency on bootstrap and proxy
- refactored Registry Search widget to add significant customisation options and remove dependency on bootstrap
- added loose collection query support to the vocab widget (`skos:collection`)


### ANDS Registry - General
- Add Registry Object screen now supports more specific drop-downs on relation types, based on the class of each object in the relationship
- Fixed typos in Data Source errors (CC-689)
- Staff Members can now revert Submitted for Assessment records to Draft (CC-603)
- Improve performance of `getUnEnriched()` call in Registry Maintenance scripts
- Fix a `z-index` issue on Manage My Records dropdown
- Fix reverse relationship mapping for `isParticipantIn`


### ANDS "Theme Pages" - Beta release
- Added `theme_cms` to `Registry-Contrib` and compatibility libraries into `Registry-Core`'s portal app (CC-496)
- Added various capabilities to search library to support boosting and sorting by tag 


### Research Data Australia - General
- Implemented Phase 1 of Duplicate Record processing (relationships between records with shared identifiers will be shared in the Connections area of RDA) (CC-659)
- Added an friendlier error handler page to RDA
- Fixed email notifications on all uncaught Exceptions in production mode
- Changed the DISSRTE logo to reflect renaming of Department
- Optimised & compressed all images
- Added record title to `<title>` element of RDA view pages
- Added record description to `<meta>` element of RDA view pages
- Fix ANDS Suggested Links failing if subject contained special characters 
- Fix 404 errors when accessing records through `/view/?key=` where the key contains special characters
- Fix "Share Button" alignment on Research Data Australia (CC-670)
- Fix wording on RDA contributor pages and advanced search (CC-642)
- Fix the display of 4 digit existenceDates in Research Data Australia (CC-673)
- Fix arbitrary hyphenation of paragraphs in some versions of Firefox (CC-674)
- Remove "Unknown" being displayed as in Access Rights in RDA (CC-700)

### Other (Miscellaneous) 
- Updated the NHMRC crosswalk to fix some consistency issues (CC-659) (CC-547)
- Documented a "business as usual" update process for NHMRC grant data (CC-552)
- Added a preliminary statistics interface for registry trend analysis and business intelligence (CC-633)
- Setup a new Developer Community Forum


### Software Structure
- Moved a number of applications out of`Registry-Core` and into `Registry-Contrib`:
  - `vocab_service` (this code needs a rewrite!)
  - all widgets (`location_capture_widget`, `registry_widget`, `vocab_widget`, `orcid_widget`)
  - added a DCI preview tool to extract post-crosswalk XML for a data source
  - CMS tools (`spotlight`, `theme_cms`, `uploader`)
  - `test_suite`
- Cleaned up some old Add Registry Object code (MMR template, unused ARO JS)
- Added `grunt` build scripts to developer portal and widgets to build clean and compressed sourcecode
- Moved DB installation scripts and miscellaneous configuration files into `/etc/`
- Refactored `global_config.sample` to include extensive documentation and simplify installation process
- Customised better "out of the box" performance, with less ANDS-specific defaults