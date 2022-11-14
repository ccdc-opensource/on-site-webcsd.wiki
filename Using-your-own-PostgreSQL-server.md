## Creating the backup

S### tart temp database server as temp_database
`docker run --name temp_database --env POSTGRES_PASSWORD=Pass@word1 -d ccdcrepository.azurecr.io/csd-database:2022.1.0.alpha4`


### Delete temp database server 
`docker stop temp_database
docker rm temp_database`