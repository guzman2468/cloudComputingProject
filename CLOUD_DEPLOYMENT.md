# MavChat — AWS Deployment Guide

This guide provides step-by-step instructions for deploying MavChat on AWS using Docker Desktop and AWS CloudFormation.

The deployment uses HTTP and is intended for demonstration and testing purposes.

## 1. Prerequisites

Before beginning, ensure you have the following:

- A computer running Windows, macOS, or Linux.
- A local copy of the MavChat source code.
- The `mavchat-demo.yaml` CloudFormation template.
- The PostgreSQL database connection string provided by the developer.
- An internet connection.

The database has already been configured. You do not need to create a Supabase account, provision a database, or initialize the database schema.

## 2. Create a Docker Account and Install Docker Desktop

1. Navigate to [Docker Hub](https://hub.docker.com/).
2. Create a free Docker account.
3. Verify your email address.
4. Navigate to the [Docker Desktop download page](https://www.docker.com/products/docker-desktop/).
5. Download Docker Desktop for your operating system.
6. Install Docker Desktop.
7. Launch Docker Desktop and sign in.
8. Wait for the Docker engine to finish starting.

Open a terminal and verify that Docker is installed:

```bash
docker --version
```

Verify that the Docker engine is running:

```bash
docker info
```

Optionally, test Docker by running:

```bash
docker run hello-world
```

Keep Docker Desktop running throughout the deployment process.

## 3. Create an AWS Account

If you already have an AWS account, skip this section.

1. Navigate to [Amazon Web Services](https://aws.amazon.com/).
2. Select **Create an AWS Account**.
3. Complete the account registration process.
4. Configure your billing information.
5. Enable multi-factor authentication (MFA).
6. Sign in to the AWS Management Console.

Once signed in, select the following AWS region using the region selector in the upper-right corner:

```text
US East (N. Virginia) — us-east-1
```

Use this region throughout the deployment process.

Use an authorized IAM identity rather than the AWS root account for everyday operations.

## 4. Install the AWS CLI

Navigate to the [AWS CLI installation guide](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html).

Follow the installation instructions for your operating system.

Once installed, open a terminal and verify the installation:

```bash
aws --version
```

## 5. Configure AWS CLI Credentials

If your AWS CLI is already configured with sufficient permissions to push Docker images to Amazon ECR, skip to Section 6.

### 5.1 Create an IAM User

1. Sign in to the AWS Management Console using an authorized administrator identity.
2. Search for **IAM**.
3. Navigate to **Users**.
4. Select **Create user**.
5. Enter the following username:

```text
mavchat-deployer
```

6. Click **Next**.
7. Select **Attach policies directly**.
8. Search for the following policy:

```text
AmazonEC2ContainerRegistryPowerUser
```

9. Select the policy.
10. Click **Next**.
11. Review the configuration.
12. Click **Create user**.

This IAM user will be used to authenticate with Amazon ECR and upload the Docker image.

CloudFormation deployment must be performed using a separate authorized console identity with sufficient permissions to create the resources defined in the template.

### 5.2 Create an Access Key

1. Select the newly created IAM user.
2. Open the **Security credentials** tab.
3. Scroll down to **Access keys**.
4. Select **Create access key**.
5. Select **Command Line Interface (CLI)**.
6. Acknowledge the security recommendation if prompted.
7. Click **Next**.
8. Click **Create access key**.
9. Save the access key ID and secret access key securely.

The secret access key will only be displayed when it is created.

### 5.3 Configure the AWS CLI

Open a terminal and run:

```bash
aws configure
```

Enter the requested information:

```text
AWS Access Key ID: YOUR_ACCESS_KEY_ID
AWS Secret Access Key: YOUR_SECRET_ACCESS_KEY
Default region name: us-east-1
Default output format: json
```

Verify that the AWS CLI is authenticated:

```bash
aws sts get-caller-identity
```

Ensure that the returned AWS account ID matches the AWS account being used in the Management Console.

If your organization uses AWS IAM Identity Center, you may instead configure the AWS CLI using:

```bash
aws configure sso
```

Never commit AWS credentials to the MavChat repository or include them in the Docker image.

## 6. Generate a Session Secret

MavChat requires a session secret for signing application sessions.

Generate a random session secret using the following terminal command:

```bash
openssl rand -hex 32
```

Alternatively, if Python is installed:

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

Copy the generated value and keep it available for the CloudFormation configuration.

Do not share this value publicly.

## 7. Upload the CloudFormation Template

1. Sign in to the AWS Management Console.
2. Ensure the selected region is **US East (N. Virginia)**.
3. Navigate to [AWS CloudFormation](https://us-east-1.console.aws.amazon.com/cloudformation/home?region=us-east-1#/stacks).
4. Select **Create stack**.
5. Select **With new resources (standard)**.
6. Under **Prepare template**, select **Choose an existing template**.
7. Under **Template source**, select **Upload a template file**.
8. Click **Choose file**.
9. Select the `mavchat-demo.yaml` file provided with the project.
10. Click **Next**.

## 8. Configure the CloudFormation Stack

### 8.1 Stack Name

Enter the following stack name:

```text
mavchat-demo
```

### 8.2 Stack Parameters

Configure the parameters using the following values:

| Parameter | Value |
|---|---|
| `DatabaseUrl` | PostgreSQL connection string provided by the developer |
| `SessionSecret` | Session secret generated in Section 6 |
| `ImageTag` | `latest` |
| `DesiredCount` | `0` |
| `AllowedClientCidr` | `0.0.0.0/0` |

The database connection string should be entered exactly as provided.

A PostgreSQL connection string typically begins with:

```text
postgresql://
```

Or:

```text
postgresql+psycopg://
```

Do not include surrounding quotation marks when entering the connection string.

**Important:** Keep `DesiredCount` set to `0`. The Docker image has not yet been uploaded to Amazon ECR, so the application cannot start at this stage.

### 8.3 Configure Application Access

The `AllowedClientCidr` parameter determines which IP addresses can access MavChat.

The default value:

```text
0.0.0.0/0
```

Allows anyone to access the application over HTTP.

To restrict access to your own computer, determine your public IPv4 address:

```bash
curl -4 https://checkip.amazonaws.com
```

Append `/32` to the returned IP address.

For example:

```text
123.45.67.89/32
```

Enter this value into the `AllowedClientCidr` parameter instead.

Restricting access to your own IP address is recommended for a private demonstration.

### 8.4 Configure Stack Options

Click **Next** to proceed to the stack options page.

Leave all stack options at their default settings.

| Option | Configuration |
|---|---|
| Tags | Leave empty |
| Permissions / IAM role | Leave default |
| Stack failure options | Roll back all stack resources |
| Stack policy | Leave default |
| Rollback configuration | Leave default |
| Notification options | Leave default |
| Termination protection | Disabled |

Click **Next**.

### 8.5 Review and Create the Stack

1. Review the stack configuration.
2. Verify that `DatabaseUrl` and `SessionSecret` are correct.
3. Verify that `DesiredCount` is set to `0`.
4. Acknowledge that AWS CloudFormation might create IAM resources.
5. Click **Submit**.

CloudFormation will automatically provision the AWS resources required by MavChat.

Wait until the stack status changes from:

```text
CREATE_IN_PROGRESS
```

To:

```text
CREATE_COMPLETE
```

This process may take several minutes.

Do not proceed until the stack has finished creating.

## 9. Retrieve the Amazon ECR Repository URI

Once the CloudFormation stack reaches `CREATE_COMPLETE`:

1. Select the `mavchat-demo` stack.
2. Open the **Outputs** tab.
3. Locate the output named `RepositoryUri`.
4. Copy its value.

The repository URI should resemble:

```text
123456789012.dkr.ecr.us-east-1.amazonaws.com/mavchat-demo-repository-xxxxxxxx
```

The AWS account ID and repository name will be different for each deployment.

Use the exact repository URI provided by CloudFormation.

## 10. Prepare the MavChat Source Code

Download or clone the MavChat source code provided by the developer.

Open a terminal and navigate to the root directory of the MavChat project.

```bash
cd /path/to/mavchat
```

The project directory should contain a `Dockerfile`.

Before building the Docker image, ensure that the `.dockerignore` file excludes sensitive files such as `.env`.

An example `.dockerignore` configuration is:

```text
.env
.env.*
!.env.example
.git
.venv
venv
__pycache__
*.pyc
.DS_Store
```

The database connection string, session secret, and S3 configuration will be supplied automatically by AWS when the application starts.

There is no need to manually create a `.env` file for the AWS deployment.

## 11. Build the Docker Image

Ensure Docker Desktop is running.

From the root directory of the MavChat project, execute:

```bash
docker buildx build --platform linux/amd64 -t mavchat:latest --load .
```

This command builds the MavChat Docker image for the Linux AMD64 architecture used by AWS ECS Fargate.

The architecture must be specified even when building from an ARM-based computer, such as an Apple Silicon Mac.

Once the build finishes, verify that the image exists:

```bash
docker images
```

The output should contain an image similar to:

```text
REPOSITORY    TAG       IMAGE ID       SIZE
mavchat       latest    xxxxxxxxxxxx   ...
```

## 12. Authenticate Docker with Amazon ECR

Use the repository URI copied from the CloudFormation Outputs tab.

### macOS, Linux, or Git Bash

Set the repository URI:

```bash
ECR_URI="PASTE_YOUR_REPOSITORY_URI_HERE"
```

Authenticate Docker with Amazon ECR:

```bash
aws ecr get-login-password --region us-east-1 \
  | docker login --username AWS --password-stdin \
  "${ECR_URI%%/*}"
```

### Windows PowerShell

Set the repository URI:

```powershell
$ECR_URI = "PASTE_YOUR_REPOSITORY_URI_HERE"
```

Extract the registry hostname:

```powershell
$ECR_REGISTRY = ($ECR_URI -split "/")[0]
```

Authenticate Docker with Amazon ECR:

```powershell
aws ecr get-login-password --region us-east-1 |
    docker login --username AWS --password-stdin $ECR_REGISTRY
```

If authentication succeeds, the terminal should display:

```text
Login Succeeded
```

Keep the same terminal open for the following steps so the `ECR_URI` variable remains available.

## 13. Tag and Push the Docker Image

### 13.1 Tag the Image

Execute the following command:

```bash
docker tag mavchat:latest "${ECR_URI}:latest"
```

This command works in Bash, Zsh, and PowerShell.

The curly braces surrounding `ECR_URI` are required to ensure that the image tag is interpreted correctly.

### 13.2 Push the Image

Upload the Docker image to Amazon ECR:

```bash
docker push "${ECR_URI}:latest"
```

Wait for all Docker image layers to finish uploading.

### 13.3 Verify the Image

1. Navigate to [Amazon ECR](https://us-east-1.console.aws.amazon.com/ecr/private-registry/repositories).
2. Select the repository created by CloudFormation.
3. Open the **Images** section.
4. Verify that an image with the `latest` tag exists.

The Docker image is now available for AWS ECS to download and run.

## 14. Start the MavChat Application

The CloudFormation stack was initially configured with zero running ECS tasks.

Now that the Docker image has been uploaded, update the stack to start the application.

1. Navigate to AWS CloudFormation.
2. Select the `mavchat-demo` stack.
3. Click **Update**.
4. Select **Use existing template**.
5. Click **Next**.
6. Locate the `DesiredCount` parameter.
7. Change its value from `0` to `1`.
8. Leave all other parameters unchanged.
9. Click **Next**.
10. Leave all stack options at their default settings.
11. Click **Next**.
12. Acknowledge IAM resource creation if prompted.
13. Click **Submit**.

The stack status will change to:

```text
UPDATE_IN_PROGRESS
```

AWS ECS will automatically pull the Docker image from Amazon ECR and start the MavChat container.

Wait until the CloudFormation stack reaches:

```text
UPDATE_COMPLETE
```

This process may take several minutes.

## 15. Verify the ECS Task

1. Navigate to [Amazon ECS](https://us-east-1.console.aws.amazon.com/ecs/v2/clusters).
2. Select the ECS cluster created by CloudFormation.
3. Open the **Services** tab.
4. Select the MavChat service.

The service should display the following:

| Property | Expected Value |
|---|---|
| Desired tasks | 1 |
| Running tasks | 1 |
| Pending tasks | 0 |
| Launch type | Fargate |

Open the **Tasks** tab and select the running task.

The task status should be:

```text
RUNNING
```

### Verify Application Logs

Within the running task, open the **Logs** tab.

A successful application startup should produce logs similar to:

```text
INFO: Started server process [1]
INFO: Waiting for application startup.
INFO: Application startup complete.
INFO: Uvicorn running on http://0.0.0.0:8000
```

These messages indicate that the application has successfully started.

## 16. Access the MavChat Application

1. Navigate to the running ECS task.
2. Locate the **Networking** section.
3. Find the task's public IP address.
4. Copy the public IP address.

If the public IP address is not displayed directly, select the associated Elastic Network Interface (ENI) and locate its public IPv4 address.

Open a web browser and navigate to:

```text
http://YOUR_PUBLIC_IP:8000
```

For example:

```text
http://54.123.45.67:8000
```

The MavChat application should now be accessible.

If the application implements the health endpoint, it can also be tested at:

```text
http://YOUR_PUBLIC_IP:8000/api/health
```

**Important:** Use `http://`, not `https://`.

The public IP address may change whenever the ECS task is restarted or replaced.

## 17. Verify Amazon S3 Storage

The CloudFormation template automatically creates and configures a private Amazon S3 bucket for image attachments.

No manual S3 configuration or additional AWS access keys are required.

To verify that image storage is functioning:

1. Open the deployed MavChat application.
2. Register or sign in using a demonstration account.
3. Open or create a conversation.
4. Upload an image attachment.
5. Verify that the image appears in the conversation.
6. Navigate to [Amazon S3](https://s3.console.aws.amazon.com/s3/buckets).
7. Select the attachments bucket created by CloudFormation.
8. Open the `chat-attachments/` folder.
9. Verify that the uploaded image exists.

The S3 bucket is private and should not be configured for public access.

## 18. Verify Application Functionality

Use the following checklist to confirm that the application has been deployed successfully:

- [ ] Application loads in the web browser.
- [ ] User registration works.
- [ ] User login works.
- [ ] User logout works.
- [ ] Database connectivity works.
- [ ] Conversations can be created.
- [ ] Messages can be sent.
- [ ] Messages can be received in real time.
- [ ] Image attachments can be uploaded.
- [ ] Image attachments can be viewed.
- [ ] Uploaded images appear in Amazon S3.
- [ ] Application logs appear in Amazon CloudWatch.
- [ ] ECS maintains one running task.

## 19. Troubleshooting

### 19.1 CloudFormation Update Takes Too Long

If CloudFormation remains in `UPDATE_IN_PROGRESS` for an extended period, the ECS service may be experiencing application startup failures.

1. Navigate to Amazon ECS.
2. Select the MavChat cluster.
3. Open the **Tasks** tab.
4. Check whether tasks are repeatedly stopping.
5. Select one of the stopped tasks.
6. Open the **Logs** tab.
7. Review the application error messages.

The following stopped reason indicates that the application container has exited:

```text
Essential container in task exited
```

ECS may repeatedly attempt to restart the application until the deployment succeeds or fails.

### 19.2 Invalid Database Connection String

If the application fails during database initialization, verify that the database connection string was entered correctly.

For example, the following error indicates an invalid PostgreSQL dialect:

```text
sqlalchemy.exc.NoSuchModuleError:
Can't load plugin: sqlalchemy.dialects:ostgresql
```

The connection string must begin with:

```text
postgresql://
```

Or:

```text
postgresql+psycopg://
```

To correct the database connection string while the service is repeatedly restarting:

1. Navigate to AWS Secrets Manager.
2. Locate the database URL secret created by CloudFormation.
3. Select **Retrieve secret value**.
4. Select **Edit**.
5. Correct the database connection string.
6. Save the changes.

New ECS tasks will retrieve the updated secret when they start.

Once CloudFormation is stable, update the `DatabaseUrl` stack parameter to match the corrected connection string.

If the application is already running, a new ECS deployment is required to load the updated secret.

### 19.3 Docker Image Cannot Be Pulled

If ECS reports:

```text
CannotPullContainerError
```

Verify that:

- The Docker image was successfully uploaded to Amazon ECR.
- The image has the correct tag.
- The CloudFormation `ImageTag` parameter matches the uploaded image.
- The image was built for `linux/amd64`.
- The correct AWS region and account are being used.

### 19.4 Application Cannot Be Accessed

If the application does not load in the browser, verify that:

- The ECS task is running.
- The correct public IP address is being used.
- The URL includes port `8000`.
- The URL begins with `http://`.
- The security group allows connections from your IP address.
- The application is listening on `0.0.0.0:8000`.

### 19.5 Image Uploads Fail

If image attachments cannot be uploaded, verify that:

- The S3 bucket exists.
- The ECS task is running.
- The application has the correct S3 environment variables.
- The ECS task role has permission to access the bucket.
- The application is using the AWS credentials provided by ECS.

Review the ECS application logs for additional error information.

## 20. Deploy Application Updates

If changes are made to the MavChat source code, rebuild and upload the Docker image.

Using a new image tag is recommended for each update.

### Build the Updated Image

```bash
docker buildx build --platform linux/amd64 -t mavchat:v2 --load .
```

### Tag the Updated Image

```bash
docker tag mavchat:v2 "${ECR_URI}:v2"
```

### Push the Updated Image

```bash
docker push "${ECR_URI}:v2"
```

If the ECR authentication has expired, repeat Section 12 before pushing the image.

### Update the CloudFormation Stack

1. Navigate to AWS CloudFormation.
2. Select the `mavchat-demo` stack.
3. Click **Update**.
4. Select **Use existing template**.
5. Change `ImageTag` from `latest` to `v2`.
6. Keep `DesiredCount` set to `1`.
7. Leave all other parameters and stack options unchanged.
8. Submit the update.
9. Wait for `UPDATE_COMPLETE`.

ECS will automatically deploy the updated application.

Retrieve the running task's public IP address again, as it may have changed.

## 21. Temporarily Stop the Application

The application can be stopped without deleting the AWS infrastructure.

1. Navigate to AWS CloudFormation.
2. Select the `mavchat-demo` stack.
3. Click **Update**.
4. Select **Use existing template**.
5. Change `DesiredCount` from `1` to `0`.
6. Leave all other parameters unchanged.
7. Submit the update.
8. Wait for `UPDATE_COMPLETE`.

ECS will stop the running container.

This stops Fargate compute usage and releases the task's public IP address. However, Amazon ECR, Amazon S3, Secrets Manager, and CloudWatch may continue to incur charges.

To restart the application, repeat these steps and change `DesiredCount` back to `1`.

## 22. Permanently Delete the Deployment

When the demonstration is complete, delete the CloudFormation stack to avoid unnecessary ongoing AWS charges.

### 22.1 Stop the Application

Follow Section 21 to set `DesiredCount` to `0`.

Wait for the running ECS task to stop.

This prevents the application from uploading additional images during cleanup.

### 22.2 Empty the Amazon S3 Bucket

CloudFormation cannot automatically delete a nonempty S3 bucket.

1. Navigate to Amazon S3.
2. Locate the attachments bucket created by CloudFormation.
3. Select the bucket.
4. Click **Empty**.
5. Follow the confirmation instructions.
6. Wait until all objects have been deleted.

**Warning:** This permanently deletes image attachments stored in the bucket.

### 22.3 Delete the CloudFormation Stack

1. Navigate to AWS CloudFormation.
2. Select the `mavchat-demo` stack.
3. Click **Delete**.
4. Confirm the deletion.
5. Wait until the stack reaches `DELETE_COMPLETE` or disappears from the active stacks list.

CloudFormation will automatically delete the AWS resources created by the template, including the ECR repository and its Docker images.

If the stack reaches `DELETE_FAILED`, open the **Events** tab to identify the resource preventing deletion.

### 22.4 Remove AWS CLI Credentials

If the IAM user was created exclusively for this deployment:

1. Navigate to AWS IAM.
2. Select **Users**.
3. Select `mavchat-deployer`.
4. Open the **Security credentials** tab.
5. Deactivate and delete the access key.
6. Delete the IAM user if it is no longer needed.

The IAM user was created outside CloudFormation and is therefore not automatically deleted with the stack.

### 22.5 Verify AWS Billing

Navigate to [AWS Billing and Cost Management](https://console.aws.amazon.com/costmanagement/home#/bills).

Verify that no unexpected AWS resources remain active.

Previously incurred charges will remain on the bill. Billing information may take time to update.

Deleting the CloudFormation stack does not delete the PostgreSQL database provided by the developer. Do not attempt to delete or modify the shared database during cleanup.

## 23. Important Notes

- This deployment is intended for demonstration and testing purposes only.
- The application uses HTTP rather than HTTPS.
- Only demonstration accounts and non-sensitive data should be used.
- The application runs using a single ECS Fargate task.
- The application's public IP address may change after restarting or updating the ECS task.
- Database credentials and session secrets must not be committed to the source code repository.
- The provided database may be shared with other MavChat deployments.
- AWS resources may incur charges while they exist.
- Delete the CloudFormation stack when the demonstration is complete.