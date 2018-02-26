# Building locally

To aid development & testing there's a shell script in the project root called **build.sh**. You can run this command to build each microservice:

## syntax
    ./build.sh _imageName_ _microservice_ _platform_ _version_

* imageName The image name to create locally, usually I use _test_
* microservice The service to build, one of darwinref, darwintt, darwind3 or ldb
* platform The architecture to build, one of amd64 or arm64v8 - usually match that of your development environment.
* version The version to build, usually just use _latest_

Running this command will build an image locally called _imageName_:_microservice_-_platform_-_version_

# Jenkins build
