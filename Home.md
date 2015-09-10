# Welcome to oacis_docker wiki!

[Go to Japanese wiki](../wiki/ホーム)

## Introduction

[OACIS](https://github.com/crest-cassia/oacis) is an useful software to manage a lot of simulation jobs. However, the installability of OACIS may not be good for the researchers who use Microsoft Windows OS or who are unfamiliar with Linux OS. oacis_docker is developed to help such researchers start using OACIS.

## Quick start

  1. Install docker

    [Docker installation page](https://docs.docker.com/installation/) for Linux, Mac OS X, Windows, etc. helps you install docker.

  2. Get and run a start script

    Get a start script form [crest-cassia/oacis_docker](https://github.com/crest-cassia/oacis_docker), and run the start script. If you are Microsoft Windows users, before you get and run the start script, you have to start `Docker Quickstart Terminal` and make sure that `git --version` command and `docker info` command are available.

    ```sh
    git clone https://github.com/crest-cassia/oacis_docker ~/work/oacis_docker
    cd /path/to/YOUR_PROJECT_ROOT_DIRECTORY
    ~/work/oacis_docker/bin/start.sh PROJECT_NAME 3000
    ```

    You can see that OACIS processes are running in the container like the following lines.

      ```sh
      updating schema...
      Progress ============================================================ 100% (0/0)
      Progress ============================================================ 100% (0/0)
      Progress ============================================================ 100% (0/0)
      bundle exec rails s -d -b 0.0.0.0
      => Booting Thin
      => Rails 4.2.0 application starting in production on http://0.0.0.0:3000
      => Run `rails server -h` for more startup options
      JobWorker started.
      AnalyzerWorker started.
      ServiceWorker started.
      oacis@86d74429c4fc:~$
      ```
  3. You can access OACIS via a web browser

    - Linux users can access OACIS web page at `localhost:3000`.
    - Mac OS users and Microsoft Windows users can access OACIS web page at `192.168.99.100:3000` instead of `localhost:3000`.
        - Accentual ip address is shown in `Docker Quickstart Terminal` for Microsoft Windows users.
        ![docker_tool_ip](https://github.com/crest-cassia/oacis_docker/wiki/images/docker_tool_ip.png)

## Tips

- [[Tips]] includes usages of oacis_docker in more detail.