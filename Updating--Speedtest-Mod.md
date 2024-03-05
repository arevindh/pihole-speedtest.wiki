This is `(Re)install Latest` in the web interface.

> **Docker Note**
> You will need to rebuild the image without cache if there's a new official Pi-hole release that you want to get.

<details>
<summary><strong>Via the Shell</strong></summary>

The same as the above command, but also runs Pi-hole's update if not in Docker.

    curl -sSLN https://github.com/arevindh/pi-hole/raw/master/advanced/Scripts/speedtestmod/mod.sh | sudo bash -s up

</details>

<details>
<summary><strong>Docker Compose</strong></summary>

You can use the button or the shell, or rebuild the image without cache, for example:

    docker compose down; docker compose build --no-cache; docker compose up -d

</details>