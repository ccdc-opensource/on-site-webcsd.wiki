# WebCSD Cloud installation

There are a few ways this can be done, doing this serverless gives us the most flexibility, less configuration, and potentially lower costs.

Guides for other methods may come out in the future, this will touch on some of the differences.

As with any cloud provider, please ensure you have selected the appropriate region i.e. the local region for AWS would be `eu-west-2` and this should be consistent
throughout to ensure services and resources have minimum latency and costs.

Please note some services are only global such as IAM manager so region changes are unnecessary.

## AWS:

For the container cluster setup we will be using ECS (container orchestration tool) with Fargate (serverless compute resource), there will parts where certain permissions are needed, this guide will give you the minimum rights whereas your AWS organisation may have further deny permission policies that need overriding.

Thus any issues with access/permissions will be logged and can be troubleshooted appropriately.

*Please note there are some differences between old and new Console which can be toggled between by pressing the top left button labelled as `New ECS Experience`.

## Prerequisites
The following parameters for the environment variables will need to be eventually added down the line:

```
• <ARN_PRIVATE_REPO_KEY> = Username and password to access the image on the private repository
• <ARN_CSD_CACHE_PASSWORD> = Any password of your choice
• <ARN_CCDC_LICENSING_CONFIGURATION> = The CCDC license serial
```

The Amazon ECS task execution IAM role and rolepolicy are required – please follow headings from [here](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_execution_IAM_role.html)

• **Ensure you have the `AmazonECSTaskExecutionRolePolicy`**

• **Ensure you have the `ecsTaskExecutionRole`**


### 1.	Creating a secret for the private registry credentials


a.	Navigate to AWS secrets Manager page in services

b.	Select `Store a new Secret` on the right hand side

c.	Select `Other type of secret`

d.	Enter the ‘username’ in the first box and the value in the second box

e.	`+ Add row` and repeat the above for ‘password’

f.	Encryption by default is done by ‘aws/secretsmanager’

g.	Select `Next`

h.	Provide an applicable secret name, you can give it a prefix to help sort and find the secret when searching, same with description.

i.	Select `Next` twice (Configuring rotation is optional)

j.	Select `Store`


This should now give you a secret, which you can select and retrieve secret value.

The unique AWS ARN given for this value will be in the form as shown below on the secret page: `arn:aws:secretsmanager:<region>:<account ID>:secret:<secret name ID>`


### 2.	Creating a secure parameter for passwords and licenses

Next you have the option to further add passwords or license keys in AWS systems Manager which can be added in as environment variables in the task definition files later on.

a.	Navigate to AWS systems Manager page in services

b.	On the left hand side select `Parameter Store`

c.	Select `Create parameter` on the right hand side

d.	Enter a parameter name or path, description optional

e.	`Standard tier`

f.	`Type: SecureString`

g.	Default KMS key source from current account

h.	Enter the value of the password or license key in the Value box

i.	Select `Create parameter`


This will now give you a SecureString parameter, it is also possible to use just a standard string.

Unlike the secrets you will not be given an ARN so use:
`arn:aws:ssm:<region>:<account ID>:parameter/<parameter name>`

If the Systems Manager Parameter Store parameter exists in the same AWS Region as the task that you're launching, you can use either the full ARN or name of the secret. If the parameter exists in a different Region then the full ARN must be specified.

Now add in the required IAM permissions for private registry authentication with the appropriate ARN created previously, follow the steps found [here](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_execution_IAM_role.html) in the section: 

• **Required IAM permissions for private registry authentication**


### 3.	Cluster

To setup the ECS Fargate Cluster by going to the Elastic Container Service in AWS and ensure you are on the old console. ensure on the left hand side you are on the “Clusters” section.


a.	On the left hand side you are on the `Clusters` section

b.  Select `Create Cluster`

b.	Select `Networking only` (for Fargate) and Next step

c.	Enter an applicable Cluster name

d.	Make sure that `create VPC` is unticked

- if you want to isolate the service by specifying CIDR block and subnets.   (add subpoint to explain why)

e.	you can add tags for housekeeping to keep track of detail to others what this is used for

f.	Tick `Enable Container Insights` if you want to have high level monitoring of containers on the cluster – more information [here](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/cloudwatch-container-insights.html)

g.	Select Create, this may take a minute or so to create



### 4.	Postgres database

The database is approximately 50gb which surpasses the 20gb limit for an ECS container, therefore we will be using RDS (Aurora) to create a Postgres database which will be highly configurable and fast.

An alternative could be to pull the image onto a larger EC2 container instance or create an EFS to have shared network storage which will be able to store the database. 


a.	Go to the RDS service page on AWS and click on `Databases` on the left hand side

b.	Select `Create database`

c.	In order Select `Standard create`, `Amazon Aurora`, `Amazon Aurora PostgreSQL-Compatible Edition`

d.	This will give you a drop down list of Postgres versions to use, default used will be `13.7`

e.	Select either `Production` or `Dev/Test` as a template depending on use case

