## Technical Changelog
This service release implements minor bug fixes and usability enhancements to Research Data Australia (from our major update in April) and updates to the Vocabulary Service preview release.

## Highlights of R16.2 include:

**Research Data Australia:**

This service release includes the following Research Data Australia changes:

- Fixed an issue where some relatedInfo values are not displaying in RDA's record view page 
- Fixed the recommended citation in RDA where it displays the last modified date instead of creation date. This issue does not affect recommended citation from citationInfo 
- Fixed the display of encoded HTML in accessRights element 
- Corrected the broken links found in Services and Tools theme page 
- Enhanced the display of long Contributor names/titles in 'Who Contributes to RDA'
- Re-implemented Theme Page badges in RDA 
- Grants and Projects Portal:
   + Fixed the link to all related parties from the party record view page 
   + Removed individuals and some invalid activity records from 'Managing Institution' filter 

**Vocabulary Service:**
- Implemented enhancements to the initial release version of the Vocabulary Portal 
- Created PoolParty administration tool 

**Other:**
- Fixed the issue with the Grant ID Lookup widget wherein the list of matching grants disappear right after it was displayed 

---
**Installation of this upgrade:**

- Update the ANDS-Registry-Core codebase (either fetch latest tarball or `git fetch && git rebase origin/master`) 
- Reindex the registry(via /registry/maintenance/syncmenu/)