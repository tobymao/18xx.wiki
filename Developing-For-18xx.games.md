## Getting Started
Set up your development environment using the information in [DEVELOPMENT.md](https://github.com/tobymao/18xx/blob/master/DEVELOPMENT.md)

Source of JSON for new games: [18xx-maker](https://github.com/18xx-maker/games/find/master)

### Developing on Windows

This section will show you how to setup a development environment on Windows using the Windows Subsystem for Linux (WSL).

#### Core tools

First, install WSL 2 using this [guide](https://docs.microsoft.com/en-us/windows/wsl/install-win10).

Next, install Docker Desktop and configure it to use WSL 2 by following this [guide](https://docs.docker.com/docker-for-windows/wsl/).

At this point, you can develop directly in your preferred Linux distro or in VSCode using the "Remote - WSL" extension.

#### Modifications for Postgres

The Postgres image will not work out of the box. Docker Desktop for Windows expects the path for volumes to be /c/<path to code>; however, by default, WSL uses /mnt/c/<path to code>. Nick Janetakis has an excellent [guide](https://nickjanetakis.com/blog/setting-up-docker-for-windows-and-wsl-to-work-flawlessly#ensure-volume-mounts-work) on how to resolve this. Also, it is very important that you use an absolute path to the hard drive when building and running the docker images; not your default Linux home directory (e.g. use /c/code and not /home/username).

Finally, db/Dockerfile contains commands to create a db user. The chown command will generate an error in the Windows environment, which causes the db image to prematurely exit. Thankfully, the db user is not needed to run in the Windows environment. Simply remove the following lines from the Dockerfile.

```
# use uid 1000 to (hopefully) match host user (ie, you)
RUN useradd --uid 1000 --user-group --create-home --home-dir /home/db db

RUN chown db:db /var/lib/postgresql/data && \
    chown db:db /var/run/postgresql

USER db:db</code>
```

Note: There may be a fix for the chown issue that does not require modifications to the Dockerfile, but this has not been investigated further.

## Architecture of Design
### Backend - `lib/engine/`

### Frontend (UI) - `assets/app/`

## Submitting Edits

* Make sure you run `docker-compose exec rake` before submitting your PR
* To automatically fix Rubocop violations: `docker-compose exec rack rubocop -a`

## Testing

* To access a pre-alpha game, use `?all` in URL [e.g. `http://localhost:9292/new_game?all`]

## Troubleshooting

### Weird messages after updating code
Delete `public/assets/deps.js` and rerun [either open any .rb-file and save to trigger a rerun or `make dev_up_b`]
### Docker Make not working
`ERROR: Couldn't connect to Docker daemon at http+docker://localhost - is it running?`
1. Try running with `sudo` or adding the user to the docker group (+ logout/-in)
2. Try running `systemctl start docker`
### Browser not seeing updated code
You need to completely clear the browser's cache. On Chrome: `<ctrl><shift>R`