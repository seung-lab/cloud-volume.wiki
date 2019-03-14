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