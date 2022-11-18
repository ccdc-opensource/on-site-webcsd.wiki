## Creating the backup

### Start temp database server as temp_database

POSTGRES_PASSWORD can be set to any value - we include Pass@word1 here as an example value. The database image to be used will be specified in the docker-compose.yml file under the database-server section. Substitute 'database_image' for the latest value in the command below.

`docker run --name temp_database --env POSTGRES_PASSWORD=Pass@word1 -d database_image`

For example:

`docker run --name temp_database --env POSTGRES_PASSWORD=Pass@word1 -d ccdcrepository.azurecr.io/csd-database:2022.1.0.alpha5`

### Backup database from temp database server 

`docker exec temp_database pg_dump -Fc csd-database -U postgres > csd-database.dump`

### Delete temp database server 
`docker stop temp_database`
`docker rm temp_database`


## Restore database

`pg_restore -C -d <<database name>> < db.dump`

If you are unable to perform a database backup as described above, please contact support@ccdc.cam.ac.uk for assistance.

## Add docker-compose.custom_db.yml override file and add

Replace all variables in <<>> with your own
 
```yaml
version: "3.6"

services:
  ccdc-csd-substructuresearch:
    environment:
      - StructureSearchReadConnection=Server=<<database-server>>;Port=5432;Database=<<database>>;User Id=<<username>>;Password=<<password>>;SearchPath=substructure
 
  ccdc-csd-deposition:
    environment:
      - CsdDepositionReadConnection=Server=<<database-server>>;Port=5432;Database=<<database>>;User Id=<<username>>;Password=<<password>>;SearchPath=csd_schema

  ccdc-csd-textnumericsearch:
    environment:
      - CsdReadConnection=Server=<<database-server>>;Port=5432;Database=<<database>>;User Id=<<username>>;Password=<<password>>;SearchPath=csd_schema

  csd-request-entry:
    environment:
      - RequestEntryCsdReadConnection=Server=<<database-server>>;Port=5432;Database=<<database>>;User Id=<<username>>;Password=<<password>>;SearchPath=csd_schema

  ccdc-csd-formulasearch:
    environment:
      - FormulaSearchReadConnection=Server=<<database-server>>;Port=5432;Database=<<database>>;User Id=<<username>>;Password=<<password>>;SearchPath=formula

  ccdc-csd-unitcellsearch:
    environment:
      - UnitCellSearchReadConnection=Server=<<database-server>>;Port=5432;Database=<<database>>;User Id=<<username>>;Password=<<password>>;SearchPath=unitcell

  ccdc-csd-similaritysearch:
    environment:
      - StructureSimilaritySearchReadConnection=Server=<<database-server>>;Port=5432;Database=<<database>>;User Id=<<username>>;Password=<<password>>;SearchPath=similarity
```

When starting the webcsd servers, include docker-compose.custom_db.yml in your startup command.