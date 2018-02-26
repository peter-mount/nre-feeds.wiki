The following image shows the overall architecture of the nre-feeds, showing how they relate to each other and the flow of data between them.
[[images/nre-feeds-architecture.png]]
* Services in green are the remote NREOD D3 feeds
* Services in orange are external, one connects to the NREOD PushPort feed and feeds into RabbitMQ, the other is RabbitMQ itself.
* Services in blue are the microservices.
* Not shown here is Traefik which exposes the services to the world via https.
