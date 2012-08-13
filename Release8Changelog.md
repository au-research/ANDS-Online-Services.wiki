## Release 8 Changelog ##

*Latest Version* : Release 8.1
*Release Date* : 18 July 2012  
*Developer(s)* : services@ands.org.au

Guide: **[Upgrading to Release 8](UpgradingToRelease8)**

This is a non-exhaustive (but still near complete) changelog for ANDS Online Services between Release 7 and Release 8. 

**Release 8.1 Changes**

* **Changes to Research Data Australia**
    * Temporal coverage (@type=text) is now contained in the extRif fragment and will now be shown even if there is no map displayed (for other coverage types). 
    * Reverse relationships (and their human-friendly mappings) are now contained in a single mapping and generated when the record is cached. 
    * Temporal coverage dates will now include months and days in the RDA display (previously only the year would display).
    * Multiple relations in the connections box for the same record will now display.
    * Maps will center and display correctly for records which have spatial coverage points (previously only centered for polygon/region coverage). 
    * Logos will now display properly in Connections box.

* **Changes to the ANDS Harvester**
    * Advanced Harvest Modes will dictate the behaviour of the ANDS Harvester ([read more](AdvancedHarvestModes).
    * Harvester will ignore multiple copies of the same record (identical keys) when they are received in the same harvest. The first will be harvested and consequent copies ignored.

* **Changes to ANDS Registry**
    * Delete All functionality removed for non-ORCA_ADMIN users.
    * Added an address field in the data source edit screen to support geospatial visualisation of records by data source. 
    * Additional validation on dates entered into the date field of the data source edit screens.
    * Some minor workflow-related bugs when pushing a record through the QA process.

* **Changes to Cite My Data**
    * DOI application now supports parallel minting of test and production prefixes
    * doi/1.1/xml.json/... service now returns XML wrapped in JSON


- - -

  
**Release 8 Changes**

* **Changes to Research Data Australia**
    * Implement a custom view for [Contributor Pages](ContributorPages) identified as parties with type='group'
    * Implement a vocabulary browser UI for tree-based traversal of registry objects based on their subject codes ([more information](VocabularySupport))
    * Implement [RSS & ATOM feeds](SubscriptionServices) to allow subscription to search results from RDA 
    * Addition of a license logo for supported license types (displayed under the "Access" block on RDA record view page
    * Implement enhanced facetted search capabilities to the RDA Search Page including:
        * Changing "Research Groups" to "Contributed By" (faceting by group attribute)
        *   Addition of the "Licence" facet using inferred License "functional categories" 
        *   Revised Subjects facet browser to support tree-based browsing of subject facets ([more information](VocabularySupport))
    * Support new SEO-friendly URLs ([more information](SEOFriendlyURLs))
    * Implement additional "See Also" to query against the Datacite API 
    
*  **Changes to the ANDS Registry**
    * "Under the hood" enhancements:
        * Implement a caching layer to store "enriched" RIFCS XML natively ([more information](XMLStorageLayer))
        * Implement a [background task manager](BackgroundTasks) to asynchronously offload computationally-intensive processing to Gearman
        * Enhance the process of adding a registry object to the registry so that a bare minimum of operations are applied synchronously (reducing loading time)
        * Add support for resolving vocabularies against a compliant Vocabulary Service ([more information](VocabularySupport))
        * Implement hashes for data source and registry object keys as well as SEO-friendly URL generation on an hourly maintenance task
    * Redevelop Manage My Records screen to provide more information in the metadata assessment workflow and better performance (using AJAX & SOLR to populate the screen)
    * Implement new metadata assessment reporting functionality including "levels" assigned to records meeting a minimum set of requirements
    * Implement graphical visualisation of metadata assessment reporting levels using Google Charts
    * Refactor the metadata assessment report view on the Save Draft/Preview tab on Add Registry Objects
    * Implement a revised Data Source Quality Report which will include a print-friendly breakdown of all registry objects by status and their quality level report and lays foundation for other Data Source reports (scheduled for R8.2)
    * Implement an RSS feed for posting weekly updates to a configured Twitter account
    * Automatic generation of Contributor Pages for appropriately-configured data sources ([more information](ContributorPages))
    

- - -

  
**Release 7.3 Changes**

* **Various Changes**
    *  Addition of prototype "Topics" page to RDA ([more information](TopicPages))
    *  Add the name/title of relatedObjects on the Save/Preview Draft tab of the Add Registry Object screen
    *  Update the RIF-CS API to support RIFCS 1.3 schema
    *  Implement v1.1 of the ANDS DOI service (structured response support in XML/JSON with much more informative error reporting) ([documentation](http://ands.org.au/resource/cite-my-data-tech-doco-v1_1.pdf))


- - - 
  

**Release 7.2 Changes**

* **Changes to Research Data Australia**
    * Display relation description next to the related object in "Connections" box if description is 64 chars or less
    * Alt Text for images in RDA added to support HTML compliance
    * Added sitemaps under `/rda/home/sitemap/` to improve discoverability with Search Engines
    * 'Exact phrase search' fixed to provide an accurate result (removed NGramFilter on SOLR schema)
    
* **Changes to the ANDS Registry**
    * XML validation now uses an in-memory variable to store the schema XSD to avoid the file being reloaded from disk/remote resource on every registry object validation
    * Strip spaces on relatedObject keys to avoid hard-to-debug typo errors
    * Support special characters (umlauts, etc) in registry object descriptions
    * Add Registry Object screen now create an XML-compliant date when editing a harvested record (DB date format is not XML-compliant)
    * Add "notes" element to RDA Preview screens 


- - -

    
**Release 7.1 Changes**

* **Changes to Research Data Australia**
    * Update Google Maps API to latest v3 to support SSL and no longer require an API key
    * Using Google Maps API to support display of new spatial coverage encodings (such as ISO31661/2 (i.e. "AU" / "AU-NSW"))
    
* **Changes to the ANDS Registry**
    * No longer require the dcmiBox spatial values to have a trailing semi-colon
    * New jQuery calendar widget on Add Registry Object and Data Source Edit screens to support larger date range and increased precision
    * RIFCS Button on `orca/view.php` to allow user to download or view RIFCS XML for the record
    * Changes to the Add Registry Objects screens including:
        * New related object search interface allowing searching for record display names instead of keys
        * Resolve and display the details of selected related objects on the related object tab
        * Examples of correct entries given next to the majority of error messages
        * Alignment of type and value fields now consistent
        * Save draft tab now has a more obvious button to indicate that the Metadata Quality feedback is expandable
        * "View this record in RDA" button is now more prominent
        * Various text fixes
        