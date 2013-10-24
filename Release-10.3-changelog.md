Service Release 10.3 provides ...

---

**Installation of this upgrade:**
- update the arms/src codebase (`git fetch && git rebase origin/master`)
- create statistics database (`dbs_statistics_r10.2_to_r10.3.sql`)
- update SOLR schema (check `etc/misc/scolrschema_r10.xml`)
- reindex registry contents

---

### ANDS Developer Toolbox
- Created a new `/developers/` application to house documentation specific to reuse of ANDS software
- Documented all widgets with examples, use cases, screenshots, downloads
- Documented all web services APIs with examples, architectures, query responses, etc. 

### ANDS Registry - Web Services
- Added support for extRif to be downloaded from `/getExtRif/` REST API
- Added a new `/getGrants/` API to query information related to NHMRC & ARC grants
- Changed some of the default configuration parameters for Collection Registry API

### ANDS Registry - Widget Library
- Added new Widget Library portal for all of ANDS's reusable web widgets
   - Added an automatic versioning and Zip library to ensure download is created on-the-fly, with latest source
   - Added minified CSS and javascript to widget downloads 
- refactored ORCID lookup widget to add significant customisation options and remove dependency on bootstrap and proxy
- refactored Registry Search widget to add significant customisation options and remove dependency on bootstrap

### ANDS Registry - General
- Fixed typos in Data Source errors (CC-689)
- Staff Members can now revert Submitted for Assessment records to Draft (CC-603)
- Improve performance of `getUnEnriched()` call in Registry Maintenance scripts
- Fix a `z-index` issue on Manage My Records dropdown
 
### ANDS "Theme Pages" - Beta release
- Added `theme_cms` to `Registry-Contrib` and compatibility libraries into `Registry-Core`'s portal app
- Added various capabilities to search library to support boosting and sorting by tag


### Research Data Australia - General
- Added an friendlier error handler page to RDA
- Fixed email notifications on all uncaught Exceptions in production mode
- Changed the DISSRTE logo to reflect renaming of Department
- Optimised & compressed all images
- Added record title to `<title>` element of RDA view pages
- Added record description to `<meta>` element of RDA view pages
- Fix ANDS Suggested Links failing if subject contained special characters 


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