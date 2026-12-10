# ☁️ Gerenciando Instâncias EC2 na AWS

Repositório de anotações do desafio **"Gerenciando Instâncias EC2 na AWS"**, da **Formação AWS Cloud Foundations** da [DIO](https://www.dio.me/).

Aqui está organizado, como material de consulta, o que foi estudado sobre o ciclo de vida de instâncias EC2, imagens **AMI**, volumes e **snapshots EBS**, além de boas práticas de segurança e de custo.

📄 Comandos práticos da AWS CLI: [`comandos-aws-cli.md`](comandos-aws-cli.md)

---

## 📌 Sumário

1. [O que é o Amazon EC2](#1-o-que-é-o-amazon-ec2)
2. [Componentes de uma instância](#2-componentes-de-uma-instância)
3. [Criando uma instância passo a passo](#3-criando-uma-instância-passo-a-passo)
4. [Ciclo de vida da instância](#4-ciclo-de-vida-da-instância)
5. [Imagens AMI](#5-imagens-ami)
6. [Volumes e Snapshots EBS](#6-volumes-e-snapshots-ebs)
7. [Segurança](#7-segurança)
8. [Custos e boas práticas](#8-custos-e-boas-práticas)
9. [Insights e aprendizados](#9-insights-e-aprendizados)

---

## 1. O que é o Amazon EC2

O **Amazon Elastic Compute Cloud (EC2)** oferece servidores virtuais (instâncias) na nuvem. Você escolhe o sistema operacional, a capacidade de CPU e memória, o armazenamento e a rede, e paga pelo tempo de uso, podendo aumentar ou reduzir a capacidade conforme a demanda.

Casos de uso comuns: servidores web, APIs, ambientes de teste, processamento em lote e hospedagem de bancos de dados autogerenciados.

## 2. Componentes de uma instância

| Componente | O que é | Observação |
|------------|---------|------------|
| **AMI** | Imagem com o sistema operacional e softwares | Base para criar a instância |
| **Tipo de instância** | Combinação de vCPU, memória e rede (ex.: `t2.micro`, `t3.small`, `m5.large`) | Família `t` é de uso geral com *burst* de CPU |
| **Volume EBS** | Disco da instância (volume raiz e volumes extras) | Persiste independentemente da instância |
| **Security Group** | Firewall virtual com regras de entrada e saída | Funciona como *stateful* |
| **Key Pair** | Par de chaves para acesso SSH (Linux) ou para obter a senha (Windows) | A chave privada `.pem` só é baixada uma vez |
| **VPC / Sub-rede** | Rede onde a instância é criada | Sub-rede pública permite IP público |
| **Elastic IP** | IP público fixo | Cobrado quando fica alocado e não associado |

### Famílias de instâncias

| Família | Foco | Exemplos |
|---------|------|----------|
| Uso geral | Equilíbrio entre CPU, memória e rede | `t3`, `t4g`, `m5`, `m6i` |
| Otimizadas para computação | CPU alta | `c5`, `c6i` |
| Otimizadas para memória | Muita RAM | `r5`, `r6i`, `x2` |
| Otimizadas para armazenamento | I/O de disco alto | `i3`, `d3` |
| Computação acelerada | GPU / ML | `p4`, `g5`, `inf2` |

## 3. Criando uma instância passo a passo

1. No console, acessar **EC2 → Instances → Launch instances**.
2. Dar um **nome** e adicionar **tags** (ex.: `Name`, `Ambiente`, `Projeto`).
3. Escolher a **AMI** (ex.: Amazon Linux 2023 ou Ubuntu Server).
4. Escolher o **tipo de instância** (`t2.micro`/`t3.micro` está no nível gratuito).
5. Criar ou selecionar um **Key Pair** e guardar o arquivo `.pem` em local seguro.
6. Configurar a **rede**: VPC, sub-rede e se haverá IP público.
7. Criar um **Security Group** liberando apenas o necessário (ex.: SSH 22 só para o seu IP, HTTP 80 para todos).
8. Definir o **armazenamento** (volume raiz gp3, tamanho em GiB).
9. (Opcional) Em *Advanced details*, informar um script de **User Data** para configurar a máquina na primeira inicialização.
10. Clicar em **Launch instance** e acompanhar os *status checks* até ficarem `2/2 checks passed`.

Exemplo de **User Data** que instala um servidor web ao iniciar:

```bash
#!/bin/bash
dnf update -y
dnf install -y httpd
systemctl enable --now httpd
echo "<h1>Instância EC2 criada pela DIO</h1>" > /var/www/html/index.html
```

Conexão via SSH (Linux/Mac ou PowerShell):

```bash
chmod 400 minha-chave.pem
ssh -i minha-chave.pem ec2-user@IP-PUBLICO      # Amazon Linux
ssh -i minha-chave.pem ubuntu@IP-PUBLICO        # Ubuntu
```

## 4. Ciclo de vida da instância

```
pending ──► running ──► stopping ──► stopped ──► (start) ──► pending
               │                         │
               ├──► rebooting ───────────┘ (volta para running)
               │
               └──► shutting-down ──► terminated
```

| Ação | O que acontece | Cobrança de computação | Disco EBS |
|------|----------------|------------------------|-----------|
| **Stop** | Desliga a instância | Para de cobrar | Mantido (continua cobrado) |
| **Start** | Liga novamente, pode mudar de host físico | Volta a cobrar | Mantido |
| **Reboot** | Reinicia o SO no mesmo host | Continua | Mantido |
| **Hibernate** | Salva a RAM no volume raiz e desliga | Para de cobrar | Mantido |
| **Terminate** | Exclui a instância definitivamente | Para de cobrar | Volume raiz apagado se *Delete on termination* estiver marcado |

⚠️ Ao parar e iniciar, o **IP público muda** (a não ser que se use um Elastic IP). O IP privado é mantido.

🔒 **Termination protection**: ativar em instâncias importantes evita exclusões acidentais.

## 5. Imagens AMI

Uma **AMI (Amazon Machine Image)** é um modelo que contém o sistema operacional, as configurações e os softwares necessários para iniciar uma instância.

**Tipos de AMI:**
- **Públicas / da AWS**: Amazon Linux, Ubuntu, Windows Server etc.
- **AWS Marketplace**: imagens prontas de fornecedores (algumas pagas).
- **Personalizadas (minhas AMIs)**: criadas a partir de uma instância já configurada.

**Por que criar uma AMI personalizada?**
- Padronizar servidores: toda nova instância já nasce com os mesmos pacotes e configurações.
- Acelerar a criação de ambientes e o *auto scaling*.
- Ter um ponto de restauração completo da máquina.

**Como criar:** selecionar a instância → **Actions → Image and templates → Create image** → dar nome e descrição → **Create image**. A AWS cria snapshots dos volumes EBS e registra a AMI em **AMIs**, que fica disponível em **Launch instance from AMI**.

Pontos de atenção:
- Por padrão a instância é **reiniciada** para garantir a consistência dos dados (opção *No reboot* desativada).
- A AMI é **regional**: para usá-la em outra região é preciso **copiá-la** (*Copy AMI*).
- Para excluir, é preciso **cancelar o registro (Deregister)** da AMI e depois apagar os **snapshots** associados, senão eles continuam gerando custo.

## 6. Volumes e Snapshots EBS

O **EBS (Elastic Block Store)** fornece discos persistentes para as instâncias, dentro de uma **zona de disponibilidade (AZ)**.

| Tipo | Uso indicado |
|------|--------------|
| `gp3` / `gp2` (SSD de uso geral) | Volume raiz e maioria das aplicações |
| `io1` / `io2` (SSD de IOPS provisionadas) | Bancos de dados com muito I/O |
| `st1` (HDD otimizado para throughput) | Big data, logs |
| `sc1` (HDD frio) | Dados acessados raramente |

Operações comuns:
- **Criar e anexar** um volume extra a uma instância da mesma AZ, depois formatar e montar no SO.
- **Aumentar** o tamanho ou trocar o tipo do volume sem parar a instância (*Modify volume*) e expandir o sistema de arquivos depois.

### Snapshots

Um **snapshot** é um backup *point-in-time* de um volume EBS, armazenado no Amazon S3 pela AWS.

- São **incrementais**: após o primeiro, só os blocos alterados são salvos, o que reduz custo.
- Permitem **criar um novo volume**, inclusive em **outra AZ**, e podem ser **copiados para outra região**.
- São a base das AMIs.
- Podem ser automatizados com o **Amazon Data Lifecycle Manager** (políticas de criação e retenção).

**Restaurar um volume a partir de um snapshot:** Snapshots → selecionar → **Create volume from snapshot** → escolher AZ e tipo → anexar à instância.

## 7. Segurança

- **Security Groups**: liberar só as portas necessárias; SSH (22) ou RDP (3389) apenas para o seu IP, nunca `0.0.0.0/0`.
- **Key Pairs**: guardar o `.pem` com segurança e permissão `400`; nunca versionar no GitHub.
- **IAM Roles** para instâncias: dar permissões à aplicação sem colocar chaves de acesso no código.
- **EC2 Instance Connect** e **Session Manager**: alternativas de acesso sem precisar abrir a porta 22.
- Manter o sistema atualizado e ativar a **criptografia** dos volumes EBS.

## 8. Custos e boas práticas

- **Modelos de compra**: *On-Demand* (paga por uso), *Savings Plans* e *Reserved Instances* (desconto com compromisso de 1 ou 3 anos), *Spot* (até 90% mais barato, mas pode ser interrompida).
- **Nível gratuito**: `t2.micro`/`t3.micro` com limite de horas mensais e de armazenamento EBS (verificar as regras atuais da conta).
- Instância **parada** não cobra computação, mas **volumes EBS, snapshots e Elastic IPs ociosos continuam gerando custo**.
- Usar **tags** para identificar donos e projetos e configurar **AWS Budgets** com alertas de gastos.
- **Ao terminar os laboratórios**: terminar as instâncias, excluir volumes avulsos, cancelar o registro das AMIs, apagar snapshots e liberar Elastic IPs.

## 9. Insights e aprendizados

- Uma instância é descartável: o que importa é conseguir **recriá-la rapidamente**, e AMIs, User Data e snapshots são as ferramentas para isso.
- **Stop ≠ Terminate**: parar preserva os dados, terminar apaga a instância (e o volume raiz, por padrão).
- **AMI = modelo da máquina inteira**; **snapshot = backup de um volume**. A AMI é construída a partir de snapshots.
- Snapshots incrementais tornam backups frequentes baratos, e com o Data Lifecycle Manager não dependem de ação manual.
- Recursos "esquecidos" (EBS, snapshots, Elastic IP) são a causa mais comum de cobranças inesperadas em contas de estudo.
- Documentar o passo a passo no GitHub transforma o laboratório em material de consulta para implementações futuras.

---

## 🔗 Referências

- [Documentação do Amazon EC2](https://docs.aws.amazon.com/pt_br/AWSEC2/latest/UserGuide/concepts.html)
- [Amazon Machine Images (AMI)](https://docs.aws.amazon.com/pt_br/AWSEC2/latest/UserGuide/AMIs.html)
- [Snapshots do Amazon EBS](https://docs.aws.amazon.com/pt_br/ebs/latest/userguide/ebs-snapshots.html)
- [Ciclo de vida de instâncias](https://docs.aws.amazon.com/pt_br/AWSEC2/latest/UserGuide/ec2-instance-lifecycle.html)
