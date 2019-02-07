After connect ec2 machine then run command

**uname -r**

this command give all details of Linux machine which kernel version is used in this system.

# command for Install docker

**sudo yum -y update**

**sudo yum install -y docker**

After install docker then verified type command

**docker**

**docker --version**

Now first start docker service

**sudo service docker start**



Now you can check all command of docker 

**sudo docker info**

Now if you want **stop docker** service 

**sudo service docker stop**

Now if you want remove docker

**sudo yum remove docker**

## Now you add uses to the docker group so the no need to ever time type sudo command for run docker command

**sudo usermod -a -G docker ec2-user**

in this command ec2-user is user id 

**Note-->>** Remember that after run above command that now work same terminal so you disconnect your putty then again connect now it is working.

# Docker Basic command

## Basic

1. docker version 

This is command give information docker client and docker engine

1. docker -v
1. docker --help
1. docker login


 ## images

1. docker images
1. docker pull
1. docker rmi

 ## containers

1. docker ps
1. docker run
1. docker start
1. docker stop

## System

1. docker start
1. docker system df
1. docker system prune










 


 
