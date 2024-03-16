To install (or reinstall) the latest version of the Mod and only the Mod, please use our Mod Script, which automates the process of swapping Pi-hole's repos to our modded ones and ensures this is done efficiently. For information about running Pi-hole in Docker, including a Compose example, please refer to the official [repo](https://github.com/pi-hole/docker-pi-hole/) and [docs](https://docs.pi-hole.net/).

> **Docker Note**
> Please wait a minute after installing until you start looking for issues.

<details>
<summary><strong>Via the Shell</strong></summary>

You can just pipe to bash! If you're using Docker, you'll need to run this command in the container (after every rebuild -- use Compose).

    curl -sSLN https://github.com/arevindh/pi-hole/raw/master/advanced/Scripts/speedtestmod/mod.sh | sudo bash

</details>

<details>
<summary><strong>Docker Compose</strong></summary>

Replace `image: pihole/pihole:latest` with the following in your `compose.yml`, then rebuild without cache.

    build:
        dockerfile_inline: |
            FROM pihole/pihole:latest
            RUN curl -sSLN https://github.com/arevindh/pi-hole/raw/master/advanced/Scripts/speedtestmod/mod.sh | sudo bash

</details>