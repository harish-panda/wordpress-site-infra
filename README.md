aws cloudformation deploy --template-file network.yaml --stack-name WordPress-Networking --profile personal --region us-east-1

aws cloudformation deploy --template-file database.yaml --stack-name WordPress-Database --parameter-overrides NetworkStackName=WordPress-Networking --capabilities CAPABILITY_NAMED_IAM --region us-east-1 --profile personal

aws cloudformation deploy --template-file compute.yaml --stack-name WordPress-Compute --parameter-overrides NetworkStackName=WordPress-Networking DatabaseStackName=WordPress-Database KeyName=wp-project-key --capabilities CAPABILITY_NAMED_IAM --region us-east-1 --profile personal

aws cloudformation delete-stack --stack-name WordPress-Compute --region us-east-1 --profile personal

aws cloudformation describe-stack-events --stack-name WordPress-Compute --region us-east-1 --profile personal

sudo cat /var/www/html/wp-config.php
sudo cat /var/log/cloud-init-output.log