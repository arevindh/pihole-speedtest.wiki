The Mod and only the Mod will be removed. The database will be preserved if it's not empty, but its backup will be deleted; be careful when uninstalling and clearing history.

> **Docker Note**
> We recommend using the button in settings.

<details>
<summary><strong>Via the Shell</strong></summary>

You guessed it:

    curl -sSLN https://github.com/arevindh/pi-hole/raw/master/advanced/Scripts/speedtestmod/mod.sh | sudo bash -s un

</details>

<details>
<summary><strong>Docker Compose</strong></summary>

First use the button in settings, or the shell if you so choose, then revert the `build` back to an `image` so the Mod doesn't reinstall on the next rebuild. You can also comment out the `RUN` line:

    build:
        dockerfile_inline: FROM pihole/pihole:latest
            # RUN curl -sSLN ...

</details>