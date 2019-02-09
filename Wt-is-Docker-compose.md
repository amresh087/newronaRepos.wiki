* The docker compose is tool for defining and for running multi container docker application.

* In docker compose used yml file to configure application service (**docker-compose.yml**)

* In docker compose you can start all services with a single command (**docker-compose up**)

* In docker compose you can stop all service with single command (**docker-compose down**) 

* you can scale up selected services when required 

**Step 1-->**  Install docker-compose in Linux or EC2 machine 

[docker compose official git Repo](https://github.com/docker/compose/releases)

**command for install docker-compose**

          sudo curl -L https://github.com/docker/compose/releases/download/1.21.0/docker-compose-$(uname -s)-$(uname -m) -o /usr/local/bin/docker-compose

          sudo chmod +x /usr/local/bin/docker-compose


docker-compose -v

docker-compose version

**Step 2 -->** create docker compose file at any location on our system and file name **docker-compose.yml**

on terminal / putty

           pwd

           cd ..

           sudo mkdir dockercomposefile

           cd dockercomposefile





