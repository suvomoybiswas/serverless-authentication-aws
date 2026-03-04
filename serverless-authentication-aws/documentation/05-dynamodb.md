# Amazon DynamoDB Configuration

## Overview

DynamoDB is used as the application's NoSQL database.

## Table Design

- Primary Key: userId (Partition Key)
- Sort Key: itemId (Optional)

## Features Used

- On-demand capacity mode
- IAM-based access control
- Integration with Lambda

## Benefits

- Serverless database
- Millisecond latency
- Automatic scaling