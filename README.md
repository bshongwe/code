# AWS Services Examples and Tutorials

This repository contains practical examples, scripts, and configurations for various AWS services. It serves as a hands-on learning resource for AWS cloud services, providing code samples, CLI commands, and infrastructure-as-code templates.

## 🏗️ AWS Services Architecture Overview

```mermaid
graph TB
    subgraph "Compute Services"
        EC2[EC2 Instances]
        Lambda[AWS Lambda]
        AG[API Gateway]
    end
    
    subgraph "Storage Services"
        S3[Amazon S3]
        EBS[Elastic Block Store]
        EFS[Elastic File System]
    end
    
    subgraph "Security & Management"
        KMS[Key Management Service]
        SSM[Systems Manager]
        IAM[IAM Roles & Policies]
    end
    
    subgraph "Networking"
        R53[Route 53]
        SG[Security Groups]
        EIP[Elastic IP]
    end
    
    subgraph "Messaging & Analytics"
        SQS[Simple Queue Service]
        Kinesis[Kinesis Data Streams]
        Athena[Amazon Athena]
    end
    
    subgraph "Infrastructure as Code"
        CF[CloudFormation]
        CLI[AWS CLI]
    end
    
    AG --> Lambda
    EC2 --> EBS
    EC2 --> EFS
    EC2 --> SG
    EC2 --> EIP
    S3 --> Athena
    Lambda --> SSM
    Lambda --> KMS
    CF --> EC2
    CF --> S3
    CF --> SG
    CLI --> SQS
    CLI --> Kinesis
    CLI --> KMS
```

## 📁 Repository Structure

### 🚀 Compute Services

#### `api-gateway/`
- **lambda-code.py** - Simple AWS Lambda function example for API Gateway integration
  - Basic HTTP response handler
  - JSON response formatting
  - CORS headers setup

#### `ec2-fundamentals/`
- **ec2-user-data.sh** - EC2 instance bootstrap script
  - Apache HTTP server installation and configuration
  - Basic web server setup for Amazon Linux

### 🗄️ Storage Services

#### `s3/`
Static website hosting examples and CORS configuration:
- **index.html** - Main webpage with image display
- **index-with-fetch.html** - CORS demonstration with fetch API
- **extra-page.html** - Additional page for CORS testing
- **coffee.jpg**, **beach.jpg** - Sample images
- **CORS_CONFIG.json** - S3 bucket CORS configuration

#### `s3-advanced/`
Advanced S3 features and security:
- **pre-signed-url.sh** - Generate pre-signed URLs for secure file access
- **mfa-delete.sh** - Multi-factor authentication for S3 object deletion
- **athena-s3-access-logs.sql** - Analyze S3 access logs using Amazon Athena

#### `ebs/`
- **commands.txt** - EBS volume management and performance testing references

#### `efs/`
- **efs.sh** - Elastic File System setup and mounting instructions

### 🔒 Security & Access Management

#### `kms/`
AWS Key Management Service examples:
- **kms-demo-cli.sh** - File encryption and decryption using KMS
- **ExampleSecretFile.txt** - Sample file for encryption demos

#### `ssm/`
AWS Systems Manager Parameter Store:
- **cli.sh** - Parameter retrieval commands with various options
- **handler.py** - Lambda function for accessing SSM parameters

### 🌐 Networking Services

#### `route53/`
- **user-data.sh** - EC2 user data script displaying availability zone information

### 📨 Messaging & Streaming

#### `sqs/`
- **sqs.sh** - Amazon Simple Queue Service CLI operations
  - Queue management
  - Message sending, receiving, and deletion

#### `kinesis/`
- **kinesis-data-streams.sh** - Kinesis Data Streams producer and consumer examples

### 🏗️ Infrastructure as Code

#### `cloudformation/`
CloudFormation templates for AWS resource provisioning:
- **0-just-ec2.yaml** - Basic EC2 instance template
- **1-ec2-with-sg-eip.yaml** - EC2 with security groups and Elastic IP
  - Parameterized template
  - Multiple security group configurations
  - Output values demonstration

### 🛠️ CLI & Utilities

#### `cli/`
- **ec2-metadata.sh** - EC2 instance metadata retrieval script

## 📊 Repository File Structure

```mermaid
graph TD
    Root[AWS Examples Repository] --> A[api-gateway/]
    Root --> B[cli/]
    Root --> C[cloudformation/]
    Root --> D[ebs/]
    Root --> E[ec2-fundamentals/]
    Root --> F[efs/]
    Root --> G[kinesis/]
    Root --> H[kms/]
    Root --> I[route53/]
    Root --> J[s3/]
    Root --> K[s3-advanced/]
    Root --> L[sqs/]
    Root --> M[ssm/]
    
    A --> A1[lambda-code.py]
    B --> B1[ec2-metadata.sh]
    C --> C1[0-just-ec2.yaml]
    C --> C2[1-ec2-with-sg-eip.yaml]
    D --> D1[commands.txt]
    E --> E1[ec2-user-data.sh]
    F --> F1[efs.sh]
    G --> G1[kinesis-data-streams.sh]
    H --> H1[kms-demo-cli.sh]
    H --> H2[ExampleSecretFile.txt]
    I --> I1[user-data.sh]
    J --> J1[index.html]
    J --> J2[coffee.jpg]
    J --> J3[CORS_CONFIG.json]
    K --> K1[pre-signed-url.sh]
    K --> K2[mfa-delete.sh]
    K --> K3[athena-s3-access-logs.sql]
    L --> L1[sqs.sh]
    M --> M1[cli.sh]
    M --> M2[handler.py]
    
    classDef pythonFile fill:#3776ab,stroke:#fff,color:#fff
    classDef shellScript fill:#89e051,stroke:#333,color:#333
    classDef yamlFile fill:#cb171e,stroke:#fff,color:#fff
    classDef htmlFile fill:#e34c26,stroke:#fff,color:#fff
    classDef jsonFile fill:#000,stroke:#fff,color:#fff
    classDef sqlFile fill:#336791,stroke:#fff,color:#fff
    classDef txtFile fill:#888,stroke:#333,color:#333
    classDef imgFile fill:#ff6b6b,stroke:#fff,color:#fff
    
    class A1,M2 pythonFile
    class B1,E1,F1,G1,H1,I1,K1,K2,L1,M1 shellScript
    class C1,C2 yamlFile
    class J1 htmlFile
    class J3 jsonFile
    class K3 sqlFile
    class D1,H2 txtFile
    class J2 imgFile
```

