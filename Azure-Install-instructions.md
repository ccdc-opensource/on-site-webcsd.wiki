# WebCSD Cloud installation

## Azure - pre-requisites

Settle on a region you want to host everything on, the following steps should all be created in the same region. E.g. ‘UK South’.

• Ensure you have the Azure CLI installed - [instructions](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli).

• Ensure you have a subscription - [instructions](https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/create-subscription).

• Ensure you have a resource group - [instructions](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/manage-resource-groups-portal)

## Create a Redis server

Log into the Azure portal and navigate to the following:

a.	Azure Cache for Redis

b.	Create

c.	Choose subscription

d.	Choose resource group

e.	Enter a DNS name eg ‘webcsd’

f.	Location of the resource group

g.	Cache type – subject to pricing, basic C0 is cheapest 250MB, no SLA)

h.	Next: Networking

i.	Public Endpoint

j.	Review + Create (will take some time)

## Create a Database server

Log into the Azure portal and navigate to the following:

a.	Azure Database for PostgreSQL flexible servers

b.	Create

c.	Choose subscription

d.	Choose resource group

e.	Enter a DNS name eg ‘webcsd-db’

f.	Region of the resource group

g.	PostgresSQL version: 14 (latest)

h.	Workload type: Development (you can edit the compute+storage)

i.	Authentication method: PostgreSQL authentication only

j.	Admin username: postgres

k.	Password: a secure string, please keep note of this it will become the environment variable: `<CSD_DB_PASSWORD>`

l.	Confirm password once more

m.	Next: Networking

n.	Connectivity method: Public access

o.	For Firewall Rules, ensure you have ‘Allow public access from any Azure service within Azure to this server’ and you can add your public IP address into the firewall to connect to it externally

p.	Review + create (will take some time)


## Edit the JSON file to apply under parameters:
Edit the json file to apply under the parameters section to fill in the below which need to be replaced.

The variables section denotes all the webcsd images locations and tag versions.

```
<CCDC_LICENSING_CONFIGURATION> = The CCDC license serial

<CSD_CACHE_PASSWORD> = Any password of your choice (needed to connect to redis)

<CSD_DB_PASSWORD> = The password assigned when creating the database

<PRIVATE_REPO_USER> = username of token needed to access the image on the private repository

<PRIVATE_REPO_PASS> = Password of token needed to access the image on the private repository

<LOCATION> = Location of your resource group e.g. uksouth

<CONTAINERGROUP_NAME> = Assign a name for the container group of your choice
```

Please note that the deployment is limited to 4 CPU cores and 16GB ram which is very minimal.

The CPU and RAM designations in the JSON file have been split up so that all the total resources are used up optimally. If you want to remove some services or add in for example a redis container then you will have to update the values: "memoryInGB:" & “cpu:” ensuring you comply with this regional limit for the container group.

Download the web-csd.json and save it to an appropriate location, wow open a terminal of choice and enter the following:
az login
	This will open a webpage that will ask you to authenticate with Microsoft azure
CD “<directory-location-of-json>”
az deployment group create --resource-group myResourceGroup --template-file filename.json
example:  
az deployment group create --resource-group webcsd --template-file web-csd.json
to check the status of the deployment run:
az container show --resource-group myResourceGroup --name myContainerGroup --output table
This will take a few minute to spin up all the containers in your resource group and will be visible on the GUI once completed in the Azure Container instances section. 

View the log output of a container using the az container logs command. The --container-name argument specifies the container from which to pull logs. In this example, the aci-tutorial-app container is specified.
az container logs --resource-group myResourceGroup --name myContainerGroup --container-name aci-tutorial-app
To see the logs for the sidecar container, run a similar command specifying the aci-tutorial-sidecar container.
az container logs --resource-group myResourceGroup --name myContainerGroup --container-name aci-tutorial-sidecar

Once you are happy with the deployment, you can log back in and add additional configuration such as Access control, Locks, Alerting etc in the Azure Container instances section.
