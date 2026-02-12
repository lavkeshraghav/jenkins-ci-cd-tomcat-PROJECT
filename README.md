Jenkins CI/CD Pipeline – Java WAR Deployment to Tomcat

This project demonstrates a complete Jenkins CI/CD pipeline that automatically builds and deploys a Java web application to Apache Tomcat running on AWS EC2.

What this pipeline does:
- Triggers automatically on GitHub push
- Checks out source code
- Builds a WAR file using Maven
- Deploys the WAR to Apache Tomcat via SSH
- Restarts Tomcat to apply changes

Tools Used:
Jenkins, GitHub, Maven, Apache Tomcat, Linux, AWS EC2

How it works:
1. Code is pushed to GitHub
2. Jenkins job is triggered via webhook
3. Jenkins builds the WAR artifact
4. WAR is copied to Tomcat webapps directory
5. Tomcat is restarted and application is deployed

Outcome:
Fully automated CI/CD pipeline with zero manual deployment steps.
