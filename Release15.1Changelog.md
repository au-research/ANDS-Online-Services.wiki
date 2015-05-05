## Technical Changelog
A minor release for to update release 15. 

## Highlights of R15.1 include:

**Research Data Australia:**

This service release includes the following Research Data Australia changes:

**Search/Filters:**

- Fixed bug with search results when a Time Period filter is removed
- Changed ‘Unknown’ in search filter values to ‘Other’
- Added Global Change Master Directory (GCMD) keywords to Subject Vocabs dropdown
- Added a processing icon to indicate a vocabulary is loading on the Advanced Search Subjects filter
- Fix a bug in Advanced Search where query terms were not displaying on the Review tab

**Search Results page:**

- Added information text with the Access and Licence filters on the Search Results page
- Fixed bug with DOI export to EndNote
- Updated the sort option ‘Date Added’ with an icon to indicate direction
- Fixed issue where users were not navigated to the top of the Search Results page when filtering

**Record View page:**

 - Fixed bug where spatial text was not displayed for Draft records in the Research Data Australia preview
- Fixed bug with Online Service URLs in the Go To Data Provider slide down
- Fixed bug with relations displaying on grant view page
- Added researches encoded in the 'relatedInfo' element of grant records to the Grants and Projects search results
**Contributor Pages:**
 - Added a link to view all Group records from a Contributor page
 - Fixed bug with Contributor Logo upload in IE9
- Minor updates to Contributor page display
- Fixed bug with Help navigation when in the Contributor Page CMS
 - Added navigation confirmation message to prevent users losing unsaved changes in the Contributor CMS
 - Removed Contributor Page settings from the Data Source Account Settings page
**MyRDA:**
- Added sort options to the Saved Records table in MyRDA
- Added record class icons to saved records in MyRDA


---
**Installation of this upgrade:**

- Update the ANDS-Registry-Core codebase (either fetch latest tarball or `git fetch && git rebase origin/master`) 
- Reindex the registry(via /registry/maintenance/syncmenu/)