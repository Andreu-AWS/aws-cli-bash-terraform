# 📒 Chuleta Día 1 – AWS CLI en WSL

## ✅ Instalación
sudo apt update && sudo apt upgrade -y
sudo apt install unzip -y
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
aws --version

## ✅ Configuración
aws configure
- AWS Access Key ID → AKIA...
- AWS Secret Access Key → ********
- Default region name → us-east-1
- Default output format → json

## ✅ Comandos básicos
Ver quién soy:
aws sts get-caller-identity

Listar buckets S3:
aws s3 ls

Listar regiones disponibles:
aws ec2 describe-regions --output table