f.	DB cluster identifier can be given a name such as ‘webcsd`

g.	Leave Master username as ‘postgres’ and select ‘Auto generate a password’

h.	DB instance class as `Serverless` (v2 as of time of writing). Set the capacity range between something appropriate as this will scale when need e.g. 0.5 to 4 ACUs

i.	Enable Multi-AZ deployment if you want higher availbility, although not required

j.	Don’t connect to an EC2 compute resource & IPv4 networking

k.	Select the VPC that you have your cluster in, and default subnet

l.	Allow public access

m.	Security group can be selected as an existing one or one can be created, ensure that you have `port 5432` allowing for your external IP

n.	`IAM db authentication` can be enabled depending if you want another layer of security

o.	Performance insights can be enabled to gain advanced DB monitoring, however only the first 7 days are free. Note the KMS key ID cannot change once enabled.

p.	Press the `Create database` button at the bottom. *Note this can take 5-10 mins to setup

q.	Make a note of the password given for the database, ensure the Regional cluster and Writer instance come up, this will be your `<ARN CSD_DB_PASSWORD>`

r.	Now in the Databases screen Select the writer instance, this should give your endpoint to connect to `<DB_ENDPOINT_LINK>` = `<dbinstancenameID><region>-2.rds.amazonaws.com`



### 5.	Task Definitions

On the new console, ensure you have selected `Task definitions` within the ECS dashboard to configure the containers.

Task definitions are limited to 10 containers so multiple are needed, also on Fargate due to the networking, the same port cannot be mapped so some services are spread onto different task definitions. 

More information on task definition parameters can be found [here](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_definition_parameters.html)



a.	Open all the webCSD-TD*.json [files](https://github.com/ccdc-opensource/on-site-webcsd/tree/main/Cloud-Installation/AWS/Serverless) in a text editor e.g. notepad++ and use the ‘Ctrl+f’ function to replace -> replace all of the below with the correct data:

```
examples:
• <ARN_PRIVATE_REPO_KEY> = arn:aws:secretsmanager:eu-west-2:123456789123:secret:ccdc-repo-key-YDIl6H
• <ACCOUNT_ID> =  123456789123
• <ARN_CSD_CACHE_PASSWORD> = saux=Ny^G5L6NT4H!
• <ARN_CCDC_LICENSING_CONFIGURATION> = la-code;123456-123456-123456-123456-123456-123456;
• <ARN_CSD_DB_PASSWORD> = 123456789123
• <DB_ENDPOINT_LINK> = webcsd.cluster-c68b0yzppyud.eu-west-2.rds.amazonaws.com
• <LOG_LOCATION> = Cluster-Base
• <AWS_REGION> = eu-west-2
```

b.	Revisit the task definitions in the ECS service dashboard and select `Create a new task definition` and drop down to `Create new task definition with JSON`

c.	Copy in the text/data from `webCSD-TD1.json` into the text box and select Create

d.	Wait for the task definition to be created and repeat for the successive `webCSD-TD*.json` in ascending numerical order where `*` denotes the number



*Please note the task definitions need to be run in chronological order due to dependencies and can always be updated to suit specific needs.


The paramters set for the compute resources can be upgraded to higher units if the user wants better performance.


### 6. Services

We will now have to navigate back to the cluster menu on ECS and either bring up the task definition as a Service.

a.	Under the Services tab, select `Create`

b.	Launch type: `Fargate`

c.	OS: `Linux`

d.	Task definition: `WebCSD-TD*`, `latest revision`

e.	`LATEST` platform version (1.4.0)

f.	Cluster: Current Fargate cluster selected (selected by default)

g.	give an appropriate service name

h.	`Number of tasks: 1` or more to define how many replicas of the containers you want

i.	Deployment type is optional, the default selected is `Rolling update`

j.	Task placement is up to the user, `AZ balanced spread` is recommended if using several availability zones for the subnets

k.	Enable `ECS managed tags` by ticking the box

l.	Select `next`

m.	Select the same VPC and subnets the database and cluster are in (usually default if not specified)

n.	Security group (ensure both `HTTP 80` and `HTTPS 443` are enabled on the inbound rule from anywhere)

o.	`Auto-assign public IP` should be set to `ENABLED`

q.	Load balancing is only applicable to `webCSD-TD6` as `port 80` is exposed, therefore you can assign either an `ALB` or `NLB`

r.	`Service discovery integration` is optional as this uses route 53 to create a namespace for your service allowing it to be discoverable via DNS

s.	Select `Next step`

t.	Set autoscaling is optional, usually Fargate will scale to your demands so this will better define the limits e.g. min/max tasks for more control on availability

u.	Select `Next step`

v.	Select `Create Service`

### 7. Services

You also have the option to run this as a task which will only run the containers once and will not restart them, however this is not recommended.

a.	Under the Tasks tab, select `Run new Task`

b.	Launch type: `Fargate`

c.	OS: `Linux`

d.	Task definition: `WebCSD-TD*`, `latest revision`

e.	`LATEST` platform version (1.4.0)

f.	Cluster: Current Fargate cluster selected (selected by default)

g.	Give this an appropriate task name

h.	Number of tasks: 1 or more to define how many replicas you want

i.	Task Group can be anything e.g. WebCSD. Ensure this is consistent

j.	Select the same VPC and subnets the database and cluster are in (usually default if not specified)

k.	Security group (ensure both `HTTP 80` and `HTTPS 443` are enabled on the inbound rule from anywhere)

l.	`Auto-assign public IP` should be set to `ENABLED`

m.	Enable `ECS managed tags` by ticking the box

n.	Select `Run Task`


You should now have at minimum 16 containers all running their own required images for webcsd, the interface will be reachable on port 80 of the webcsd container.
