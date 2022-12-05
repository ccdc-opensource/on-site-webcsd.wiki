# Contact support

If you experience any difficulties with installing or using On-Site WebCSD, please contact our support team at support@ccdc.cam.ac.uk who will be happy to assist you.

# Providing feedback

If you would like to provide some feedback our support team would be happy to hear from you at the above email address.

# Offline Installation

This release will be only available online, if this is a problem please contact us. In the future we plan on supporting offline installs.

# Troubleshooting

## How can I check which version of the images I am currently running?

```sh
docker-compose images
```

## Rollback in case of Update failure

If an update fails and you need to revert to the previous working version, follow the instructions in the [Updates](https://github.com/ccdc-opensource/on-site-webcsd#updates) section with the `<specific release tag>` set to the previous version.

## Viewing logs

To view the container logs, use the following command:

```sh
docker logs [OPTIONS] <CONTAINER>
```

For a list of containers, use the following command:

```sh
docker-compose ps
```

For more information see the Docker documentation: https://docs.docker.com/engine/reference/commandline/logs/

## Unable to download current entry as cif or pdb file if CSD database is selected

This is an issue in version 1.0.0. 

You will still be able to download current entry as cif or pdb for in-house structures, providing the CSD Database is not selected when performing the search.

## While the docker login command works I am unable to pull docker images and receive an error

If you receive an error like

`ERROR: pull access denied for //ccdcrepository.azurecr.io/onsite/csd-database, repository does not exist or may require 'docker login': denied: requested access to the resource is denied"`

but the docker login command was successful then it is likely that you are using the _main_ branch rather than a _release_. Please ensure you use the latest official release from https://github.com/ccdc-opensource/on-site-webcsd/releases.
