# Using Vagrant for running Aton (Development)
With `Vagrantfile` and `vagrant_setup.sh` inside the repository it is possible to run a virtual machine prepared to execute Aton.

## What's included
 - `MySQL`
 - `Java 8`
 - `Activator`

## How to use it
### Dependencies
First you will need to install `vagrant` and `virtualbox` (Other providers can be used, such as `vmware`). It can be done with:

#### Ubuntu
```bash
sudo apt-get install vagrant virtualbox
```

#### Arch
```bash
sudo pacman -S vagrant virtualbox
```

### Creating and running
Then you can create and start the virtual machine:
```bash
vagrant up
```

The first time this will require a few more minutes for downloading the base image and executing `vagrant_setup.sh` which installs all the dependencies. This command boots up the virtual machine.

### Going inside the virtual machine
```bash
vagrant ssh
```

### Executing Aton
All the files of the repository will be available inside `/vagrant/` so it is only needed to execute:
```bash
cd /vagrant/
activator run # Or activator test for testing
```

Now activator will start to download and compile Aton, it will require a few minutes. After Aton is running, it can be accessed from the host machine on [`http://localhost:9000`](http://localhost:9000)