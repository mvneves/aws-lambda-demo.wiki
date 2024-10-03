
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
zip $ZIP_FILE lambda_function.py
```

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

# Passo 5: Configurar o API Gateway

Criar a API HTTP via AWS CLI:

```
API_ID=$(aws apigatewayv2 create-api --name 'UploadAPI' --protocol-type 'HTTP' --target $(aws lambda get-function --function-name $FUNCTION_NAME --query 'Configuration.FunctionArn' --output text) --query 'ApiId' --output text)
echo "O ID da API é: $API_ID"
```

Obter a URL da API:

```
API_URL=$(aws apigatewayv2 get-api --api-id $API_ID --query 'ApiEndpoint' --output text)
echo "A URL da API é: $API_URL"
```

Dar permissão para que o API Gateway invoque a função Lambda:

```
aws lambda add-permission \
    --function-name $FUNCTION_NAME \
    --statement-id apigateway-access \
    --action 'lambda:InvokeFunction' \
    --principal apigateway.amazonaws.com \
    --source-arn "arn:aws:execute-api:$REGION:$AWS_ACCOUNT_ID:$API_ID/*"
```

# Passo 6: Testar a Aplicação

Abrir o endereço da API pelo browser e fazer o upload de um arquivo.

Para obter o endereço da API:
```
aws apigatewayv2 get-api --api-id $API_ID --query 'ApiEndpoint' --output text
```

Verifique se o arquivo foi enviado para o bucket S3:
```
aws s3 ls s3://$BUCKET_NAME
```

# Limpeza dos Recursos (Opcional)

```
# Excluir a função Lambda
aws lambda delete-function --function-name $FUNCTION_NAME

# Excluir a API Gateway
aws apigatewayv2 delete-api --api-id $API_ID

# Excluir o bucket S3 e seu conteúdo
aws s3 rb s3://$BUCKET_NAME --force
```
