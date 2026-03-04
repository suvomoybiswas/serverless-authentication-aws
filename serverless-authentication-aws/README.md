# Serverless Authentication System on AWS

## 📖 Project Summary

This project demonstrates how to build a fully serverless authentication and backend API system using Amazon Cognito, API Gateway, Lambda, and DynamoDB.

The frontend application is hosted using AWS Amplify, and infrastructure is deployed using AWS SAM and CloudFormation.

---

## 🏗 Architecture

![Architecture](architecture-diagram.png)

---

## 🧱 AWS Services Used

- Amazon Cognito (User Pool Authentication)
- Amazon API Gateway
- AWS Lambda
- Amazon DynamoDB
- AWS Amplify
- AWS SAM
- AWS CloudFormation

---

## 🔄 Authentication Flow

1. User signs up via Cognito.
2. Cognito returns JWT token.
3. API Gateway validates token using Cognito Authorizer.
4. Lambda processes request.
5. DynamoDB stores/retrieves data.

---

## 🚀 Key Features

- JWT-based authentication
- Fully serverless backend
- Infrastructure as Code using SAM
- No manual server management
- Scalable & cost-efficient architecture