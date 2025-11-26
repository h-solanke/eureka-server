FROM eclipse-temurin:21

WORKDIR /app

COPY target/config-server-0.0.1-SNAPSHOT.jar app.jar

EXPOSE 8888

ENTRYPOINT ["java", "-jar", "app.jar"]


for jar creation == mvn clean package

To build docker image......
docker build -t config-server . 

To run container....
run cmd= docker run -p 8888:8888 config-server 
docker images


docker stop config-server
docker rm config-server
docker rmi -f config-server:latest
docker rmi -f config-server


✅ Why the Error?

You are running:

mvn clean package


in this directory:

C:\Users\sachi\Downloads\config-server
But Maven says:
there is no POM in this directory

That means pom.xml is missing from this folder OR you're in the wrong folder.

✅ How to Fix It
Step 1: Check if pom.xml exists
Run this command:

dir

Do you see pom.xml?

If NO → pom.xml missing

This means:

✔ You downloaded the wrong folder
✔ You unzipped the project but inside it there is another folder
✔ You are in the wrong directory

Check inside the folder:

cd C:\Users\sachi\Downloads\config-server
dir

If you see another folder, like:

config-server-main

Then go inside it:

cd config-server-main

Now check:

dir

If you see pom.xml here → Now run:

mvn clean package
eureka-server-0.0.1-SNAPSHOT.jar

