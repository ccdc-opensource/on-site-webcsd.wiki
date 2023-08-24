**If you need to run using a different port than 80 please ensure you are running version 3.0.0 or later**.

By default the WebCSD services are configured to run using port 80 for all inter-service communication. This is controlled by the WEBCSD_PORT variable in your .env file from version 3.0.0 onwards, this variable is required and an example can be found in the sample.env file which is set to port 80.

If you require the WebCSD services to run under different ports please update the WEBCSD_PORT variable in the .env file. This will then be used in the following yml file `docker-compose.port-configuration.yml` to override the default port (80). 

Please run the following command when starting up On-Site WebCSD:
```
docker-compose -f docker-compose.yml -f docker-compose.port-configuration.yml up -d
```

Or you can append -f docker-compose.port-configuration.yml into your start up command.