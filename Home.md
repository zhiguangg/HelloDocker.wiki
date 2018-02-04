Welcome to the HelloDocker wiki!

This is a simple project to test Spring Boot + REST + Docker on Ubuntu 16.04 LTS. The source code  of this project is from https://spring.io/guides/gs/spring-boot-docker/.  

Docker version 17.12.0-ce build c97c6d6. The key to create a docker image and run docker container is to config java - jdk1.8.0_161 not open jdk and add user group docker. 

To build a docker image:
./mvnw package && java -jar target/gs-spring-boot-docker-0.1.0.jar

The application is available at http://localhost:8080

