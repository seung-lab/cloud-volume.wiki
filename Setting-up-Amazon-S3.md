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