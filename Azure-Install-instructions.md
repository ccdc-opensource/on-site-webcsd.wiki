Ensure you have the Azure CLI installed (https://learn.microsoft.com/en-us/cli/azure/install-azure-cli)
Settle on a region you want to host everything on, the following steps should all be created in the same region. E.g. ‘UK South’.
Ensure you have a subscription: https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/create-subscription

Ensure you have a resource group, otherwise create one:
https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/manage-resource-groups-portal

create redis server:
•	Azure Cache for Redis
•	Create
•	Choose subscription
•	Choose resource group
•	Enter a DNS name eg ‘webcsd’
•	Location of the resource group
•	Cache type – subject to pricing, basic C0 is cheapest 250MB, no SLA)
•	Next: Networking
•	Public Endpoint
•	Review + Create (will take some time)

create database:
•	Azure Database for PostgreSQL flexible servers
•	Create
•	Choose subscription
•	Choose resource group
•	Enter a DNS name eg ‘webcsd-db’
•	Region of the resource group
•	PostgresSQL version: 14
•	Workload type: Development (you can edit the compute+storage)
•	Authentication method: PostgreSQL authentication only
•	Admin username: postgres
•	Password: a secure string, please keep note of this it will become the environment variable: CSD_DB_PASSWORD
•	Confirm password once more
•	Next: Networking
•	Connectivity method: Public access
•	For Firewall Rules, ensure you have ‘Allow public access from any Azure service within Azure to this server’ and you can add your public IP address into the firewall to connect to it externally
•	Review + create (will take some time)
edit the json file to apply under parameters:
CCDC_LICENSING_CONFIGURATION
OrderedCachePassword
CSD_DB_PASSWORD
repo_token
location e.g. uksouth
edit the json file to apply under variables to edit all the webcsd images and tag versions
please note that the deployment is limited to 4 CPU cores and 16gb ram which is very minimal. The CPU and RAM designations in the JSON file have been split up so that all the total resources are used up optimally. If you want to remove some services or add in for example a redis container then you will have to update the values: "memoryInGB:" & “cpu:” ensuring you comply with this regional limit for the container group.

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
