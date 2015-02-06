# Welcome to the oacis_docker wiki!

[Go to Japanese wiki](../wiki/ホーム)

## Introduction

[OACIS](https://github.com/crest-cassia/oacis) is a useful job management software for large scale simulations. However, the installability of OACIS is not good for the researchers who use Microsoft Windows OS or who are unfamiliar with Linux OS. oacis_docker is developed to improve the installability of OACIS.

### What for?

In order that researchers get easier to start OACIS, running OAICS on virtual machine is a recommended solution in OACIS wiki [Quick Installation using a virtual machine](https://github.com/crest-cassia/oacis/wiki/Installation#quick-installation-using-a-virtual-machine). But, before running OACIS in a virtual environment, the user has to find a time to set up the virtual environment. Moreover, it becomes that much difficult to update the version of OACIS or to make a backup of OACIS data.

  1. If users can get virtual machine images in which OACIS has already been installed, users can run OACIS without installing prerequisites of OACIS installation. (e.g. installing MongoDB, ruby and bundler)
  2. Windows users can run OACIS in their personal computers.

- Because of the above advantages, [Quick Installation using a virtual machine](https://github.com/crest-cassia/oacis/wiki/Installation#quick-installation-using-a-virtual-machine) is introduced in OACIS wiki.

### Advantages to use docker

- When we run OACIS processes in virtual environment, we should discuss disadvantages like the followings.

  1. Installing virtual machine player is required.
  2. Tasks to share files between guest and host OSs occur.
  3. Tasks to share networks between guest and host OSs occur.
  4. Size of the OACIS image file is large (about 5 GB).
  5. OACIS version update is required many times, if several virtual machines are running.

- Docker ()

## Usage

- [[Usage]]

## Tips

- [[Tips]]