Many of the 3rd party solutions that Geneos has an available integration can be deployed via Docker. In this series of pages we will tackle how to install Docker, deploy 3rd party docker images, and how connect to those solutions via Geneos.

Run this command. It will add the official Docker repository, download the latest version of Docker, and install it:

`curl -fsSL https://get.docker.com/ | sh`

After installation has completed, start the Docker daemon:

`sudo systemctl start docker`