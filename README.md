# Jenkins Remoting – CodeAlpha DevOps Internship

## Project Overview
This project demonstrates Jenkins Controller-Agent architecture and remote build execution using a Jenkins agent.

## Tools Used
- Jenkins
- Docker
- Ubuntu Linux
- Java 21
- Git and GitHub

## Architecture
- Controller: Jenkins running inside Docker.
- Agent: CodeAlpha-Agent
- Agent Label: codealpha-agent
- Remote Root: /home/mustafa/jenkins-agent
- Connection: WebSocket

## Jenkins Job
Job Name: CodeAlpha-Remote-Build

The job is restricted to the `codealpha-agent` label to execute builds on the remote agent.

## Build Verification
The build executed remotely and displayed:
- Hostname and username
- Java version
- Disk space
- Memory information

Build Status: SUCCESS

## Learning Outcomes
- Configured Jenkins Controller and Agent.
- Connected a remote agent using WebSocket.
- Configured job execution using labels.
- Successfully executed a remote Jenkins build.

## Author
Syed Mustafa

CodeAlpha DevOps Internship – November 2026
