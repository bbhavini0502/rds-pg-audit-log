# Automating PostgreSQL Audit Log Extraction and Analysis with Amazon S3

This solution automates the extraction, transformation, and storage of PostgreSQL audit logs from Amazon RDS for PostgreSQL or Amazon Aurora PostgreSQL-Compatible Edition into structured CSV files in Amazon S3.

## Architecture

```
RDS/Aurora PostgreSQL → CloudWatch Logs → AWS Lambda → Amazon S3
     (pgAudit)         (Subscription Filter)  (Parser)   (CSV / YYYY/MM/DD/)
```

## Features

- Automatic extraction of PostgreSQL audit log entries from CloudWatch Logs
- Structured CSV output with timestamp, user, database, action, object, and query fields
- Date-partitioned storage in S3 (audit_logs/YYYY/MM/DD/audit_logs_daily.csv)
- S3 encryption (SSE-S3), versioning, and lifecycle policies (Standard-IA at 90 days, Glacier at 365 days)
- Single CloudFormation stack deployment

## Prerequisites

- An AWS account with permissions to create Lambda, S3, IAM, and CloudWatch Logs resources
- An Amazon RDS for PostgreSQL or Aurora PostgreSQL-Compatible Edition cluster
- The [pgAudit extension](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Appendix.PostgreSQL.CommonDBATasks.Extensions.html#Appendix.PostgreSQL.CommonDBATasks.pgaudit) enabled
- CloudWatch Logs export enabled on your database

### Enable pgAudit

Update your database parameter group:

```
shared_preload_libraries = pgaudit
pgaudit.log = all
log_statement = none
```

### Enable CloudWatch Logs export

```bash
aws rds modify-db-cluster \
  --db-cluster-identifier your-cluster-name \
  --cloudwatch-logs-export-configuration '{"LogTypesToEnable":["postgresql"]}' \
  --region your-region
```

## Deployment

```bash
aws cloudformation deploy \
  --template-file audit-log-processor.yaml \
  --stack-name postgresql-audit-processor \
  --parameter-overrides \
      ClusterName=your-cluster-name \
      BucketName=your-audit-logs-bucket \
  --capabilities CAPABILITY_IAM \
  --region your-region
```

Deployment takes approximately 2–3 minutes.

## Verify

```bash
# List processed audit log files
aws s3 ls s3://your-audit-logs-bucket/audit_logs/ --recursive

# Download and inspect
aws s3 cp s3://your-audit-logs-bucket/audit_logs/2026/05/22/audit_logs_daily.csv .
```

## Output format

| Column | Description |
|--------|-------------|
| timestamp | ISO 8601 timestamp |
| log_level | Severity level |
| user | Database user |
| database | Target database |
| action | SQL operation type (SELECT, INSERT, UPDATE, DELETE, CREATE, ALTER, DROP) |
| object_type | Database object type |
| object_name | Fully qualified object name |
| query | SQL statement text |

## Security considerations

The solution stores full SQL statement text in S3, which can contain sensitive data such as PII in query parameters. Verify that your S3 bucket policy restricts access appropriately and consider enabling Amazon Macie to scan for sensitive data.

## Cleaning up

```bash
aws s3 rm s3://your-audit-logs-bucket --recursive
aws cloudformation delete-stack --stack-name postgresql-audit-processor --region your-region
```

## Cost

For a database generating approximately 10,000 audit entries per day, expect costs under USD $1/month.

## Related resources

- [Amazon Aurora PostgreSQL Auditing](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraPostgreSQL.Auditing.html)
- [pgAudit Extension Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Appendix.PostgreSQL.CommonDBATasks.Extensions.html#Appendix.PostgreSQL.CommonDBATasks.pgaudit)
- [Publishing CloudWatch Logs for Aurora PostgreSQL](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraPostgreSQL.CloudWatch.html)

## License

This library is licensed under the MIT-0 License. See the LICENSE file.
