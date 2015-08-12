# Welcome to oacis_docker wiki!

[Go to Japanese wiki](../wiki/ホーム)

## Introduction

[OACIS](https://github.com/crest-cassia/oacis) is a useful software to manage a lot of simulation jobs. However, the installability of OACIS is not good for the researchers who use Microsoft Windows OS or who are unfamiliar with Linux OS. oacis_docker is developed to improve the installability of OACIS.

## Quick start

  1. Install docker

    [Docker installation page](https://docs.docker.com/installation/) for Linux, Mac OS X, Windows, etc. helps you install docker.
    Before installing docker, you should activate Intel-VT or AMD-V on BIOS. (system reboot is required.)

  2. Run start script

    Get the start script form [crest-cassia/oacis_docker](https://github.com/crest-cassia/oacis_docker), and run the start script. If you use boot2docker, you have to login virtual machine before you get and run the start script.

    ```sh
    /path/to/oacis_docker/bin/run_oacis_docker.sh YOUR_PROJECT_NAME PORT
    ```

    You can see that OACIS processes are running in the container like the following lines.

      ```sh
      updating schema...
      Progress ============================================================ 100% (0/0)
      Progress ============================================================ 100% (0/0)
      Progress ============================================================ 100% (0/0)
      bundle exec rails s -d
      => Booting Thin
      => Rails 3.2.17 application starting in development on http://0.0.0.0:3000
      JobWorker started.
      AnalyzerWorker started.
      ServiceWorker started.
      oacis@86d74429c4fc:~$
      ```
  3. You can access OACIS via a web browser

    - Linux users can see OACIS top page in `localhost:3000`
    - Mac OS users and Microsoft Windows users can see OACIS top page in `192.168.59.103:3000`. Users can get the ip address of container in which OACIS is running, via `boot2docker ip` command.

### Advantages in using oacis_docker

  Running OACIS on virtual environments ensures safe performance but users have to set up virtual environments before running OACIS. Using docker, users can get the following advantages.

  1. Easy set up virtual environment

    - Installing docker is easy in Linux, Microsoft Windows and Mac

  2. Easy start OACIS

    - There is a routine to start OACIS on docker. This is because that we can prepare run script which is written in a same manner. 

  3. Easy management

    1. Updating OACIS is not required: The start script automatically check and get the latest OACIS image.
    2. Sharing a direcotry `work`: users can access `work` directory both from host machine and from container. 
    3. Making a backup: The script makes a back of simulation data after you finish using the container.

oacis_dockerを使う利点

## Tips

- [[Tips]] includes usage of oacis_docker in more detail.