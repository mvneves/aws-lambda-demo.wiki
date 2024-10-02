
# Pré-requisitos

- Acesso ao ambiente AWS Cloud9 do AWS Academy.


# Passo 1: Clonar o Repositório

No terminal do AWS Cloud9:

```
git clone https://github.com/mvneves/aws-lambda-demo
cd aws-lambda-demo
```

# Passo 2: Configurar Variáveis de Ambiente

```
export BUCKET_NAME=my-upload-bucket2-$(uuidgen | cut -d'-' -f1)
export FUNCTION_NAME=UploadFunction2
export ZIP_FILE=function.zip
export ROLE_NAME=LabRole
export REGION=$(aws configure get region)
AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query 'Account' --output text)
ROLE_ARN=$(aws iam get-role --role-name $ROLE_NAME --query 'Role.Arn' --output text)
```

# Passo 3: Criar o Bucket S3

```
aws s3 mb s3://$BUCKET_NAME --region $REGION
```

# Passo 4: Criar a Função Lambda

```
aws lambda create-function \
    --function-name $FUNCTION_NAME \
    --runtime python3.9 \
    --role $ROLE_ARN \
    --handler lambda_function.lambda_handler \
    --zip-file fileb://$ZIP_FILE \
    --environment Variables="{BUCKET_NAME=$BUCKET_NAME}" \
    --region $REGION
```

Passo 4: Configurar o API Gateway


