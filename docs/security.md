# Security Configuration

## ALB Security Group
- Allow HTTP (80)
- Allow HTTPS (443)

## EC2 Security Group
- Allow traffic only from ALB

## Database Security Group
- Allow MySQL access only from EC2 instances

## Bastion Host
- Used for secure SSH access