## 🚀 Getting Started

### Prerequisites
- AWS CLI installed and configured
- Appropriate AWS IAM permissions for the services you want to use
- Basic familiarity with AWS services

### Usage Examples

#### 1. Deploy a Simple EC2 Instance
```bash
cd cloudformation/
aws cloudformation create-stack --stack-name my-ec2-stack --template-body file://0-just-ec2.yaml
```

#### 2. Set up S3 Static Website
```bash
cd s3/
# Upload files to your S3 bucket
aws s3 cp index.html s3://your-bucket-name/
aws s3 cp coffee.jpg s3://your-bucket-name/
# Configure CORS if needed
aws s3api put-bucket-cors --bucket your-bucket-name --cors-configuration file://CORS_CONFIG.json
```

#### 3. Encrypt/Decrypt Files with KMS
```bash
cd kms/
# Follow the commands in kms-demo-cli.sh
./kms-demo-cli.sh
```

#### 4. Work with SQS
```bash
cd sqs/
# Execute SQS operations
./sqs.sh
```

## 🔄 Common AWS Workflows

### S3 Static Website with CORS
```mermaid
sequenceDiagram
    participant U as User Browser
    participant S3A as S3 Bucket A (Main Site)
    participant S3B as S3 Bucket B (Resources)
    
    U->>S3A: Request index.html
    S3A->>U: Return HTML with fetch script
    U->>S3B: CORS preflight request
    S3B->>U: CORS headers response
    U->>S3B: Fetch extra-page.html
    S3B->>U: Return content
    Note over U,S3B: CORS configuration enables cross-origin requests
```

### EC2 with CloudFormation Deployment
```mermaid
flowchart TD
    A[CloudFormation Template] --> B{Template Type}
    B -->|Basic| C[EC2 Instance Only]
    B -->|Advanced| D[EC2 + Security Groups + EIP]
    
    C --> E[Launch EC2]
    D --> F[Create Security Groups]
    F --> G[Launch EC2]
    G --> H[Assign Elastic IP]
    
    E --> I[User Data Script Execution]
    H --> I
    I --> J[Apache Installation]
    J --> K[Web Server Ready]
    
    style A fill:#e1f5fe
    style K fill:#e8f5e8
```

### KMS Encryption Workflow
```mermaid
flowchart LR
    A[Plain Text File] --> B[AWS KMS Encrypt]
    B --> C[Encrypted Base64]
    C --> D[Base64 Decode]
    D --> E[Binary Encrypted File]
    
    E --> F[AWS KMS Decrypt]
    F --> G[Decrypted Base64]
    G --> H[Base64 Decode]
    H --> I[Original Plain Text]
    
    style A fill:#e8f5e8
    style I fill:#e8f5e8
    style E fill:#ffebee
```

## 📚 Learning Path

```mermaid
graph LR
    A[1. EC2 Fundamentals] --> B[2. S3 Storage]
    B --> C[3. Security with KMS]
    C --> D[4. Messaging with SQS]
    D --> E[5. Infrastructure as Code]
    E --> F[6. Advanced Topics]
    
    subgraph "Foundation"
        A
        B
    end
    
    subgraph "Security & Communication"
        C
        D
    end
    
    subgraph "Advanced"
        E
        F
    end
    
    style A fill:#e1f5fe
    style B fill:#e8f5e8
    style C fill:#fff3e0
    style D fill:#fce4ec
    style E fill:#f3e5f5
    style F fill:#ffebee
```

### Detailed Learning Steps:

1. **Start with EC2 Fundamentals** - Learn basic compute concepts
2. **Explore S3** - Understand object storage and static websites
3. **Security with KMS** - Learn encryption and key management
4. **Messaging with SQS** - Understand queue-based communication
5. **Infrastructure as Code** - Use CloudFormation for resource management
6. **Advanced Topics** - Explore Kinesis, SSM, and advanced S3 features

## 🔧 Configuration Notes

- **Region Configuration**: Many scripts reference specific AWS regions (us-east-1, eu-west-2, eu-west-3). Update these to match your preferred region.
- **Resource Names**: Replace placeholder values (bucket names, queue URLs, etc.) with your actual resource names.
- **IAM Permissions**: Ensure your AWS credentials have the necessary permissions for each service.

## 📖 Additional Resources

- [AWS Documentation](https://docs.aws.amazon.com/)
- [AWS CLI Reference](https://docs.aws.amazon.com/cli/)
- [CloudFormation User Guide](https://docs.aws.amazon.com/cloudformation/)

## ⚠️ Important Notes

- **Costs**: Some AWS services incur charges. Monitor your usage and clean up resources when done.
- **Security**: The examples use permissive security settings for demonstration. Implement proper security practices in production.
- **Regions**: Ensure all resources are created in the same region to avoid cross-region charges and latency.

## 🤝 Contributing

Feel free to add more examples, improve existing scripts, or update documentation to help others learn AWS services effectively.

---

*This repository is for educational purposes. Always follow AWS best practices and security guidelines in production environments.*
