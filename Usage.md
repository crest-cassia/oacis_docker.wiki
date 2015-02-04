# Usage

  - An introduction to start OACIS with docker virtual environment

  1. Install docker

    - [Docker installation page](https://docs.docker.com/installation/) for Ubuntu, Mac OS X, Windows, etc. helps you install docker.

  2. Start OACIS container

    - Get the start script form [crest-cassia/oacis_docker](https://github.com/crest-cassia/oacis_docker), and run the start script. If you use boot2docker, you have to login virtual machine before you get and run the start script.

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
