Práctica Pt 1.6 – Cloud Computing con Terraform

1. Objetivo

Crear una VPC en AWS:
- Configurar un Bastion Host

- Desplegar varias instancias privadas de forma escalable

- Acceder a las instancias usando SSH con ProxyJump

2. Arquitectura

VPC 10.0.0.0/16

Subred pública para el Bastion Host

Subredes privadas para las instancias

Internet Gateway y NAT Gateway

3. Seguridad

- El Bastion permite SSH solo desde mi ip

- Las instancias privadas solo aceptan conexiones desde el Bastion

- Uso de claves SSH para poder acceder 

4. Despliegue

- terraform init

- terraform plan -var="allowed_ip=Tu ip publica/32"

- terraform apply -auto-approve -var="allowed_ip=tu ip publica/32"
