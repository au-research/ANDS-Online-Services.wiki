Solr index fields used by RDA
`<field name="key" type="string" indexed="true" stored="true" required="true" /> 
   <field name="originating_source" type="string" indexed="true" stored="true"/>
   <field name="group" type="string" indexed="true" stored="true"/>
   <field name="class" type="string" indexed="true" stored="true"/>
   <field name="type" type="string" indexed="true" stored="true"/>
   <field name="date_modified" type="string" indexed="true" stored="true"/>
   <field name="status" type="string" indexed="true" stored="true"/>

   <field name="reverseLinks" type="string" indexed="true" stored="true"/>

  <field name="data_source_key" type="string" indexed="true" stored="true"/>
   
   <!-- Names-->
   <field name="displayTitle" type="text" indexed="true" stored="true"/>
   <field name="listTitle" type="text" indexed="true" stored="true"/>
   <field name="alt_listTitle" type="text" indexed="true" stored="true" multiValued="true"/>
   <field name="alt_displayTitle" type="text" indexed="true" stored="true" multiValued="true"/>

   <field name="name_part_type" type="string" indexed="true" stored="true" multiValued="true"/>
   <field name="name_part" type="string" indexed="true" stored="true" multiValued="true"/>
   
   <!-- Location all cramped into 1-->
   <field name="location" type="text" indexed="true" stored="true" multiValued="true"/>
   
   <!-- MultiValued relatedObjects -->
   <field name="relatedObject_key" type="string" indexed="true" stored="true" multiValued="true"/>
   <field name="relatedObject_relatedObjectClass" type="string" indexed="true" stored="true" multiValued="true"/>
   <field name="relatedObject_relatedObjectType" type="string" indexed="true" stored="true" multiValued="true"/>
   <field name="relatedObject_relatedObjectListTitle" type="string" indexed="true" stored="true" multiValued="true"/>
   <field name="relatedObject_relatedObjectDisplayTitle" type="string" indexed="true" stored="true" multiValued="true"/>
   <field name="relatedObject_relation" type="string" indexed="true" stored="true" multiValued="true"/>
   <field name="relatedObject_relatedObjectLogo" type="string" indexed="true" stored="true" multiValued="true"/>
<!-- new field added from release 7.2 -->
**   <field name="relatedObject_relation_description" type="string" indexed="true" stored="true" multiValued="true"/>**
  
   <!-- MultiValued Descriptions-->
   <field name="description_value" type="text" indexed="true" stored="true" multiValued="true"/>
   <field name="description_type" type="string" indexed="true" stored="true" multiValued="true"/>
   
   <!-- MultiValued Subjects-->
   <field name="subject_value" type="string" indexed="true" stored="true" multiValued="true"/>
   <field name="subject_type" type="string" indexed="true" stored="true" multiValued="true"/>
   
   <!-- relatedInfo all cramped into 1-->
   <field name="relatedInfo" type="string" indexed="true" stored="true" multiValued="true"/>
   <field name="dateFrom" type="int" indexed="true" stored="true" multiValued="true"/>
   <field name="dateTo" type="int" indexed="true" stored="true" multiValued="true"/>

   <field name="identifier_value" type="string" indexed="true" stored="true" multiValued="true"/>
   <field name="identifier_type" type="string" indexed="true" stored="true" multiValued="true"/>

   <field name="spatial_coverage" type="string" indexed="true" stored="true" multiValued="true"/>
   <field name="spatial_coverage_center" type="string" indexed="true" stored="true" multiValued="true"/>
`