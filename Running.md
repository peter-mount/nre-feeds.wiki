There's plenty of ways you can run the images which is described else where, but these are the basic commands to deploy the microservices within docker.

**Note:** These examples are valid for both amd64 or arm64v8 based servers, there's no changes required for either of those platforms!

## configuration

The examples below expect the following:
* $CONFIG - the absolute path on the docker host of the config.yaml file, e.g. /usr/local/etc/config.yaml
* $DATABSE - the absolute path on the docker host of where the database files will be stored, e.g. /usr/local/database
* latest - use the development build. For production you are advised to use a versioned build rather than the bleeding edge build which can be broken!

These examples also presume you are using traefik. If you are not then don't use the lines containing _-l traefik_ in them.

If you are, then the Host: rule should match the hostname in the services section of config.yaml and the traefik.port should match that in the server section if you have changed it.

# darwinref

    docker run -d \
      --restart=always \
      -l traefik.backend=ref \
      -l traefik.docker.network=bridge \
      -l traefik.frontend.rule=Host:ref.example.com \
      -l traefik.enable=true \
      -l traefik.port=80 \
      -v $CONFIG:/config.yaml:ro \
      -v $WORKSPACE:/database \
      area51/nre-feeds:darwinref-latest

# darwintt

    docker run -d \
      --restart=always \
      -l traefik.backend=ref \
      -l traefik.docker.network=bridge \
      -l traefik.frontend.rule=Host:timetable.example.com \
      -l traefik.enable=true \
      -l traefik.port=80 \
      -v $CONFIG:/config.yaml:ro \
      -v $WORKSPACE:/database \
      area51/nre-feeds:darwintt-latest

# darwind3

    docker run -d \
      --restart=always \
      -l traefik.backend=ref \
      -l traefik.docker.network=bridge \
      -l traefik.frontend.rule=Host:d3.example.com \
      -l traefik.enable=true \
      -l traefik.port=80 \
      -v $CONFIG:/config.yaml:ro \
      -v $WORKSPACE:/database \
      area51/nre-feeds:darwind3-latest

# ldb

    docker run -d \
      --restart=always \
      -l traefik.backend=ref \
      -l traefik.docker.network=bridge \
      -l traefik.frontend.rule=Host:ldb.example.com \
      -l traefik.enable=true \
      -l traefik.port=80 \
      -v $CONFIG:/config.yaml:ro \
      -v $WORKSPACE:/database \
      area51/nre-feeds:darwinref-latest
