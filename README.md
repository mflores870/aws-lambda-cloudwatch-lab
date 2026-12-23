# AWS Lambda and CloudWatch Lab

A guided AWS Academy lab completed during my Cloud Computing coursework at Northwest Vista College. I practiced working with Amazon S3, AWS Lambda, and Amazon CloudWatch Logs.

## What I practiced

- Created an S3 bucket for the lab.
- Worked with a Lambda function and reviewed its CloudWatch log events.
- Identified invocation messages, content-type output, and execution details in the logs.

## Evidence

### S3 bucket

The console confirms bucket creation. Identifying information has been removed.

![S3 bucket creation](s3-bucket.png)

### CloudWatch Logs

The log shows a Lambda invocation, an `image/png` content-type message, and a report with execution details. Request identifiers have been removed.

![CloudWatch log events](cloudwatch-log-events.png)

## What I learned

CloudWatch Logs can help me investigate whether a Lambda function ran and what it logged. If a function behaves unexpectedly, I would review the log messages and errors, then check its configuration and permissions.

## Resources

- [AWS Lambda logging with CloudWatch](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html)
- [AWS Lambda documentation](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)

This repository contains redacted evidence from a guided lab. Function source code and trigger configuration are not included.
