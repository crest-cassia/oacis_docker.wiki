# Welcome to oacis_docker wiki!

[Go to Japanese wiki](../wiki/ホーム)

## Index
- [Introduction](#introduction)
- [SSH key](#ssh_key)
- [Job submission](#run_jobs)
- [Install additional packages](#install_package)
- [Tutorial](#tutorial)

## <a name="introduction"> Introduction

[OACIS](https://github.com/crest-cassia/oacis) is an useful software to manage a lot of simulation jobs. However, the installability of OACIS may not be good for the researchers who use Microsoft Windows OS or who are unfamiliar with Linux OS. oacis_docker is developed to help such researchers easily start using OACIS.

## <a name="ssh_key"> SSH Key

- OACIS requires a ssh private key. Two ways to put the ssh key on a container are shown in the following.
    1. Copy existing private ssh key to the container
        - Copy the ssh key via `docker cp` command, and then change the file permission after login the container via `docker exec` command.

            ```sh
            docker cp ~/.ssh/id_rsa oacis:/home/oacis/.ssh/id_rsa_remote
            docker exec -it oacis bash
            chmod 600 /home/oacis/.ssh/id_rsa_remote
            chown oacis:oacis /home/oacis/.ssh/id_rsa_remote
            ```

    1. Get public ssh key from the container
        - Get the ssh key via `docker cp` command.
            ```sh
            docker cp oaics:/home/oacis/.ssh/id_rsa.pub .
            #You can find id_rsa.pub
            ```
        - Registering the id_rsa.pub to a remote host.

## <a name="run_jobs"> Job submission

- Registering Host
    1. Remote Host
        - No particular comment

    1. Local Host
        - Set fields like User=`oacis`, SSH key=`~/.ssh/id_rsa` and work_dir=`~/oacis/public/Result_development/__work__`.

            ```sh
            Name=localhost
            Hostname=localhost
            Status=enabled
            User=oacis
            Port=22
            SSH\ key=~/.ssh/id_rsa
            Work base directory=~/oacis/public/Result_development/__work__
            Mounted work base directory=
            Maximum number of jobs=1
            Polling interval=60
            MPI procs=1
            OMP threads=1
            ```

- Registering Simulator and Analyzer, Creating ParameterSet. Run and Analysis
    1. Operation via web browser interface
        - No particular comment

    1. Operation via oacis_cli
        - Run oacis_cli command after logging in the container via `docker exec` command.

            ```sh
            docker exec -it oacis bash
            su - oacis
            ~/oacis/bin/oacis_cli usage
            ```

## <a name="install_package"> Install additional packages

- It is enable to install additional packages.
    - An example of installation of gnuplot.

        ```sh
        docker exec -it oacis bash
        apt-get update && apt-get install -y gnuplot && apt-get clean
        ```

## <a name="tutorial"> Tutorial

- An example of simulator is easily set up when a new oacis container runs with environment variables

    ```sh
    docker run --name oacis_tutorial -p 3000:3000 -dt -e OACIS_TUTORIAL=oacis_tutorial_NS oacis/oacis
    ```

- Access to localhost:3000

    ![docket_tool_ip](https://github.com/crest-cassia/oacis_docker/wiki/images/tutorial_toppage.png)
    ![docket_tool_ip](https://github.com/crest-cassia/oacis_docker/wiki/images/tutorial_result.png)