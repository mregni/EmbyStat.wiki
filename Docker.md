## Link
Full docker hub page can be found [here](https://hub.docker.com/r/uping/embystat/)

## Run
Use following command to create the EmbyStat docker image. 

`docker run -p <port>:80 uping/embystat:<tag>`

## Tags
### Windows amd64
For Docker on Windows you have 3 tags to choice from. Most of the time you will want to run the `latest-win` tag.
* `latest-win` (most recommended tag)
* `beta-win` (more stable release, but still not production ready)
* `nightly-win` (very unstable nightly builds, may create a black hole when running)

These images are based on the [`microsoft/aspnetcore:2.0-nanoserver-1709`](https://hub.docker.com/r/microsoft/aspnetcore/) image. You can find the docker file [here](https://github.com/mregni/EmbyStat/blob/master/Dockerfile-win)

### Linux amd64
* `latest-linux` (most recommended tag)
* `beta-linux` (more stable release, but still not production ready)
* `nightly-linux` (very unstable nightly builds)

These images are based on the [`microsoft/aspnetcore:2.0-jessie`](https://hub.docker.com/r/microsoft/aspnetcore/) image. You can find the docker file [here](https://github.com/mregni/EmbyStat/blob/master/Dockerfile-linux)