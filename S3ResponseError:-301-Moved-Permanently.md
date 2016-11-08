If you're getting:
### S3ResponseError at /ballot/json/ap_elex_stories/2/

#### S3ResponseError: 301 Moved Permanently

The cuddly-buddly imaging stuff uses `boto`, so make sure in your `.boto` that the `host` region is where your s3 bucket is.
```
[s3]
calling_format = boto.s3.connection.OrdinaryCallingFormat
host = s3-us-west-1.amazonaws.com
