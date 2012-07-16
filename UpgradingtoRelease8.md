## Getting the Release 8 package
Firstly, fetch the release 8 package from the ANDS Online Services [GitHub tags page](https://github.com/au-research/ANDS-Online-Services/tags). Releases are tagged for your convenience and GitHub provides a simple method for you to download these tags as either a ZIP file or Tarball. 

Example:
    cd ~   ## execute this from your home directory
    wget https://github.com/au-research/ANDS-Online-Services/tarball/release8
    tar zxf release8

This will create a new directory call `au-research-ANDS-Online-Services-<some git revision code>`.

## Rebuilding and Updating the Harvester

There have been several minor changes to the Harvester between release7 and release8. This requires the Harvester software component to be rebuilt. Note that the Harvester requires the Tomcat servlet library (by default, this is included in your tomcat installation's lib directory). 

Example:
    cd au-research-ANDS-Online-Services-*
    cd harvester
    ant -lib /usr/share/tomcat6/lib/ build_wars 
    cp build/harvester.war /var/lib/tomcat6/webapps/
    rm -rf /var/lib/tomcat6/webapps/harvester/
    service tomcat6 restart

Thats it! 

## Updating the SOLR Indexer schema

Grab the latest SOLR Index schema from [ANDS-Online-Services/wiki/SOLRSchemaLatest](https://github.com/au-research/ANDS-Online-Services/wiki/SOLRSchemaLatest) and overwrite your current SOLR schema. 

Example: 
    cd /usr/local/solr36/solr/solr/conf/
    mv schema.xml schema.xml.bck
    wget https://raw.github.com/au-research/ANDS-Online-Services/25edde3ea02ee84003d89275cea044aef68150da/registry/lib/solr_schema/schema.xml
    service tomcat6 restart


## Add the Gearman Background Daemon 
    