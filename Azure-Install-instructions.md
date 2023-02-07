# WebCSD Cloud installation

## Azure - Pre-Requisites

Settle on a region you want to host everything on, the following steps should all be created in the same region e.g. `uksouth`.

• Ensure you have the Azure CLI installed - [instructions](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli).

• Ensure you have a subscription - [instructions](https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/create-subscription).

• Ensure you have a resource group - [instructions](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/manage-resource-groups-portal)

## Create a Redis server

Log into the Azure portal and navigate to the following:

a.	Azure Cache for Redis

b.	`Create`

c.	Choose your desired subscription

d.	Choose your desired resource group

e.	Enter a DNS name e.g. `webcsd`

f.	Location of the resource group e.g. `uksouth`

g.	Cache type – subject to pricing, (basic C0 is cheapest - 250MB & no SLA)

h.	`Next: Networking`

i.	`Public Endpoint`

j.	`Review + Create` (will take some time to provision)

## Create a Database server

Log into the Azure portal and navigate to the following:

a.	Azure Database for PostgreSQL flexible servers

b.	`Create`

c.	Choose the same subscription

d.	Choose the same resource group

e.	Enter a DNS name eg `webcsd-db`

f.	Region of the resource group - ensure it is the same

g.	`PostgresSQL version: 14` (latest)

h.	`Workload type: Development` (here you can customise the compute & storage resources)

i.	`Authentication method: PostgreSQL authentication only`

j.	`Admin username: postgres`

k.	`Password`: a secure string, please keep note of this as it will become the environment variable: `<CSD_DB_PASSWORD>`

l.	Confirm the password once more

m.	`Next: Networking`

n.	`Connectivity method: Public access`

o.	For Firewall Rules, ensure you have `Allow public access from any Azure service within Azure to this server` and you can add your public IP address into the firewall to connect to it externally

p.	`Review + create` (will take some time to provision)


## Template configuration setup
Edit the JSON file to apply under the parameters section to fill in the below which need to be replaced.

The variables section denotes all the webcsd images locations and tag versions.

```
<CCDC_LICENSING_CONFIGURATION> = The CCDC license serial
example: la-code;123456-123456-123456-123456-123456-123456;:la-code;123456-123456-123456-123456-123456-123456;

<CSD_CACHE_PASSWORD> = Any password of your choice (needed to connect to redis)
example: saux=Ny^G5L6NT4H!

<CSD_DB_PASSWORD> = The password assigned when creating the database
example: X2%Z#\\[?nDE6RmgCg(1$HzMP

<PRIVATE_REPO_USER> = username of token needed to access the image on the private repository
example: csd-token

<PRIVATE_REPO_PASS> = Password of token needed to access the image on the private repository
example: JkWyXuVZIialulgpqScX6kXgz+FuRKDh5axUNXKAU1+ACTTWRyBE

<LOCATION> = Location of your resource group
example: uksouth

<CONTAINERGROUP_NAME> = Assign a name for the container group of your choice
example: web-csd

```

Please note that the deployment is limited to `4 CPU cores` and `16GB RAM` for all regions which is very minimal, however this may be updated over time - see [documentation](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-region-availability).

The CPU and RAM designations in the JSON file have been split up so that all the total resources are used up optimally.

If you want to remove some services or add in for example a redis container then you will have to update the values proceeding: `memoryInGB:` & `cpu:` ensuring you comply with this regional limit for the container group.

