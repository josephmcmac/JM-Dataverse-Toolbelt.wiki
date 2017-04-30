#JosephM.XRM.VSIX  
This VSIX Plugin contains these extentions to Visual Studio  
* XRM Solution template (contains my plugin classes, utility web resources and testing project for dynamics CRM)
* Deploy plugin assembly
* Create plugin step registrations
* Deploy web resources
* Generate code constants (types, fields, option sets, relationships & actions)
* Import CSV files containing CRM records
* Import XLS file containing customisations (entity types, fields etc.) 
* Export the CRM solution .zip file into the solution items
* All imported/deployed item may be automatically added to a CRM solution
 

The Templates are accessed via the Visual Studio New Project and Item Dialogs

The other options are added as options categorised in an XRM menu group in the Solution Explorer right click menus as detailed below

#Solution  
1. Refresh XRM Connection - to add/refresh a connection to dynamics CRM for the project (note the password is encrypted for the current user)  
2. Refresh Settings - to add/refresh settings for the solution including object prefixes in Item Templates
3. Get Solution - to export the solution selected in the Settings and add it to a Customisation folder in the solution
3. Clear cache - to clear metadata cache in case changes have been made to CRM customisations

#Project  
1. Deploy Plugin Assembly - to create/update an assembly and its plugin types in CRM  
2. Manage Plugin Triggers - To create/update/delete SDK message processing steps in CRM  
3. Update Plugin Assembly (Assembly Only) - updates an assembly already deployed in CRM  

#Project Item  
1. Deploy Web Resource - to create/update a web resource in CRM - only displays for valid file extentions and matches by name in CRM  
2. Refresh Schema.cs - to refresh the file containing CRM customisation contstants - only displays for file named Schema.cs - may be slow to load menu..  
3. Import CSV files containing CRM records
4. Import XLS/XLSX file containing customisations (entity types, fields etc.)


