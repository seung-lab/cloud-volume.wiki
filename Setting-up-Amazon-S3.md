# Public Bucket Policy

Fill in $BUCKETNAME below.

```json
{
    "Version": "2008-10-17",
    "Statement": [
        {
            "Sid": "AllowPublicRead",
            "Effect": "Allow",
            "Principal": {
                "AWS": "*"
            },
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::$BUCKETNAME/*"
        }
    ]
}
```

# CORS

`cors-s3.json`
```json
{
    "CORSRules": [
        {
            "AllowedHeaders": [
                "*"
            ], 
            "MaxAgeSeconds": 600, 
            "AllowedMethods": [
                "GET"
            ], 
            "AllowedOrigins": [
                "*"
            ]
        }
    ]
}
```

```bash
aws s3api put-bucket-cors --bucket $BUCKET --cors-configuration file://$HOME/Desktop/cors-s3.json
```

## Using boto3

```python
import boto3

client = boto3.client( 
  's3', 
  aws_access_key_id='ACCESS_KEY_ID', 
  aws_secret_access_key='SECRET_KEY',
  endpoint_url='https://subdomain.domain.tld/', # if using an s3 emulation service
)

client.get_bucket_cors(Bucket='BUCKET_NAME')

client.put_bucket_cors(Bucket='BUCKET_NAME',     
  CORSConfiguration={ 
    'CORSRules': [ 
      { 
        'AllowedHeaders': ['*'], 
        'AllowedMethods': [ 'GET' ], 
        'AllowedOrigins': [ '*' ], 
        'MaxAgeSeconds': 600, 
      }, 
    ] 
  }, 
)      
```