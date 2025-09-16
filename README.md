# Hello Docker Python Project

## Description
A small project showing how to run a simple Python script inside a Docker container.
The script prints a greeting message and the curent system time.

## Project Structure
**Dockerfile** -instructions for building the Docker image

**hello_docker.py** - Python script that prints "Hello Docker!" Current Time:(current time displayed)

**.gitignore** - Keeps local junk out of Git commits

**.dockerignore** - Keeps local junk out of Docker builds

## Requirements
Docker Desktop (Windows/Mac) or Docker Engine (Linux)

## Usage

1. Build the Docker image 

        docker build -t hello-docker . 
        (-t hello-docker names the image hello-docker, . - tells the Docker to use the current
        folder as the build context)

2. Check the image exists

        docker images 

3. Run the container

        docker run --rm hello-docker
        (--rm hello-docker - automatically removes container after it exits)

Example Output

    Hello Docker!
    Current time: yyyy-mm-dd hh:mm:ss

Removing the Docker image 

    docker rmi hello-docker 

## Why this project?

This project is just a learning exercise for:

Writing a Dockerfile

Building and running containers

Using .gitignore and .dockerignore for clean builds 
