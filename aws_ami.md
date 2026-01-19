# AWS AMI creation and management

## Introduction

### Vocabulary

AMI - Amazon Machine Image.

### References

- [Import a VM to Amazon EC2 as an image using VM Import/Export](https://docs.aws.amazon.com/vm-import/latest/userguide/vmimport-image-import.html)
- [Amazon Machine Images in Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html)
- [Troubleshooting VM Import/Export](https://docs.aws.amazon.com/vm-import/latest/userguide/vmimport-troubleshooting.html)
- [Help with EC2 Image Import – "InvalidParameter:..."](https://repost.aws/questions/QUHRLRzBBRQaedogxzmm_tzQ/help-with-ec-2-image-import-invalid-parameter-the-service-role-provided-does-not-exist-or-does-not-have-sufficient-permissions-error)
- [An error occurred (InvalidParameter) when calling the ImportImage operation: The service role vmimport does not exist](https://stackoverflow.com/questions/69581704/an-error-occurred-invalidparameter-when-calling-the-importimage-operation-the)
- [Import your VM as an image](https://docs.aws.amazon.com/vm-import/latest/userguide/import-vm-image.html)
- [Monitor an import image task](https://docs.aws.amazon.com/vm-import/latest/userguide/check-import-task-status.html)
- [Programmatic modifications made to VMs by VM Import/Export](https://docs.aws.amazon.com/vm-import/latest/userguide/import-modify-vm.html)
- [Import a VM to Amazon EC2 as an image using VM Import/Export](https://docs.aws.amazon.com/vm-import/latest/userguide/vmimport-image-import.html)
- [Best practices for Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-best-practices.html)
- []()

### vmimport role

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:GetBucketLocation",
                "s3:GetObject",
                "s3:ListBucket"
            ],
            "Resource": [
                "arn:aws:s3:::test-qcow-982534387104",
                "arn:aws:s3:::test-qcow-982534387104/*"
            ]
        },
        {
            "Effect": "Allow",
            "Action": [
                "ec2:ModifySnapshotAttribute",
                "ec2:CopySnapshot",
                "ec2:RegisterImage",
                "ec2:Describe*"
            ],
            "Resource": "*"
        }
    ]
}
```


## Troubleshooting



#### An error occurred (InvalidParameter) when calling the ImportImage operation: The service role vmimport provided does not exist or does not have sufficient permissions.

- [Troubleshooting VM Import/Export](https://docs.aws.amazon.com/vm-import/latest/userguide/vmimport-troubleshooting.html)
- [Help with EC2 Image Import – "InvalidParameter: The service role provided does not exist or does not have sufficient permissions" error](https://repost.aws/questions/QUHRLRzBBRQaedogxzmm_tzQ/help-with-ec-2-image-import-invalid-parameter-the-service-role-provided-does-not-exist-or-does-not-have-sufficient-permissions-error)

```text
import_vmdk_to_aws.sh my-image-2026-2.vmdk


An error occurred (InvalidParameter) when calling the ImportImage operation: The service role vmimport provided does not exist or does not have sufficient permissions.
```
