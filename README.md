
# MedSys Health Solutions – AWS Cloud Infrastructure Design

## Project Overview

This individual academic project focuses on designing a scalable, secure, and reliable AWS-based cloud infrastructure for MedSys Health Solutions Ltd., a healthcare service provider operating across more than 40 clinics.

The project analyses the limitations of the organization's existing on-premises IT infrastructure and proposes a cloud-based solution using Amazon Web Services (AWS) to improve system performance, scalability, security, and operational efficiency.

The proposed architecture supports healthcare applications, patient record management, medical image storage, database services, and secure access across multiple clinics.

## Project Objectives

- Analyse the limitations of existing on-premises infrastructure.
- Evaluate cloud computing as a solution for healthcare organizations.
- Design a scalable AWS cloud infrastructure.
- Identify suitable AWS services for computing, storage, databases, and networking.
- Improve data security, availability, and disaster recovery.
- Develop a cloud migration and operational strategy.

## Analysis of Existing Infrastructure

The existing infrastructure uses on-premises virtualized servers and internal hosting.

### Identified Challenges

**Technical Issues**
- Performance problems during peak clinic hours.
- Limited infrastructure scalability.
- Legacy system limitations.

**Operational Issues**
- High maintenance requirements.
- Manual backup processes.
- Dependency on IT staff.

**Security Issues**
- Cybersecurity threats.
- Data protection challenges.
- Backup reliability concerns.

### Business Requirements

The proposed solution considers:
- Support for more than 40 clinics.
- Approximately 250–300 daily users.
- Around 4 TB of existing data.
- Expected data growth of 150–200 GB per month.
- Improved system response times.
- Secure access to sensitive patient records.
- Support for future business expansion.

## Proposed AWS Cloud Architecture

The proposed solution uses AWS cloud services to create a secure and scalable infrastructure.

![AWS Architecture Diagram](Diagram_Plan.png)

### AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon EC2 | Hosts healthcare web applications using virtual servers. |
| Amazon S3 | Stores medical images, reports, and documents. |
| Amazon RDS | Manages structured patient and operational databases. |
| Amazon VPC | Provides an isolated network environment. |
| AWS IAM | Manages user identities and access permissions. |
| AWS WAF | Protects web applications from malicious requests. |
| AWS KMS | Manages encryption keys. |
| Amazon CloudWatch | Monitors system performance and generates alerts. |
| Application Load Balancer | Distributes incoming application traffic. |
| Auto Scaling | Adjusts computing capacity based on demand. |
| Amazon Route 53 | Provides DNS and domain name routing. |
| Amazon SES | Supports email notifications. |
| AWS Backup | Supports centralized backup management. |

## Architecture Design

The proposed infrastructure follows a layered cloud architecture.

### 1. User Access Layer
Users access the healthcare application through web browsers using HTTP/HTTPS requests.

### 2. Traffic Management Layer
Amazon Route 53 and Application Load Balancer manage domain routing and distribute incoming traffic.

### 3. Compute Layer
Amazon EC2 instances host the web application, while Auto Scaling adjusts computing resources according to user demand.

### 4. Database Layer
Amazon RDS stores structured information, including patient records, appointments, and billing details.

### 5. Storage Layer
Amazon S3 stores unstructured healthcare data, including medical images, reports, and documents.

### 6. Networking and Security Layer
Amazon VPC provides network isolation, while IAM, WAF, and KMS support access control and data protection.

### 7. Monitoring and Backup Layer
Amazon CloudWatch monitors system performance, while AWS Backup supports automated backup management.

## Security Features

The proposed architecture incorporates multiple security measures to protect sensitive healthcare information.

- **IAM:** Controls access permissions for authorized users.
- **VPC:** Provides an isolated network environment.
- **AWS WAF:** Helps protect web applications against common attacks.
- **AWS KMS:** Manages encryption keys.
- **Encryption:** Protects sensitive data at rest and in transit.
- **Private Subnets:** Restrict direct public access to database resources.
- **Backup Management:** Supports data recovery and business continuity.

## Cloud Migration Strategy

A gradual migration approach was proposed to minimize operational disruption.

1. **Infrastructure Assessment:** Analyse existing servers, applications, databases, and storage requirements.
2. **Initial Testing:** Migrate selected application components and test their functionality.
3. **Data Migration:** Transfer patient records to Amazon RDS and medical files to Amazon S3.
4. **Gradual Deployment:** Move application traffic gradually to the new AWS infrastructure.
5. **Monitoring and Optimization:** Monitor performance, security, and resource utilization.

### Minimizing Downtime

- Perform migration during low-traffic periods.
- Maintain the existing infrastructure during initial testing.
- Transfer data in manageable batches.
- Verify data integrity before switching systems.

## Benefits of the Proposed Solution

- **Scalability:** Auto Scaling supports changing user demand.
- **Performance:** Load balancing improves traffic distribution.
- **Availability:** Redundant computing resources and database availability options support service continuity.
- **Security:** IAM, VPC, WAF, and encryption strengthen data protection.
- **Storage:** Amazon S3 supports growing medical image and document storage requirements.
- **Cost Efficiency:** Pay-as-you-go pricing reduces upfront hardware investment.
- **Disaster Recovery:** Backup services support data protection and recovery.

## Risks and Mitigation Strategies

| Risk | Mitigation |
|---|---|
| Internet dependency | Reliable internet connections and backup links. |
| Unexpected cloud costs | AWS Budgets and resource monitoring. |
| Infrastructure complexity | IT staff training and documentation. |
| Vendor lock-in | Use standardized technologies and portable application designs. |
| Security misconfiguration | Access controls, security reviews, and monitoring. |

## Key Learning Outcomes

Through this individual project, I explored:

- Designing AWS-based cloud infrastructure.
- Understanding cloud computing and virtualization.
- Working with AWS compute, storage, and database services.
- Designing secure cloud networking environments.
- Understanding IAM, encryption, and access management.
- Planning cloud migration strategies.
- Analysing cloud infrastructure risks and benefits.
- Understanding monitoring, backup, and disaster recovery.

## Technologies and Concepts

**Cloud Platform**
- Amazon Web Services (AWS)

**Compute and Networking**
- Amazon EC2
- Amazon VPC
- Application Load Balancer
- Auto Scaling
- Amazon Route 53

**Storage and Databases**
- Amazon S3
- Amazon RDS

**Security**
- AWS IAM
- AWS WAF
- AWS KMS

**Monitoring and Management**
- Amazon CloudWatch
- AWS Backup
- Amazon SES

## Project Information

- **Project:** MedSys Health Solutions – AWS Cloud Infrastructure Design
- **Module:** Cloud Infrastructure & Design
- **Module Code:** COMP50061
- **Level:** 05
- **Project Type:** Individual Academic Assignment
- **Cloud Platform:** Amazon Web Services (AWS)

## Author

**Shehana Rizmi Lanthra**

---

**Note:** This project involved individual research, infrastructure analysis, and proposed AWS architecture design. The solution represents a conceptual cloud infrastructure proposal and does not claim a fully deployed AWS environment.
