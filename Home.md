# Welcome to the oacis_docker wiki!

## Usage

  - An introduction to start OACIS with docker virtual environment

  1. Install docker

    - [Docker installation page](https://docs.docker.com/installation/) for Ubuntu, Mac OS X, Windows, etc. helps you install docker.

  2. Start OACIS container

    - Get the start script form [crest-cassia/oacis_docker](https://github.com/crest-cassia/oacis_docker), and run the start script. If you use boost2docker, you have to login virtual machine before you get and run the start script.

    ```sh
    git clone https://github.com/crest-cassia/oacis_docker ~/work/oacis_docker
    cd /path/to/YOUR_PROJECT_ROOT_DIRECTORY
    ~/work/oacis_docker/bin/run_oacis_docker.sh PROJECT_NAME 3000
    ```
    - You can see that OACIS processes are running in the container.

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

    - Note: When a new container is created, a pair of ssh keys is automatically generated if `/home/oaics/.ssh/id_rsa` and `/home/oacis/.ssh/id_rsa.pub` are missing.

  3. Access the page of OACIS from your local machine

    - You can see OACIS web interface via a web browser `http://localhost:3000`.

## Tips

  - Securing OAICS docker and securing docker

    - In considering securing OACIS docker, there is a serious risk that OACIS docker is taken over via OACIS web browser interface. If OACIS docker is taken over by a person with harmful intent, the person can run any command in the container as if the person was `oacis` user. However this risk is in running OACIS on your local machine too. [OACIS wiki installation](https://github.com/crest-cassia/oacis/wiki/Installation) refers the risk and setting up firewall for your local machine is recommended. (Note: `oacis` user in the container can not run commands in your local machine but can run commands in the container. Therefore, OACIS docker may keep your local machine secure.)

    - In considering securing docker, there are three major areas to consider when reviewing [Docker security](https://docs.docker.com/articles/security/):

      * the intrinsic security of containers, as implemented by kernel namespaces and cgroups;
      * the attack surface of the Docker daemon itself;
      * the "hardening" security features of the kernel and how they interact with containers.

      In each area, docker committee is going to discuss and develop countermeasures. However it still is a bit useful to discuss securing docker. 

      - If you are not administrator of your machine, you should not use docker. Docker daemon is started by `root` in docker version 1.3. It means that every docker users are administrator of the system, and no administrator users can not run docker command in default settings. However it is possible to allow general users to run docker command though general users usually can not set up their security by them selves. Therefore, it is not recommended to allow general users to run OACIS docker.

  - Shared directories between your local machine and OACIS container

    - When a new project is created by running `./bin/run_oacis_docker.sh`, the following directories automatically created. `db`, `Result_development`, `work` and `.ssh` are shared directories between your local machine and the container. `db` is mounted on `/home/oacis/db` in the container and it contains MongoDB data file. `Result_development` is mounted on `/home/acis/oaics/public/Result_development` in the container and it contains simulation results. `work` is mounted on `/home/oacis/work` in the container and it contains your files like data files, configuration files, scripts. You can refer your files in the container. `.ssh` is mounted on `/home/oacis/.ssh` and it contains ssh keys and ssh configuration files like `id_rsa`, `id_rsa.pub` and `ssh_config`.
      * ./PROJECT_NAME
      * ./PROJECT_NAME/db                 (shared with /home/oacis/db for use in MongoDB)
      * ./PROJECT_NAME/Result_development (shared with /home/oacis/oaics/public/Result_development for use to store simulation results)
      * ./PROJECT_NAME/work               (shared with /home/oacis/work for temporary use)
      * ./PROJECT_NAME/.ssh               (shared with /home/oacis/.ssh for use to store ssh keys and ssh configurations.)

    - Note: Any files which is not placed in the shared directories are deleted when the container is stopped. Move your necessary files in the shared directory `/home/oacis/work` before you stop the docker container. (e.g. /home/oacis/time.txt is not in shared directories and the file is deleted when the container is stopped.)

  - Copying files from local machine to the container

    - `./PROJECT_NAME/work` directory in your local machine and `/home/oacis/work` directory in the container are shared and you can put files on shared directory to copy your files to the container.
    - Note: You can create, move and delete any files in `./PROJECT_NAME/work` even when no container is running.

  - Running a simulation in a remote host

    - You can access OACIS web interface as if OACIS was running in your local machine.
    - Wow!, there is no special settings.
    - To learn a minimum usage of OACIS, see OACIS wiki [Minimum Usage](https://github.com/crest-cassia/oacis/wiki/Minimum-Usage).

  - Running a simulation in the container
 
    - Prepare your executable like simulator.out in `/home/oacis/work`.
    - Create a new Host via a web browser with the following settings.

      ```sh
      Name=localhost
      Hostname=localhost
      Status=enabled
      User=oacis
      Port=22
      SSH\ key=~/.ssh/id_rsa
      Scheduler type=none
      Work base directory=~/work/oaics__work__ # set work directory in shared directory
      Mounted work base directory=
      Maximum number of jobs=1 # you can change this value
      Polling interval=60
      MPI procs=1 # you can change this value
      OMP threads=1  # you can change this value
      ```

    - Create a new simulator which has {Executable_on: "localhost"} and which has {Command: `~/work/simulator.out`}.

  - Installing additional packages via apt

    - You can login your container by running `docker exec` command. And then you can install pagages bia apt like the following line.

      ```sh
      #run docker exec in your machine
      docker exec OACIS-Sample_Simulator -it /bin/bash

      #login as root in the container
      apt-get update; apt-get install -y vim python-matplotlib; apt-get clean
      exit
      ```

      - Note: Installed packages are deleted when the container is stopped.

    - You can build a new docker image with your packages.

    1. You can get Dockerfile template from [oacis_docker](https://github.com/crest-cassia/oacis_docker) and you can edit it to install your packages.

      ```diff
      USER root
      #Setting up packages for analyzers
      #You can add any packages.
      - RUN apt-get update && apt-get install -y r-base gnuplot
      + RUN apt-get update && apt-get install -y r-base gnuplot vim python-matplotlib
      #Clean up
      RUN apt-get clean
      ```

    2. Docker image is created by running docker build command.
      ```sh
      #docker build -t REPOSITORY[:TAG] /path/to/Dockerfile
      docker build -t oacis:modified ./
      ```

    3. Before starting a new conainer, change OACIS image to your image in `./bin/run_oacis_docker.sh`.
      ```diff
      - OACIS_IMAGE="takeshiuchitane/oacis:Development"
      + OACIS_IMAGE="oacis:modified"
      ```

  - Cloning existing simulator on another host

    - Make a backup for DB and simulation result files in another host. See [OACIS wiki Backup and Restor](https://github.com/crest-cassia/oacis/wiki/Backup-and-Restore).
    - Run a new container for the existing project to create shared directories. Then stop the container (run `exit`).

      ```sh
      cd /path/to/YOUR_PROJECT_ROOT_DIRECTORY
      /path/to/oacis_docker/bin/run_oacis_docker.sh EXISTING_PROJECT 3000 # shared directories are created
      # stop the container via running exit
      ```

    - Put the backup DB_data in `./EXISTING_PROJECT/work` and put the backup simulation result files in `./EXISTING_PROJECT/Result_development`.
    - Run a new container for the existing project again to restore DB and files.
    - Restore DB in the container by running the following command.

      ```sh
      mongorestore --db oacis_development /home/oacis/work/dump/oacis_development
      ```