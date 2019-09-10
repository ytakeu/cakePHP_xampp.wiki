- reference URL
  - [Migrations \- 2\.x](https://book.cakephp.org/migrations/2.x/ja/#id3)
  - [CakePHP3のマイグレーションまとめ \- Qiita](https://qiita.com/ozawan/items/8144e02ca70519f3dcaf)


Execution environment
===

under the  ``` user: ~/mycakeapp ``` Directory


Create Migration File
===


Check Migration Status
===
```
$ ./bin/cake migrations status
using migration paths 
 - C:\xampp\htdocs\mycakeapp\config\Migrations
using seed paths
 - C:\xampp\htdocs\mycakeapp\config\Seeds
using environment default

 Status  Migration ID    Migration Name
-----------------------------------------
   down  20190910143053  CreateUsers 
   down  20190910143424  CreateSongs 
```

Run Migration
===
```
$ ./bin/cake migrations migrate
```
