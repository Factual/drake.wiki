Drake has basic S3 compatibility as of version 0.1.3.

AWS credentials should be stored in a properties file under the property names `access_key` and `secret_key`. The name of the file should be identified by using the `--aws-credentials` command line option (or `-s` for short).

Example credentials file, let's call it `aws.properties`:
```
access_key=[YOUR_KEY]
secret_key=[YOUR_SECRET]
```

Example drake run:
`
drake --aws-credentials aws.properties --workflow my-s3-test.d
`

Normalized file names for s3 objects need to look like...
`s3://bucket/path/to/object`
...for compatibility for tools like s3cmd. 
