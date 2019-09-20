## Link
Full docker hub page can be found [here](https://hub.docker.com/r/uping/embystat/)

## Run
Use the following command to create the EmbyStat docker image. 

`docker run -p <port>:6555 -v <hostpath>:/app/config uping/embystat:<tag>`

## Tags
* `latest` (most recommended tag, NOT YET DEPLOYED)
* `beta` (more stable release, but still not production ready)
* `nightly` (very unstable nightly builds, may create a black hole when running)

Tags are multi-architecture tags, meaning docker will download the correct docker container for your OS.

### Windows x64
The Windows images are based on the [`microsoft/aspnetcore:2.0-nanoserver-1709`](https://hub.docker.com/r/microsoft/aspnetcore/) image. You can find the docker file [here](https://github.com/mregni/EmbyStat/blob/develop/win.dockerfile)

### Ubuntu x64
The Linux images are based on the [`microsoft/dotnet:2.2.1-runtime`](https://hub.docker.com/r/microsoft/aspnetcore/) image. You can find the docker file [here](https://github.com/mregni/EmbyStat/blob/develop/linux.dockerfile)

## Volumes
The following volumes can be mounted so files can be accessed locally
- /app/config

## Issues
When you find a bug or have a feature request please go to [github](https://github.com/mregni/EmbyStat/issues) and create a new issue.