# use cloudian with command line 
- install boto3, awscli
- setup the credentials in `~/.aws/credentials`
```
[matrix]
aws_access_key_id=XXXXXXXXXXXXX
aws_secret_access_key=XXXXXXXXXX
```
- use aws tool with specific profile `aws --profile=matrix --endpoint-url=https://your-endpoint-url:443 s3 ls`
- you can also make alias in `.bashrc` file: `alias aws="aws --profile=matrix --endpoint-url=https://your-endpoint-url:443"`

Note that you can get the credentials and endpoint url in the `Security Credentials` page of your personal profile.