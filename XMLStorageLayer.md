In Release 8, ANDS introduced an XML Storage layer in an initial attempt to alleviate the bottleneck that had been identified in the previous version's dependence on the Postgres RDBMS for access to registry objects. As the majority of ANDS systems utilise [RIF-CS](http://ands.org.au/resource/rif-cs.html) (an XML schema) as a base format for delivering records via presentation layers (web pages and servers). Unfortunately, the initial design of the registry is dependent on a highly normalised relational table structure which provides a very inefficient method for reconstructing the XML structures (particularly when multiple records are requested). 

ANDS intends to deprecate the current database structure in Release 9, instead opting to maintain a minimal set of tables describing the registry object and its relationships separately from the content of the object itself. The first step towards this is storing the record's content at XML. In Release 8, this is referred to as the "caching layer" as the XML Storage Layer is simply a flat-file version of the database storage). 

The majority of functions relating to the XML Storage Layer are contained in `/orca/_functions/orca_cache_functions.php` and the caching layer is invoked by `importRegistryObjects()` in `/orca/_functions/orca_import_functions.php`. 

## Setting up the ORCA Caching Layer

1. Create a new directory on your server where the cache files will be stored (default is `/var/www/orca_cache/`)
   `Note: The directory MUST be writable by your web server user`

2. Add the following block to your `global_config.php`:
```//======================================
// CACHING OPTIONS
$gCacheEnabled = true; // is caching enabled?
//======================================
define('eCACHE_DIRECTORY', '/var/www/orca_' . 'cache'); // what directory do we store our cache files in? (relative)
define('eCACHE_CURRENT_NAME','current'); // what filename do we use for the latest version symlink
define('eCACHE_PERMISSION',0775); // octal representation of default directory permissions
$gCacheExtended = true; // are we caching "extended RIFCS" (rich) or plain vanilla? (not backwards compatible)
define('eCACHE_ENABLED', $gCacheEnabled);```

3. Run the SYNC_DATASOURCE task from the Background Task Manager. 

4. Refer to your task manager log (default: /var/log/andstaskmgr.log) if the cache is not populated as expected

## How are the XML files stored?

## ExtRif

