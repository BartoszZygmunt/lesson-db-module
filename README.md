# Universal Terraform RDS Module

This repository contains a reusable Terraform module for provisioning AWS RDS resources in two different modes:

- **Standard MySQL RDS instance** (`use_aurora = false`)
- **Aurora MySQL cluster** (`use_aurora = true`)

The module provides a single, flexible interface that allows switching between a classic RDS deployment and an Aurora-based deployment depending on project requirements.

## Features

- Supports both **classic RDS MySQL** and **Aurora MySQL**
- Allows switching between deployment types using the `use_aurora` variable
- Supports custom engine version and instance class
- Can be deployed into selected subnets inside a chosen VPC
- Useful as a reusable infrastructure module across multiple environments

## Usage

Example configuration:

```hcl
module "rds" {
  source = "./modules/rds"

  # Logical name of the project or environment.
  # Usually used as part of naming AWS resources.
  project_name = "example"

  # Set to false to create a standard MySQL RDS instance.
  # Set to true to create an Aurora MySQL cluster.
  use_aurora = false

  # Database engine type.
  # Typically "mysql" for standard RDS or Aurora-compatible MySQL.
  engine = "mysql"

  # Database engine version.
  # Make sure the selected version is supported in your AWS region.
  engine_version = "8.0"

  # Instance type used by the database.
  # For example: db.t3.micro for small test environments.
  instance_class = "db.t3.micro"

  # Enables Multi-AZ deployment for higher availability.
  # Mainly relevant for standard RDS deployments.
  multi_az = false

  # ID of the VPC where the database resources will be created.
  vpc_id = "vpc-xxxx"

  # List of subnet IDs used for the DB subnet group.
  # These should normally be private subnets in different availability zones.
  subnet_ids = ["subnet-a", "subnet-b"]

  # Master username for the database.
  db_username = "admin"

  # Master password for the database.
  # Do not hardcode passwords in production environments.
  # Prefer Secrets Manager, SSM Parameter Store, or sensitive Terraform variables.
  db_password = "password123"
}