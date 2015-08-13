# Welcome to oacis_docker wiki!

[Go to Japanese wiki](../wiki/ホーム)

## Introduction

[OACIS](https://github.com/crest-cassia/oacis) is a useful software to manage a lot of simulation jobs. However, the installability of OACIS is not good for the researchers who use Microsoft Windows OS or who are unfamiliar with Linux OS. oacis_docker is developed to improve the installability of OACIS.

## Quick start

  1. Install docker

    [Docker installation page](https://docs.docker.com/installation/) for Linux, Mac OS X, Windows, etc. helps you install docker.

  2. Run start script

    Get the start script form [crest-cassia/oacis_docker](https://github.com/crest-cassia/oacis_docker), and run the start script. If you use boot2docker, you have to login virtual machine before you get and run the start script.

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

    - Linux users can see OACIS top page in `localhost:3000`
    - Mac OS users and Microsoft Windows users can see OACIS top page in `192.168.59.103:3000`. Users can get the ip address of container in which OACIS is running, via `boot2docker ip` command.

## Tips

- [[Tips]] includes usage of oacis_docker in more detail.