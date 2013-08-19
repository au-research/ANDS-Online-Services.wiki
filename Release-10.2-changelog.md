Service Release 10.2 provides a complete rewrite of the remaining legacy user interfaces (roles management and persistent identifier self-service) as well as number of small feature enhancements. It also includes experimental support for new features such as the export of collection data to a researcher's ORCID profile and transformation of RIFCS records into the Thompson Reuters Data Citation Index format. 

---

### ANDS Persistent Identifiers (PIDS) self-service
- Self-service tool rewritten into the ARMS framework (`/src/applications/identifier/pids`) to replace legacy software
- PIDS ownership can 


### ANDS Registry Web Services
- Experimental support for the TR DCI format has been added to both the OAI provider and a new `/registry/services/.../getDCI/` web service), allowing collection data to be retrieved in this format. 
- OAI provider (`/registry/services/oai/`), when used in incremental mode, now includes metadata about deleted records
- Responses now correctly include the appropriate content type in HTTP headers


**Installation of this upgrade requires:**
- installation of the new dbs_roles database (installation: see `arms/db/`)
- changes to the global_config.php (see sample)
- changes to .htaccess file (see sample)
- chmod `./assets/uploads` to provide write access to the web server user