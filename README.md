# TechUStart: servidor de desarrollo en Azure con Terraform

Crea una VM Linux (Ubuntu 24.04) en Azure con Apache instalado automáticamente y solo el puerto 80 abierto.

## Archivos

- `variables.tf`: `azure_region` (por defecto `eastus`) y `tamano_vm` (por defecto `Standard_B1s`).
- `main.tf`: proveedor `azurerm ~> 4.0`, grupo de recursos, red, IP pública, NSG, NIC, VM y salida con la IP.
- `.terraform.lock.hcl`: fija la versión exacta del proveedor.

## Uso

Requiere Terraform, Azure CLI y una clave pública en `~/.ssh/id_rsa.pub`.

```powershell
az login
$env:ARM_SUBSCRIPTION_ID = az account show --query id -o tsv
terraform init
terraform plan
terraform apply
terraform destroy
```

Si la suscripción no permite la región o el tamaño por defecto (ocurre en Azure for Students), se cambian sin editar el código:

```powershell
terraform apply -var="azure_region=northcentralus" -var="tamano_vm=Standard_B2ats_v2"
```
