## Tips
- [File access between host and container](#shared_dir)
- [Running your simulation jobs in a remote host](#run_remote_jobs)
- [Running your simulation jobs in the container](#run_local_jobs)
- [Backup and restore MongoDB data container](#backup_db_data)
- [Backup and restore SSH data container](#backup_ssh_data)
- [Installing additional packages on oacis_docker](#install_package)
- [Building a new docker image with your packages](#build_docker_image)
- [Securing oacis_docker and securing docker](#secure)

### <a name="shared_dir"> File access between host and container(Shared directories)

- When a new project is created by running start script `./bin/start.sh`, the directories named `Result_development` and `work` are automatically created. These directories are called shared directories. The files in shared directories are shared between your host machine and the container. `Result_development` is mounted on `/home/acis/oaics/public/Result_development` in the container and it contains simulation results. `work` is mounted on `/home/oacis/work` in the container and you can put and get any files between host machine and container.

  - Shared directories for PROJECT_NAME
    * ./PROJECT_NAME
    * ./PROJECT_NAME/Result_development (shared with /home/oacis/oaics/public/Result_development for use to store simulation results)
    * ./PROJECT_NAME/work               (shared with /home/oacis/work for temporary use)

- Note: Any files which is not placed in the shared directories on the container are deleted when the container is stopped. Move your files in the shared directory `/home/oacis/work` before you stop the docker container. (e.g. a file placed in home directory on the container `/home/oacis/time.txt` is deleted when the container is stopped.)


### <a name="run_remote_jobs"> Running your simulation jobs in a remote host

- You can access OACIS web interface as if OACIS was running in your local machine.
- Wow!, no special setting is required.
- To learn a minimum usage of OACIS, see OACIS wiki [Minimum Usage](https://github.com/crest-cassia/oacis/wiki/Minimum-Usage).

### <a name="run_local_jobs"> Running your simulation jobs in the container
 
1. (TERMINAL ON CONTAINER) Prepare your executables like simulator.out binary file in work directory `/home/oacis/work`.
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


### <a name="backup_db_data"> Backup and restore MongoDB data container

- OACIS accesses MongoDB running on another container. The data of MongoDB is stored on a container named `OACIS-PROJECT_NAME-MONGODB-DATA`. If you want to make a backup of the data of MongoDB, you can get a backup by running `./bin/backup_db.sh` command. Since the backup file is created via `mongodump` command, you can restore the data on MongoDB running at any machine.

    ```sh
    cd /path/to/workdir_on_your_host_machine
    /path/to/oacis_docker/bin/backup_db.sh PROJECT_NAME
    #ls -l ./PROJECT_NAME/db/dump
    ```

- You can create a new container named `OACIS-PROJECT_NAME-MONGODB-DATA` with backup files of MongoDB by running `./bin/restore_db.sh` command. 

    ```sh
    /path/to/oacis_docker/bin/restore_db.sh PROJECT_NAME /path/to/db/dump/oacis_development
    #docker ps -a | grep OACIS-PROJECT_NAME-MONGODB-DATA
    ```

### <a name="backup_ssh_data"> Backup and restore SSH data container

- OACIS needs to read ssh config files with correct file permissions. Therefore the ssh config files are stored on a container named `OACIS-PROJECT_NAME-DATA`. If you want to make a backup of the ssh config files, you can get a backup by running `./bin/backup_ssh.sh` command. (Because making a backup of ssh config files is required for few users, backup scrips for ssh config files will be removed in the future.)

    ```sh
    cd /path/to/workdir_on_your_host_machine
    /path/to/oacis_docker/bin/backup_ssh.sh PROJECT_NAME
    #ls -l ./PROJECT_NAME/.ssh/
    ```

- You can create a new container named `OACIS-PROJECT_NAME-DATA` with ssh config files by running `./bin/restore_ssh.sh` command. 

    ```sh
    /path/to/oacis_docker/bin/restore_ssh.sh PROJECT_NAME /path/to/.ssh
    #docker ps -a | grep OACIS-PROJECT_NAME-DATA
    ```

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

- You can make a new oacis_docker image by running `docker build` command.

1. Write a Dockerfile to install your packages. An example of Dockerfile is in the following format.

    ```Dockerfile
    FROM takeshiuchitane/oacis:latest
    MAINTAINER "Takeshi Uchitane" <t.uchitane@gmail.com>
    
    ENV HOME /root
    #Install packages R gnuplot vim and so on.
    RUN echo "deb http://cran.rstudio.com/bin/linux/ubuntu trusty/" >> /etc/apt/sources.list;gpg --keyserver keyserver.ubuntu.com --recv-key 51716619E084DAB9; gpg -a --export 51716619E084DAB9 | sudo apt-ke
y add - ; apt-get update && apt-get install -y r-base gnuplot vim python-matplotlib unzip vim wget nodejs npm; apt-get clean; npm install -g json
    
    USER oacis
    ENV HOME /home/oacis
    WORKDIR /home/oacis
    
    USER root
    #Expose ports
    EXPOSE 3000
    #Create data volumes for OAICS
    VOLUME ["/home/oacis/oacis/public/Result_development"]
    VOLUME ["/home/oacis/work"]
    VOLUME ["/home/oacis/.ssh"]
    
    CMD ["./start_ssh_and_run_oacis.sh"]
    ```

2. Create a new docker image by running `docker build` command.

    ```sh
    #docker build -t REPOSITORY[:TAG] /path/to/Dockerfile
    docker build -t oacis:modified ./
    ```

3. When starting a new conainer, set an environment variable `OACIS_IMAGE` to your image name.

    ```sh
    OACIS_IMAGE=oacis:modified /path/to/oacis_docker/bin/start.sh PROJECT_NAME
    ```

### <a name="secure"> Securing oacis_docker and securing docker

- In considering securing oacis_docker, there is a serious risk that oacis_docker is taken over via OACIS web browser interface. If OACIS docker is taken over by a person with harmful intent, the person can run any command in the virtual environment (called container). However this risk is in running OACIS on your local machine too. [OACIS wiki installation](https://github.com/crest-cassia/oacis/wiki/Installation) refers the risk and setting up firewall for your local machine is recommended. (Note: The user with harmful intent in the container can not run any commands in your host machine but can use your machine resources. Therefore, OACIS docker may keep your host machine secure in a certain sense.)

- In considering securing docker, there are three major areas to consider when reviewing [Docker security](https://docs.docker.com/articles/security/):

  * the intrinsic security of containers, as implemented by kernel namespaces and cgroups;
  * the attack surface of the Docker daemon itself;
  * the "hardening" security features of the kernel and how they interact with containers.

  In each area, docker committee is going to discuss and develop countermeasures. However it still is a bit useful to discuss securing docker. 

- If you are not the administrators of your host machine, you should not use oacis_docker. Docker daemon started by `root` user can run any processes on your machine. It means that every docker users can run any command as if they were the administrators. Thus no administrator user should not run docker command even if it is possible to allow general users to run docker command.
