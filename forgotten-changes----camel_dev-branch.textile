C02RL0LKFVH8% git diff app/controllers/catalog_controller.rb
diff --git a/app/controllers/catalog_controller.rb b/app/controllers/catalog_controller.rb
index 1589be3..731451f 100644
--- a/app/controllers/catalog_controller.rb
+++ b/app/controllers/catalog_controller.rb
@@ -112,8 +112,8 @@ class CatalogController < ApplicationController
     config.add_facet_field 'topic_frameStyle_ss', :label => 'Frame Style'
     config.add_facet_field 'credit_line_ss', :label => 'Credit Line'
 
-    config.add_facet_field 'earliestDate_i', :label => 'Earliest Date',range: { segments: false }
-    config.add_facet_field 'latestDate_i', :label => 'Latest Date',range: { segments: false }
+    config.add_facet_field 'earliestDate_is', :label => 'Earliest Date',range: { segments: false }
+    config.add_facet_field 'latestDate_is', :label => 'Latest Date',range: { segments: false }
     config.add_facet_field 'physical_heightValue_is', :label => 'Height [cm]',range: { segments: false }
     config.add_facet_field 'physical_widthValue_is', :label => 'Width [cm]',range: { segments: false }
 =begin
@@ -193,10 +193,10 @@ class CatalogController < ApplicationController
     # config.add_index_field 'title_t', :label => 'Title'
     #config.add_index_field 'type_txt', :label => 'Type'
     config.add_index_field 'author_ss', :label => 'Creator'
-    config.add_index_field 'publishDate_ss', label: "Date"
-    config.add_index_field 'format_ss', :label => 'Medium'
-    config.add_index_field 'collection_ss', :label => 'Collection'
-    config.add_index_field 'credit_line_ss', :label => 'Credit Line'
+    config.add_index_field 'publishDate_txt', label: "Date"
+    config.add_index_field 'format_txt', :label => 'Medium'
+    config.add_index_field 'collection_txt', :label => 'Collection'
+    config.add_index_field 'credit_line_txt', :label => 'Credit Line'
 