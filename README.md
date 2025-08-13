# Securing-Data-in-AWS-S3-Buckets
This project demonstrates how to create and secure an Amazon S3 bucket by following AWS best practices.
The steps include:

- Creating a bucket with no public access.
- Enabling bucket versioning for data recovery.
- Enabling server-side encryption for data at rest.
- Editing the bucket policy for controlled access.
- Enabling access logging for auditing and monitoring.

## Creating the S3 Bucket
- Bucket name: project333bucket
- Public access: Blocked for all requests
- Versioning: Enabled

<img width="1435" height="693" alt="Screenshot 2025-08-13 at 16 30 45" src="https://github.com/user-attachments/assets/9c47b47b-d953-4a48-9555-f2c2011e905d" />

## Enabling Server-Side Encryption
Encryption type: AWS KMS (Key Management Service)
Key type: AWS-managed KMS key
This ensures that all objects stored in the bucket are encrypted at rest.

<img width="1415" height="479" alt="Screenshot 2025-08-13 at 16 37 37" src="https://github.com/user-attachments/assets/80c58bed-9751-4f44-ae6f-19d1cef93c30" />

## Editing the Bucket Policy
- Applied a least-privilege access policy allowing only a specific AWS IAM user to read bucket objects.
- Ensures no anonymous or unauthorised access is permitted.

<img width="1439" height="722" alt="Screenshot 2025-08-13 at 17 15 21" src="https://github.com/user-attachments/assets/7d484817-f300-49fa-abda-d4bfe57c445d" />

## Enabling Access Logs
- Configured Server Access Logging to record all requests made to the bucket.
- Logs stored in a separate bucket.
- Useful for auditing, troubleshooting, and detecting suspicious activity.

<img width="1433" height="753" alt="Screenshot 2025-08-13 at 17 36 27" src="https://github.com/user-attachments/assets/a30cbf7f-425c-4a3d-9740-e46304c4861e" />

## Key Security Best Practices Implemented
- Blocked all public access to the bucket.
- Enabled versioning to protect against accidental deletions or overwrites.
- Used KMS encryption for data security at rest.
- Applied least privilege access policies.
- Enabled access logging for monitoring.

## Conclusion

This project demonstrates how to create and secure an Amazon S3 bucket using AWS best practices. By implementing strict access controls, enabling encryption, activating versioning, and configuring access logging, I ensured that stored data remains protected, auditable, and recoverable.

These steps are essential for any cloud environment that prioritises data confidentiality, integrity, and availability. The configurations applied here can be adapted for production environments to meet compliance requirements and reduce the risk of data breaches.


