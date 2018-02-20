go library &amp; suite of microservices for handling the NRE DarwinD3 feeds

The main purpose of this project is to consume the feeds provided by National Rail Enquiries in real time and expose that information as a REST service which can be consumed by a client, usually a website.

https://departureboards.mobi/ is an example of one of these clients.

## Microservices

The project is split currently into 4 individual microservices, each in it's own container.

* darwinref handles the reference feed and provides access to data that doesn't change often, including stations, locations, train operators etc.
* darwintt handles the daily timetable feed
* darwind3 handles the real time feed which includes currently running trains and forecasts of their arrival times & delays.
* ldb provides a departure board service allowing the current status to be shown per station.

## Build Status

The builds are available for both AMD64 and ARM64v8 processors with optionally ARM32v7 if requested.

### latest
This is the current build status of the latest (master branch) images.

The format for these images is **area51/nre-feeds:{microservice}-{arch}-latest**, e.g. area51/nre-feeds:darwinref-amd64-latest

| Microservice | amd64 | arm64v8 |
| :----------: | ----- | ------- |
| darwinref | [![Build Status](http://jenkins.area51.onl/buildStatus/icon?job=UKRail/NRE-Feeds/arch=amd64,label=Dev_AMD64_Amsterdam,microservice=darwinref)](http://jenkins.area51.onl/job/UKRail/NRE-Feeds/arch=amd64,label=Dev_AMD64_Amsterdam,microservice=darwinref) | [![Build Status](http://jenkins.area51.onl/buildStatus/icon?job=UKRail/NRE-Feeds/arch=arm64v8,label=Dev_AMD64_Amsterdam,microservice=darwinref)](http://jenkins.area51.onl/job/UKRail/NRE-Feeds/arch=arm64v8,label=Dev_AMD64_Amsterdam,microservice=darwinref)
| darwintt | [![Build Status](http://jenkins.area51.onl/buildStatus/icon?job=UKRail/NRE-Feeds/arch=amd64,label=Dev_AMD64_Amsterdam,microservice=darwintt)](http://jenkins.area51.onl/job/UKRail/NRE-Feeds/arch=amd64,label=Dev_AMD64_Amsterdam,microservice=darwintt) | [![Build Status](http://jenkins.area51.onl/buildStatus/icon?job=UKRail/NRE-Feeds/arch=arm64v8,label=Dev_AMD64_Amsterdam,microservice=darwintt)](http://jenkins.area51.onl/job/UKRail/NRE-Feeds/arch=arm64v8,label=Dev_AMD64_Amsterdam,microservice=darwintt)
| darwind3 | [![Build Status](http://jenkins.area51.onl/buildStatus/icon?job=UKRail/NRE-Feeds/arch=amd64,label=Dev_AMD64_Amsterdam,microservice=darwind3)](http://jenkins.area51.onl/job/UKRail/NRE-Feeds/arch=amd64,label=Dev_AMD64_Amsterdam,microservice=darwind3) | [![Build Status](http://jenkins.area51.onl/buildStatus/icon?job=UKRail/NRE-Feeds/arch=arm64v8,label=Dev_AMD64_Amsterdam,microservice=darwind3)](http://jenkins.area51.onl/job/UKRail/NRE-Feeds/arch=arm64v8,label=Dev_AMD64_Amsterdam,microservice=darwind3)
| ldb | [![Build Status](http://jenkins.area51.onl/buildStatus/icon?job=UKRail/NRE-Feeds/arch=amd64,label=Dev_AMD64_Amsterdam,microservice=ldb)](http://jenkins.area51.onl/job/UKRail/NRE-Feeds/arch=amd64,label=Dev_AMD64_Amsterdam,microservice=ldb) | [![Build Status](http://jenkins.area51.onl/buildStatus/icon?job=UKRail/NRE-Feeds/arch=arm64v8,label=Dev_AMD64_Amsterdam,microservice=ldb)](http://jenkins.area51.onl/job/UKRail/NRE-Feeds/arch=arm64v8,label=Dev_AMD64_Amsterdam,microservice=ldb)
