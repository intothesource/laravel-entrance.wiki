### Naming
* Table names are plural. 
* Models are singular.
* Pivot tables are the names of the connected tables (singular) sperated by an underscore. The tablenames are in alphabetical order. 
* Example: The tables “users” and “roles” are connected by the pivot table “role_user”.

### Method of Working
* Migrations
* Relations are declared in the migrations and are a must.
* Create seeds for new tables and edits
* Use a local Database
* Prevent redundancy
* Use the primary key for relations if you can.
