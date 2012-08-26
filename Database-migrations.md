## Library and general documentation
[db-migrate](https://github.com/nearinfinity/node-db-migrate)

For dependencies consult the package.json file in 

    lede/src/core/package.json

##  How to use it

### Create a new migration
<pre>
cd lede/src/db
db-migrate create migration_name 
</pre>

### Migrate up
<pre>
cd lede/src/db
db-migrate up --config database.json -e dev_username|production
</pre>

### Migrate down

<pre>
cd lede/src/db
db-migrate down --config database.json -e dev_username|production
</pre>
