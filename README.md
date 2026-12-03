# Baba's Cafe ☕

### A Full-Stack Serverless Web Application Built on AWS

**Live Website:** [https://babas-cafe.com](https://babas-cafe.com)

## Project Overview

Baba's Cafe is a full-stack web application developed using React and AWS serverless technologies. The application provides a dynamic digital cafe menu, allowing visitors to browse menu items, view food images and nutritional information, and sign up by submitting their name and email address.

The project was designed and deployed using AWS cloud services, demonstrating the implementation of a serverless architecture that integrates frontend hosting, content delivery, API management, backend processing, database operations, and custom domain configuration.

## Key Features

- **Dynamic Cafe Menu:** Retrieves menu item details and nutritional information from Amazon DynamoDB.
- **Image Delivery:** Retrieves and displays menu item images stored in Amazon S3.
- **User Registration:** Allows visitors to sign up by submitting their name and email address.
- **Database Integration:** Stores user registration information and menu data in Amazon DynamoDB.
- **Serverless Backend:** Uses AWS Lambda functions to process API requests and handle database operations.
- **REST API Integration:** Connects the React frontend to backend services through Amazon API Gateway.
- **Custom Domain:** Uses the registered domain [babas-cafe.com](https://babas-cafe.com), configured through Amazon Route 53.
- **Content Delivery:** Uses Amazon CloudFront with Origin Access Control (OAC) to securely distribute the frontend hosted in S3.

## AWS Architecture

The application uses a serverless architecture in which AWS managed services handle frontend hosting, backend processing, data storage, and content delivery.

### AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon S3 | Hosts the React application and stores menu item images |
| Amazon CloudFront | Distributes the frontend using a CDN and Origin Access Control |
| Amazon Route 53 | Manages DNS for the custom domain |
| AWS Lambda | Processes backend application logic and database operations |
| Amazon API Gateway | Provides API endpoints connecting the frontend and backend |
| Amazon DynamoDB | Stores menu item details and user registration information |

### Application Workflow

1. Visitors access the application through **babas-cafe.com**.
2. Amazon Route 53 manages DNS resolution and directs visitors to the CloudFront distribution.
3. CloudFront delivers the React frontend hosted in Amazon S3.
4. The React application retrieves menu item images from S3.
5. Menu item details are requested through API Gateway, which invokes the appropriate Lambda functions.
6. Lambda functions retrieve menu information from DynamoDB and return the results to the frontend.
7. When a visitor signs up, their name and email address are submitted through API Gateway.
8. A Lambda function processes the registration and stores the information in DynamoDB.

## Technology Stack

**Frontend**
- React
- JavaScript
- HTML
- CSS

**Backend and Cloud Infrastructure**
- AWS Lambda
- Amazon API Gateway
- Amazon DynamoDB
- Amazon S3
- Amazon CloudFront
- Amazon Route 53

## Repository Structure

```text
aws-serverless-cafe/
│
├── frontend/
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── package-lock.json
│
├── backend/
│   └── lambda-functions/
│
├── infrastructure/
│
└── README.md
```

## Skills Demonstrated

Through the development and deployment of this application, I gained practical experience with:

- Designing and implementing AWS serverless architectures.
- Developing frontend applications using React.
- Integrating REST APIs with AWS API Gateway and Lambda.
- Performing database operations using Amazon DynamoDB.
- Configuring Amazon S3 for static website hosting and object storage.
- Implementing Amazon CloudFront with Origin Access Control.
- Registering and configuring a custom domain using Amazon Route 53.
- Integrating multiple AWS services to build a complete cloud-hosted application.

## Future Enhancements

- Infrastructure as Code using Terraform.

---

**Developed as a personal cloud engineering project to demonstrate practical experience in React development, AWS serverless architecture, and cloud application deployment.**
