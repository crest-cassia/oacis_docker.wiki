## Tips

- [Securing oacis_docker and securing docker](#secure)
- [Running your simulation jobs in a remote host](#run_remote_jobs)
- [Running your simulation jobs in the container](#run_local_jobs)
- [Automatic making a backup (Shared directories)](#shared_dir)
- [Moving files between host machine and the container](#copy_file)
- [Installing additional packages on oacis_docker](#install_package)
- [Building a new docker image with your packages](#build_docker_image)
- [Cloning existing simulators on your host to oacis_docker](#clone_project)

### <a name="secure"> Securing oacis_docker and securing docker

- In considering securing oacis_docker, there is a serious risk that oacis_docker is taken over via OACIS web browser interface. If OACIS docker is taken over by a person with harmful intent, the person can run any command in the virtual environment (called container). However this risk is in running OACIS on your local machine too. [OACIS wiki installation](https://github.com/crest-cassia/oacis/wiki/Installation) refers the risk and setting up firewall for your local machine is recommended. (Note: The user with harmful intent in the container can not run any commands in your host machine but can use your machine resources. Therefore, OACIS docker may keep your host machine secure in a certain sense.)

- In considering securing docker, there are three major areas to consider when reviewing [Docker security](https://docs.docker.com/articles/security/):

  * the intrinsic security of containers, as implemented by kernel namespaces and cgroups;
  * the attack surface of the Docker daemon itself;
  * the "hardening" security features of the kernel and how they interact with containers.

  In each area, docker committee is going to discuss and develop countermeasures. However it still is a bit useful to discuss securing docker. 

- If you are not administrator of your host machine, you should not use oacis_docker. Docker daemon is started by `root` user. It means that every docker users are administrators of the system. Thus no administrator user should not run docker command even if it is possible to allow general users to run docker command. Therefore, it is not recommended to allow general users to run oacis_docker.

### <a name="run_remote_jobs"> Running your simulation jobs in a remote host

- You can access OACIS web interface as if OACIS was running in your local machine.
- Wow!, there is no special settings.
- To learn a minimum usage of OACIS, see OACIS wiki [Minimum Usage](https://github.com/crest-cassia/oacis/wiki/Minimum-Usage).

### <a name="run_local_jobs"> Running your simulation jobs in the container
 
1. (ON CONTAINER) Prepare your executables like simulator.out in `/home/oacis/work`.
2. (VIA WEB BROWSER) Create a new Host with the following settings.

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

3. (VIA WEB BROWSER) Create a new simulator which has {Executable_on: "localhost"} and which has {Command: `~/work/simulator.out`}.
4. (VIA WEB BROWSER) You can create parameter_sets and runs.

### <a name="shared_dir"> Automatic making a backup (Shared directories)

- When a new project is created by running start script `run_oacis_docker.sh`, the directories named `db`, `Result_development`, `work` and `.ssh` are automatically created. These directories are called shared directories in which files are shared between your host machine and the container. `db` is mounted on `/home/oacis/db` in the container and it contains MongoDB data file. `Result_development` is mounted on `/home/acis/oaics/public/Result_development` in the container and it contains simulation results. `work` is mounted on `/home/oacis/work` in the container and you can put any files like data files, configuration files, scripts and so on. You can refer your files both in host machine and in the container at anytime. `.ssh` is mounted on `/home/oacis/.ssh` and it contains ssh keys and ssh configuration files like `id_rsa`, `id_rsa.pub` and `ssh_config`.

  - Shared directories for YOUE_PROJECT
    * ./YOUE_PROJECT
    * ./YOUE_PROJECT/db                 (shared with /home/oacis/db for use in MongoDB)
    * ./YOUE_PROJECT/Result_development (shared with /home/oacis/oaics/public/Result_development for use to store simulation results)
    * ./YOUE_PROJECT/work               (shared with /home/oacis/work for temporary use)
    * ./YOUE_PROJECT/.ssh               (shared with /home/oacis/.ssh for use to store ssh keys and ssh configurations.)

- Note: Any files which is not placed in the shared directories are deleted when the container is stopped. Move your files in the shared directory `/home/oacis/work` before you stop the docker container. (e.g. /home/oacis/time.txt is placed in home directory in the container and the file is not placed in shared directories. Thus, the file is deleted when the container is stopped.)

### <a name="copy_file"> Moving files between host machine and the container

- `./YOUR_PROJECT/work` directory in host machine and `/home/oacis/work` directory in the container are shared and you can copy, move and delete files on the shared directory at anytime.
- Note: You can create, move and delete any files in `./PROJECT_NAME/work` even when OAICS is not running.

### <a name="install_package"> Installing additional packages on oacis_docker

- Ubuntu linux image is the base image of oacis_docker. Thus, you can install packages via apt command.
1. You can login your container by running `docker exec` command and you can install pakages like the following lines.

  ```sh
  #run docker exec in host machine to login as root user in the container
  docker exec YOUR_PROJECT -it /bin/bash

  #in the container, you can install any packages
  apt-get update; apt-get install -y vim python-matplotlib; apt-get clean

  #logoff
  exit
  ```

  - Note: Installed packages are deleted when the container is stopped.

### <a name="build_docker_image"> Building a new docker image with your packages

- You can get Dockerfile template from [oacis_docker](https://github.com/crest-cassia/oacis_docker) and you can edit it to install your packages.

1. Get Dockerfile and edit the following line.

  ```diff
  USER root
  #Setting up packages for analyzers
  #You can add any packages.
  RUN echo "deb http://cran.rstudio.com/bin/linux/ubuntu trusty/" >> /etc/apt/sources.list;gpg --keyserver keyserver.ubuntu.com --recv-key E084DAB9; gpg -a --export E084DAB9 | sudo apt-key add -
  - RUN apt-get update && apt-get install -y r-base gnuplot vim python-matplotlib; apt-get clean
  + RUN apt-get update && apt-get install -y r-base gnuplot vim python-matplotlib libboost-dev; apt-get clean
  ```

2. Docker image is created by running docker build command.
  ```sh
  #docker build -t REPOSITORY[:TAG] /path/to/Dockerfile
  docker build -t oacis:modified ./
  ```

3. Before starting a new conainer, change OACIS image to your image in `run_oacis_docker.sh`.
  ```diff
  - OACIS_IMAGE="takeshiuchitane/oacis:Development"
  + OACIS_IMAGE="oacis:modified"
  ```

- Note: Installed packages in docker file are not deleted when the container is stopped.

### <a name="clone_project"> Cloning existing simulators on your host to oacis_docker

1. (ON HOST) Make a backup for DB and simulation result files. See [OACIS wiki Backup and Restor](https://github.com/crest-cassia/oacis/wiki/Backup-and-Restore).
2. (ON HOST) Run a new container for the existing project.

  ```sh
  # shared directories are created
  /path/to/oacis_docker/bin/native-linux/run_oacis_docker.sh EXISTING_PROJECT 3000
  ```

3. (ON HOST) Put the DB data file `dump` in `./EXISTING_PROJECT/work` and put the backup simulation result files `public/Result_development` in `./EXISTING_PROJECT/Result_development`.

4. (ON CONTAINER) Restore DB by running the following command.

  ```sh
  mongorestore --db oacis_development /home/oacis/work/dump/oacis_development
  ```

5. (HOST) You can see your existing project via a web browser `localhost:3000`.