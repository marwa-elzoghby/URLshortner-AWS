# URL Shortener Project

A serverless URL shortener application built on AWS cloud services, providing a scalable solution for shortening and redirecting URLs without managing server infrastructure.

## Project Overview

This project implements a fully serverless URL shortener using AWS Lambda for business logic, DynamoDB for data storage, and API Gateway for REST API endpoints. The application allows users to create short codes for long URLs and redirect to the original URLs using those short codes.

## Architecture

### AWS Services Used
- **AWS Lambda**: Handles URL shortening and redirection logic
- **Amazon DynamoDB**: Stores mappings between short codes and original URLs
- **API Gateway**: Provides REST API endpoints for the application
- **IAM**: Manages permissions and access control

### System Components

1. **DynamoDB Table**: `URLShorterer`
   - Partition Key: `short_code` (String)
   - Stores the mapping between short codes and original URLs

2. **Lambda Function**: `URLShortenerFunction`
   - Runtime: Python 3.x
   - Handles both URL shortening and redirection
   - Integrated with DynamoDB for data persistence

3. **API Gateway**: `URLShortenerAPI`
   - Stage: `prod`
   - Endpoints:
     - `POST /shorten` - Creates short URLs
     - `GET /redirect` - Redirects to original URLs

## API Endpoints

### Base URL
```
https://15h8ao5kwi.execute-api.eu-north-1.amazonaws.com/prod
```

### 1. Create Short URL
**Endpoint:** `POST /shorten`

**Request Body:**
```json
{
    "long_url": "https://www.bing.com/search?q=google+space+photo&gs_lcrp=EgRlZGdlKgYIAxBFGDsyCQgAEEUYOxj5BzIGCAEQLhhAMgYIAhBFGDsyBggDEEUYOzIGCAQQRRg5MgYIBRBFGEEyBggGEEUYPDIGCAcQRRg8MgYICBBFGDzSAQgzMDc0ajBqMagCALACAA&FORM=ANAB01&PC=U531"
}
```

**Response:**
```json
{
    "short_code": "BOqbVx"
}
```

### 2. Redirect to Original URL
**Endpoint:** `GET /redirect`

**Query Parameter:**
- `short_code`: The generated short code (e.g., `B0gbVx`)

**Response:**
- HTTP 301 Redirect to the original URL
- HTTP 404 if short code not found

## Implementation Details

### Lambda Function Code
The Lambda function handles both operations:

- **POST Request**: Generates a unique 6-character short code and stores the URL mapping in DynamoDB
- **GET Request**: Retrieves the original URL from DynamoDB and returns a 301 redirect

### Short Code Generation
- 6-character alphanumeric codes (letters + digits)
- Randomly generated to ensure uniqueness
- Case-sensitive for increased combination possibilities

### Database Schema
The DynamoDB table uses a simple schema:
- `short_code` (Primary Key): The generated short identifier
- `long_url`: The original URL to redirect to

## Setup and Deployment

### Prerequisites
- AWS Account with appropriate permissions
- AWS CLI configured (optional)
- Postman or similar API testing tool

### Deployment Steps

1. **Create DynamoDB Table**
   - Table Name: `URLShortener`
   - Primary Key: `short_code` (String)

2. **Create Lambda Function**
   - Function Name: `URLShortenerFunction`
   - Runtime: Python 3.x
   - IAM Role with DynamoDB full access permissions

3. **Configure API Gateway**
   - Create REST API: `URLShortenerAPI`
   - Create resources: `/shorten` (POST) and `/redirect` (GET)
   - Integrate with Lambda function
   - Deploy to `prod` stage

4. **Test the Application**
   - Use Postman to test both endpoints
   - Verify URL shortening and redirection functionality

## Testing with Postman

### Example Request
**POST to /shorten**
```
POST https://15h8ao5kwi.execute-api.eu-north-1.amazonaws.com/prod/shorten
Content-Type: application/json

{
    "long_url": "https://www.bing.com/search?q=google+space+photo"
}
```

**Expected Response:**
```json
{
    "short_code": "B0gbVx"
}
```

### Redirect Test
Visit in browser or use GET request:
```
https://15h8ao5kwi.execute-api.eu-north-1.amazonaws.com/prod/redirect?short_code=B0gbVx
```

## Configuration Details

### API Gateway Settings
- **Stage**: `prod`
- **Rate Limiting**: 10,000 requests per second
- **Burst Capacity**: 5,000 requests
- **Caching**: Method-level caching inactive

### IAM Permissions
The Lambda function requires the following permissions:
- `AmazonDynamoDBFullAccess` policy
- Basic Lambda execution role

## Cleanup Instructions

To avoid unnecessary charges, remember to delete:
- DynamoDB table (`URLShortener`)
- Lambda function (`URLShortenerFunction`)
- API Gateway (`URLShortenerAPI`)

## Security Considerations

- The current implementation uses IAM roles for authentication
- Consider adding API key authentication for production use
- Implement input validation and sanitization
- Add rate limiting and throttling policies

## Scalability Features

- Serverless architecture automatically scales with demand
- DynamoDB provides high-performance NoSQL database
- API Gateway handles request routing and throttling
- No infrastructure management required

This URL shortener provides a robust, scalable solution for URL management while leveraging AWS's fully managed services to minimize operational overhead.