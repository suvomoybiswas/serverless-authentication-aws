# Amazon API Gateway Configuration

## Overview

Amazon API Gateway exposes REST endpoints for the application backend.

## Configuration Steps

1. Created REST API
2. Configured resource paths (e.g., /items)
3. Integrated with Lambda function
4. Enabled Cognito User Pool Authorizer

## Security

- Authorization type: Cognito Authorizer
- Validates JWT token before invoking Lambda

## Benefits

- Fully managed API layer
- Built-in request validation
- Scales automatically