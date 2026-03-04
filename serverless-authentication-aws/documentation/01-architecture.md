# Architecture Overview

## Frontend Layer
Hosted using AWS Amplify and S3.

## Authentication Layer
Amazon Cognito manages user authentication and token generation.

## API Layer
API Gateway exposes REST endpoints secured with Cognito authorizer.

## Compute Layer
Lambda functions process API requests.

## Database Layer
DynamoDB stores application data.