## Deployment
Download the [web-csd.json](https://github.com/ccdc-opensource/on-site-webcsd/blob/main/Cloud-Installation/Azure/web-csd.json) and save it to an appropriate location on your machine, now open a terminal of choice and enter the following:

•`az login` (This will open a webpage that will ask you to authenticate with Microsoft azure)

•`CD <directory-location-of-json>`

•`az deployment group create --resource-group myResourceGroup --template-file filename.json`


Example used:

•`az deployment group create --resource-group webcsd --template-file web-csd.json`

To check the status of the deployment run:

•`az container show --resource-group myResourceGroup --name myContainerGroup --output table`

This will take a few minute to spin up all the containers in your resource group and will be visible on the GUI once completed in the Azure Container instances section. 

To view the log output of a container using the az container logs command.The --container-name argument specifies the container from which to pull logs. In the example below the
container `ccdc-csd-fingerprint` is used

•`az container logs --resource-group myResourceGroup --name myContainerGroup --container-name ccdc-csd-fingerprint`


Once you are happy with the deployment, you can log back in and add additional configuration such as Access control, Locks, Alerting etc. in the Azure Container instances section.

# WebCSD Cloud installation

## Azure - Pre-Requisites

Settle on a region you want to host everything on, the following steps should all be created in the same region e.g. `uksouth`.

• Ensure you have the Azure CLI installed - [instructions](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli).

• Ensure you have a subscription - [instructions](https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/create-subscription).

• Ensure you have a resource group - [instructions](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/manage-resource-groups-portal)

## Create a Redis server

Log into the Azure portal and navigate to the following:

a.	Azure Cache for Redis

b.	`Create`

c.	Choose your desired subscription

d.	Choose your desired resource group

e.	Enter a DNS name e.g. `webcsd`

f.	Location of the resource group e.g. `uksouth`

g.	Cache type – subject to pricing, (basic C0 is cheapest - 250MB & no SLA)

h.	`Next: Networking`

i.	`Public Endpoint`

j.	`Review + Create` (will take some time to provision)

## Create a Database server

Log into the Azure portal and navigate to the following:

a.	Azure Database for PostgreSQL flexible servers

b.	`Create`

c.	Choose the same subscription

d.	Choose the same resource group

e.	Enter a DNS name eg `webcsd-db`

f.	Region of the resource group - ensure it is the same

g.	`PostgresSQL version: 14` (latest)

h.	`Workload type: Development` (here you can customise the compute & storage resources)

i.	`Authentication method: PostgreSQL authentication only`

j.	`Admin username: postgres`

k.	`Password`: a secure string, please keep note of this as it will become the environment variable: `<CSD_DB_PASSWORD>`

l.	Confirm the password once more

m.	`Next: Networking`

n.	`Connectivity method: Public access`

o.	For Firewall Rules, ensure you have `Allow public access from any Azure service within Azure to this server` and you can add your public IP address into the firewall to connect to it externally

p.	`Review + create` (will take some time to provision)


## Template configuration setup
Edit the JSON file to apply under the parameters section to fill in the below which need to be replaced.

The variables section denotes all the webcsd images locations and tag versions.

```
<CCDC_LICENSING_CONFIGURATION> = The CCDC license serial
example: la-code;123456-123456-123456-123456-123456-123456;:la-code;123456-123456-123456-123456-123456-123456;

<CSD_CACHE_PASSWORD> = Any password of your choice (needed to connect to redis)
example: saux=Ny^G5L6NT4H!

<CSD_DB_PASSWORD> = The password assigned when creating the database
example: X2%Z#\\[?nDE6RmgCg(1$HzMP

<PRIVATE_REPO_USER> = username of token needed to access the image on the private repository
example: csd-token

<PRIVATE_REPO_PASS> = Password of token needed to access the image on the private repository
example: JkWyXuVZIialulgpqScX6kXgz+FuRKDh5axUNXKAU1+ACTTWRyBE

<LOCATION> = Location of your resource group
example: uksouth

<CONTAINERGROUP_NAME> = Assign a name for the container group of your choice
example: web-csd

```

Please note that the deployment is limited to `4 CPU cores` and `16GB RAM` for all regions which is very minimal, however this may be updated over time - see [documentation](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-region-availability).

The CPU and RAM designations in the JSON file have been split up so that all the total resources are used up optimally.

If you want to remove some services or add in for example a redis container then you will have to update the values proceeding: `memoryInGB:` & `cpu:` ensuring you comply with this regional limit for the container group.

## Deployment
Download the [web-csd.json](https://github.com/ccdc-opensource/on-site-webcsd/blob/main/Cloud-Installation/Azure/web-csd.json) and save it to an appropriate location on your machine, now open a terminal of choice and enter the following:

•`az login` (This will open a webpage that will ask you to authenticate with Microsoft azure)

•`CD <directory-location-of-json>`

•`az deployment group create --resource-group myResourceGroup --template-file filename.json`


Example used:

•`az deployment group create --resource-group webcsd --template-file web-csd.json`

To check the status of the deployment run:

•`az container show --resource-group myResourceGroup --name myContainerGroup --output table`

This will take a few minute to spin up all the containers in your resource group and will be visible on the GUI once completed in the Azure Container instances section. 

To view the log output of a container using the az container logs command.The --container-name argument specifies the container from which to pull logs. In the example below theh
container `ccdc-csd-fingerprint` is used

•`az container logs --resource-group myResourceGroup --name myContainerGroup --container-name ccdc-csd-fingerprint`


Once you are happy with the deployment, you can log back in and add additional configuration such as Access control, Locks, Alerting etc in the Azure Container instances section.

The interface will be reachable on port 80 of the webcsd container.