# 💻 Comandos úteis da AWS CLI para EC2

Pré-requisito: AWS CLI v2 instalada e configurada com `aws configure` (região, por exemplo `us-east-1`).

> Substitua os IDs de exemplo (`i-0123...`, `ami-0123...`, `vol-0123...`, `snap-0123...`, `sg-0123...`) pelos da sua conta.

## Instâncias

```bash
# Listar instâncias com nome, estado e IP público
aws ec2 describe-instances \
  --query "Reservations[].Instances[].[InstanceId, Tags[?Key=='Name']|[0].Value, State.Name, PublicIpAddress]" \
  --output table

# Criar uma instância t3.micro
aws ec2 run-instances \
  --image-id ami-0123456789abcdef0 \
  --instance-type t3.micro \
  --key-name minha-chave \
  --security-group-ids sg-0123456789abcdef0 \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=dio-ec2-lab}]'

# Parar, iniciar, reiniciar
aws ec2 stop-instances   --instance-ids i-0123456789abcdef0
aws ec2 start-instances  --instance-ids i-0123456789abcdef0
aws ec2 reboot-instances --instance-ids i-0123456789abcdef0

# Proteger contra exclusão acidental
aws ec2 modify-instance-attribute --instance-id i-0123456789abcdef0 --disable-api-termination

# Terminar (exclui a instância)
aws ec2 terminate-instances --instance-ids i-0123456789abcdef0
```

## AMIs

```bash
# Criar uma AMI a partir de uma instância
aws ec2 create-image --instance-id i-0123456789abcdef0 \
  --name "dio-webserver-v1" --description "Servidor web configurado"

# Listar minhas AMIs
aws ec2 describe-images --owners self --query "Images[].[ImageId,Name,State]" --output table

# Copiar a AMI para outra região
aws ec2 copy-image --source-region us-east-1 --source-image-id ami-0123456789abcdef0 \
  --region sa-east-1 --name "dio-webserver-v1"

# Cancelar o registro (depois apagar os snapshots associados)
aws ec2 deregister-image --image-id ami-0123456789abcdef0
```

## Volumes EBS e snapshots

```bash
# Criar um volume gp3 de 10 GiB e anexar à instância
aws ec2 create-volume --availability-zone us-east-1a --size 10 --volume-type gp3
aws ec2 attach-volume --volume-id vol-0123456789abcdef0 --instance-id i-0123456789abcdef0 --device /dev/sdf

# Criar snapshot de um volume
aws ec2 create-snapshot --volume-id vol-0123456789abcdef0 --description "Backup diário"

# Listar meus snapshots
aws ec2 describe-snapshots --owner-ids self --query "Snapshots[].[SnapshotId,VolumeId,StartTime,State]" --output table

# Restaurar: criar volume a partir do snapshot (pode ser em outra AZ)
aws ec2 create-volume --snapshot-id snap-0123456789abcdef0 --availability-zone us-east-1b --volume-type gp3

# Excluir snapshot
aws ec2 delete-snapshot --snapshot-id snap-0123456789abcdef0
```

Dentro da instância Linux, para usar o volume novo:

```bash
lsblk                          # identificar o disco (ex.: /dev/nvme1n1)
sudo mkfs -t xfs /dev/nvme1n1  # formatar (somente em volume vazio!)
sudo mkdir /dados
sudo mount /dev/nvme1n1 /dados
```

## Limpeza no fim do laboratório

```bash
aws ec2 terminate-instances --instance-ids i-0123456789abcdef0
aws ec2 delete-volume       --volume-id vol-0123456789abcdef0
aws ec2 deregister-image    --image-id ami-0123456789abcdef0
aws ec2 delete-snapshot     --snapshot-id snap-0123456789abcdef0
aws ec2 release-address     --allocation-id eipalloc-0123456789abcdef0
```
