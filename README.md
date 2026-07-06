# AWS Lambda MicroVM Demo

A simple Python HTTP server application running on AWS Lambda MicroVMs, demonstrating instant startup and state preservation.

## 📋 Prerequisites

1. **S3 Bucket** - To store application artifacts
2. **IAM Build Role** - For Lambda to build MicroVM images
3. **Update/ Install the latest version of AWS CLI on your local machine** - https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html

### Create IAM Build Role

Create a role with this trust policy:
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "lambda.amazonaws.com" },
    "Action": ["sts:AssumeRole", "sts:TagSession"]
  }]
}
```

Attach permissions policy (replace `<your-bucket-name>`):
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject"],
      "Resource": "arn:aws:s3:::<your-bucket-name>/*"
    },
    {
      "Effect": "Allow",
      "Action": ["logs:CreateLogGroup", "logs:CreateLogStream", "logs:PutLogEvents"],
      "Resource": "arn:aws:logs:*:*:*"
    }
  ]
}
```

## 🚀 Quick Start

### Step 1: Package and Upload

```bash
zip app.zip app.py Dockerfile
aws s3 cp app.zip s3://<your-bucket-name>/app.zip
```

### Step 2: Create MicroVM Image

```bash
aws lambda-microvms create-microvm-image \
  --name python-microvm-demo \
  --code-artifact uri=s3://<your-bucket-name>/app.zip \
  --base-image-arn arn:aws:lambda:us-east-1:aws:microvm-image:al2023-1 \
  --build-role-arn arn:aws:iam::<account-id>:role/MicrovmBuildRole
```

### Step 3: Check Build Status

```bash
aws lambda-microvms get-microvm-image \
  --image-identifier python-microvm-demo
```

Wait until `state` shows `CREATED`.

### Step 4: Run MicroVM

```bash
aws lambda-microvms run-microvm \
  --image-identifier python-microvm-demo \
  --ingress-network-connectors "arn:aws:lambda:us-east-1:aws:network-connector:aws-network-connector:ALL_INGRESS" \
  --egress-network-connectors "arn:aws:lambda:us-east-1:aws:network-connector:aws-network-connector:INTERNET_EGRESS" \
  --idle-policy '{"autoResumeEnabled":true,"maxIdleDurationSeconds":900,"suspendedDurationSeconds":300}'
```

Note the `microvmId` and `endpoint` from the response.

### Step 5: Generate Auth Token

```bash
aws lambda-microvms create-microvm-auth-token \
  --microvm-identifier <microvm-id> \
  --expiration-in-minutes 30 \
  --allowed-ports '[{"allPorts":{}}]'
```

### Step 6: Test Your MicroVM

```bash
curl -X GET \
  -H "X-aws-proxy-auth: <your-token>" \
  https://<your-endpoint>
```

Expected response:
```json
{
  "message": "Hello from Lambda MicroVM!",
  "uptime_seconds": 2.34,
  "requests_served": 1,
  "pid": 1234
}
```

## 🧹 Cleanup

```bash
aws lambda-microvms terminate-microvm \
  --microvm-identifier <microvm-id>
```

## 📝 What's Inside

- **app.py** - Python HTTP server with request tracking and uptime monitoring
- **Dockerfile** - Container definition using Lambda MicroVM base image
- **commands.sh** - Sample curl command template

## 🔑 Key Features

- **Instant Startup** - Pre-initialized state, no cold starts
- **State Preservation** - Uptime and request counters persist across requests
- **Auto Suspend/Resume** - Automatically manages idle resources
- **HTTPS Access** - Secure endpoint with token-based authentication

## 📚 Resources

- [Lambda MicroVMs Documentation](https://docs.aws.amazon.com/lambda/latest/dg/microvms-getting-started.html)
