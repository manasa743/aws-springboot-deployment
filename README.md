# aws-springboot-deployment
# AWS Deployment & CI/CD for Spring Boot Microservices

## Overview
This project demonstrates deployment of a backend application built with **Spring Boot** to the **AWS cloud environment**, along with containerization and CI/CD practices. The goal is to showcase scalable and reliable backend deployment using cloud-native architecture.

## Tech Stack
- AWS (EC2, RDS, IAM)
- Docker
- Java (Spring Boot)
- PostgreSQL
- GitHub Actions

## Features
- Deployment of Spring Boot application on AWS EC2
- Database integration using AWS RDS (PostgreSQL)
- Containerization using Docker
- CI/CD pipeline using GitHub Actions
- Environment-based configuration
- Secure access using IAM roles

## Architecture
- Backend service deployed on EC2
- Database hosted on AWS RDS
- Docker used for consistent deployments
- CI pipeline for build and integration

## Deployment Steps
1. Create EC2 instance
2. Configure security groups
3. Set up AWS RDS PostgreSQL database
4. Build application JAR
5. Run application on EC2 or Docker container
6. Configure environment variables

## Docker
- Application is containerized using Docker
- Dockerfile is used to build images
- Supports local and cloud deployment

## CI/CD
- GitHub Actions is used for:
  - Build and test automation
  - Continuous integration

## Project Structure
deploy/
 ├── docker/
 ├── github-actions/
 ├── aws/

## How to Run
1. Build the application using Maven
2. Run locally or containerize using Docker
3. Deploy to AWS EC2
4. Connect to AWS RDS database

## Status
Deployment setup and configurations are being structured. Further updates will include automation improvements and monitoring.

## Future Enhancements
- Automated deployment pipeline
- Monitoring using CloudWatch
- Infrastructure as Code (Terraform)
- Load balancing and scaling
