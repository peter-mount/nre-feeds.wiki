The main configuration for all of the microservices is the config.yaml file.

In the repo there's a copy called config-example.yaml which you can use as a guide but this page describes all options.

The file is broken up into multiple sections, most are optional and best to leave them as is.

## ftp
The _ftp_ section defines details on accessing the NREOD ftp server and used by the reference microservices darwinref & darwintt.

    ftp:
      enabled: true
      password: "your password"
      schedule: "0 30 2-6 * * *"

| property | type | required | description |
| :------- | :--: | :------: | :---------- |
| enabled | boolean | yes | If this is not set to true then the ftp server will not be used |
| server | string | no | The remote server, defaults to "datafeeds.nationalrail.co.uk:21" |
| user | string | no | The ftp user, defaults to "ftpuser" |
| password | string | yes | The password as provided by the nre data portal" |
| schedule | string | no | The schedule to use to look for updates |

Note: The schedule "0 30 2-6 * * *" is the one I use. This will check the ftp server at half past the hour between 2 & 6 am every day.

# rabbitmq

This defines the connection to RabbitMQ, used by the darwind3 and ldb microservices.

    rabbitmq:
      url: amqp://user:pass@rabbit.example.com
      connectionName: LDB Departure Boards

| property | type | required | description |
| :------- | :--: | :------: | :---------- |
| url | string | yes | The connection string to connect to your RabbitMQ server |
| connectionName | string | no | Label's the connection within RabbitMQ's management plugin |

