To install the server it is either assumed that the project is to be run on a local machine.

## Requirements ##

To run this project locally there are a few programs that need to be installed.

* [Vagrant](https://www.vagrantup.com/downloads.html)
* [Virtual Box](https://www.virtualbox.org/wiki/Downloads)

## Starting the ErrorApi ##

To boot up the server locally simply run `vagrant up` in the project directory. This will automatically start your vagrant machine and run scripts in the `vagrant` folder in the repo on the machine to install of the libraries and programs needed for the ErrorApi to operate.

After the `vagrant up` command is complete you should be able to access the server at `http://192.168.201.72`