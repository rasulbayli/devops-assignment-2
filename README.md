# DevOps Assignment 2

A small Git repository for practicing Git and Jenkins on Ubuntu 24.04.

## Pipeline

The `Jenkinsfile` runs a simple verification pipeline on an agent with Java 21 and Git installed. It checks out this repository and reports the tool versions. Docker Engine is installed on the VM and can be used for follow-on container exercises.

## Environment

- OS: Ubuntu Server 24.04 LTS
- Java: OpenJDK 21
- Git: 2.43.0
- Jenkins: LTS
- Docker Engine: Docker CE

No cloud credentials, SSH private keys, or service passwords belong in this repository.
