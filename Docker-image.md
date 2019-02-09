A Docker Image is created by the sequence of commands written in a file called as Dockerfile.
In other word you can say Docker images are templets used to create Docker container. While container is a running instance of images



                                     
                           FROM openjdk:8

                           ADD target/hello-server.jar hello-server.jar

                           EXPOSE 8080

                           ENTRYPOINT ["java", "-jar", "hello-server.jar"]


save file with name as **DockerFile**

ADD – Defines files to copy from the Host file system onto the Container
ADD ./local/config.file /etc/service/config.file


