A swarm is a group of machine that are running docker and joined into a cluster.

![](https://github.com/amresh087/imageRepo/blob/master/docker%20swarm.png)


Docker swarm is tool for container orchestration(planning or coordination)
where **orchestration** managing and controlling multiple docker container as a single service 

On the above work there are multiple tools available like **Docker swarm, Kubernetes, Apache Mesos**  


Suppose if we have 100 container. 

So need to do health check on every container. 

1. Ensure that all container up every time up.
1. Scaling the container up or down depending on the load.
1. Add update/change to all the container.



Pre-requisites
1. Docker 1.13 or higher
1. Docker Machine (pre installed for Docker for Windows and Docker for Mac)

[install docker-machine](https://docs.docker.com/machine/install-machine/#installing-machine-directly)

[docker machine docs](https://docs.docker.com/get-started/part4/)


After install docker-machine you can verify by below command


**docker-machine -v**




.


.



### Step 1.-->> Create docker machine (to act as nodes for docker swarm)

create on machine as manager and other as worker

**docker-machine --help**


 **docker-machine create --driver virtualbox manager1**

where manager1 node name you can give any name

If you are getting below error then need to one moe command for install VM

Error with pre-create check: "VBoxManage not found. Make sure VirtualBox is installed and VBoxManage is in the path


**brew cask install virtualbox**   for Mac

**yum install virtualbox**  for CentOS

**sudo apt-get install virtualbox**  for Ubuntu

