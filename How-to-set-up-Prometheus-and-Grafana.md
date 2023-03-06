You will need a Linux distribution, I will show you a clean Ubuntu 22.04 image in a virtual machine.

# How to set up access to a virtual machine .

## You can skip this step if you are not using a virtual machine.

After the normal installation method, you need to set the network adapter type to bridge.

![image](https://user-images.githubusercontent.com/79770699/221014328-f2e83b2c-85c3-4313-8f73-d9387f305997.png)

After that you can see a new device in your router - this is our Ubuntu. 

![image](https://user-images.githubusercontent.com/79770699/221030728-8c9fc2bd-1970-4cae-a64b-504108d8a93c.png)

We can see ip of this machine ( in my example it's 192.168.1.106), it will help us later 

# Prerequisites
Git
Docker

# How to install a git and clone a projekt

You can install git with the command `apt-get install git` or `sudo apt-get install git`

You can check the installation with `git --version`.

You should see a message like this

![image](https://user-images.githubusercontent.com/79770699/221024307-d2bccafa-5833-49c5-b371-19b8db77d823.png)

You can clone our project with the command `git clone https://github.com/ita-social-projects/TeachUA`.

The folder we are mostly interested in is the scripts folder, because that's where our dockers will be located

# How to install the docker

First, update your existing list of packages:

`sudo apt update`.

Next, install a few prerequisite packages which let apt use packages over HTTPS:

``sudo apt install apt-transport-https ca-certificates curl software-properties-common` `.

Then add the GPG key for the official Docker repository to your system:

`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`

Add the Docker repository to APT sources:

`sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"`

This will also update our package database with the Docker packages from the newly added repo.

Make sure you are about to install from the Docker repo instead of the default Ubuntu repo:

`apt-cache policy docker-ce`.

You'll see output like this, although the version number for Docker may be different:

![image](https://user-images.githubusercontent.com/79770699/221028645-3e18d7e1-381d-4c5e-a631-3f5d06b24b13.png)


Finally, install Docker:

`sudo apt install docker-ce`.

And install Docker-compose

`sudo apt install docker-compose`.

Docker should now be installed, the daemon started, and the process enabled to start on boot. Check that it's running:

`sudo systemctl status docker` !

![image](https://user-images.githubusercontent.com/79770699/221029014-010e6755-7d97-4109-9971-76c04a17a04b.png)


# How to configure Grafana and Prometheus

After cloning the project, you will see the following files and folders in the scripts folder

![image](https://user-images.githubusercontent.com/79770699/221029790-039b8eea-aaa3-4422-b1e3-cb0bbf3db3aa.png)

In file usage.txt you will find a brief explanation how to start and configure Grafana and Prometheus

In the config/prometheus.yml file you can configure the host address, endpoint, and authentication data to collect metrics. 

Basically you should only config prometheus.yml file, and after pasting needed data, it should look something like this

![зображення](https://user-images.githubusercontent.com/79770699/223048433-0d796405-1930-43be-9049-1ac9849dba7f.png)



# How to run Grafana and Prometheus

In the scripts folder (where the docker-compose file is) you open a terminal and write `sudo docker-compose up --build`.

How to open the Grafana and Prometheus GUI

On the host machine we type in the ip address of Ubuntu (192.168.1.106 in my case) and then :port, specifying the port of the application we want to open, with the default settings Prometheus = 9090, Grafana = 3030

Our address should look something like this:
192.168.1.106:3030 or 192.168.1.106:9090

Prometheus Startup screen

![image](https://user-images.githubusercontent.com/79770699/221031424-71caeeb9-08c2-4b0f-8c85-ca77d02bbe55.png)

In Status -> Targets , we can see if everything is OK

![зображення](https://user-images.githubusercontent.com/79770699/223048928-85d334b1-4691-413f-874a-9ba3944dd86e.png)


Grafana work screen

![зображення](https://user-images.githubusercontent.com/79770699/221520782-40b7778f-d43c-4796-9c57-8178f98f08a1.png)

Default login and password is admin admin

Here, you can see premade dashboards that you can use

![зображення](https://user-images.githubusercontent.com/79770699/221521397-e8981f16-18b0-4a85-864e-44bc33a6df51.png)

![зображення](https://user-images.githubusercontent.com/79770699/223046938-ff12dd64-c485-4f81-bc16-4bc1c4a73c5a.png)

# How to export dashboard

If you created dashboard, and want to share it in project
Click desired dashboard -> Gear Icon - Json Model -> Copy everythig -> paste it in scripts/grafana/provisioning/dashboards in new file yourName.json -> commit and create pull request for changes
![зображення](https://user-images.githubusercontent.com/79770699/223049134-fb3f8a08-dfb5-4ec5-9ccd-eca93c574519.png)

---------------------------------------------------------------------------------------------------------

![зображення](https://user-images.githubusercontent.com/79770699/223047523-3e881a1e-52c1-45e4-a6d4-ac7500938003.png)

---------------------------------------------------------------------------------------------------------

![зображення](https://user-images.githubusercontent.com/79770699/223047600-92a86b77-4d47-450c-a4c5-bc6dddaa6699.png)

---------------------------------------------------------------------------------------------------------

![зображення](https://user-images.githubusercontent.com/79770699/223047777-97e9000b-3691-468c-86dc-c91831e4697a.png)

---------------------------------------------------------------------------------------------------------


