# Roles (IAM Roles)

Uma **role** (função) é uma identidade do AWS Identity and Access Management (IAM) que usuários, aplicações e serviços autorizados podem assumir temporariamente.

Ao contrário de um usuário do IAM, uma role não possui senha nem chaves de acesso permanentes. Quem assume a role recebe credenciais temporárias e pode realizar as ações permitidas durante a sessão.

## Por que usar uma role?

Imagine que você mantém uma API em uma instância do Amazon EC2 e precisa salvar arquivos em um bucket do Amazon S3.

Você poderia configurar uma chave de acesso permanente na aplicação. Nesse caso, sua equipe teria que proteger a chave, fazer a rotação periódica e revogá-la em caso de exposição.

Com uma **role associada à instância**, a aplicação pode usar o SDK da AWS para obter e renovar credenciais temporárias automaticamente.

## Como a aplicação acessa o S3?

![Fluxo de obtenção de credenciais temporárias e acesso ao S3](../imagens/role.png)

### Etapa 1 — O EC2 assume a role

Você associa a role à instância por meio de um perfil de instância (*instance profile*). A política de confiança da role autoriza o serviço EC2 a assumi-la por meio da operação `AssumeRole`.

### Etapa 2 — O AWS STS emite as credenciais temporárias

O AWS Security Token Service (STS) emite as credenciais da sessão. O EC2 as disponibiliza à aplicação por meio do serviço de metadados da instância (IMDS).

O SDK obtém os seguintes dados da sessão:

- **Access Key ID** — identifica a chave de acesso.
- **Secret Access Key** — é usada para calcular a assinatura das requisições.
- **Session Token** — acompanha as requisições e identifica a sessão temporária.
- **Expiration** — indica a data e a hora em que as credenciais expiram.

### Etapa 3 — A aplicação envia o arquivo

A aplicação chama a operação `PutObject` do S3. O SDK assina a requisição com as credenciais temporárias e pode reutilizá-las enquanto forem válidas.

### Etapa 4 — A AWS verifica as permissões

A AWS valida a assinatura e as credenciais e avalia as políticas aplicáveis. Se a operação for autorizada, o S3 armazena o arquivo no bucket.

### Resumo das responsabilidades

| Componente         | Responsabilidade                                                |
| ------------------ | --------------------------------------------------------------- |
| IAM                | Gerencia identidades e permissões.                              |
| Role               | Representa a identidade assumida durante a sessão.              |
| Trust Policy       | Define quem pode assumir a role.                                |
| Permissions Policy | Define as ações e os recursos abrangidos pelas permissões.      |
| STS                | Emite credenciais temporárias.                                  |
| `AssumeRole`       | Inicia uma sessão com a role e retorna credenciais temporárias. |
| SDK                | Obtém as credenciais e assina as requisições.                   |
| S3                 | Armazena o objeto quando a requisição é autorizada.             |

## Políticas de uma role

No exemplo da API, duas políticas respondem a perguntas diferentes.

### Trust Policy — Quem pode assumir a role?

A **política de confiança** abaixo permite que o serviço EC2 (`ec2.amazonaws.com`) assuma a role.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

### Permissions Policy — O que a aplicação pode fazer?

A **política de permissões** abaixo permite que a aplicação grave objetos em qualquer caminho do bucket `meu-bucket`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::meu-bucket/*"
    }
  ]
}
```

> A ação `s3:PutObject` permite gravar objetos. Para ler um objeto, a aplicação precisa também da permissão `s3:GetObject`.

## IAM Role na AWS e Service Account no Google Cloud

Quando comecei a estudar IAM Roles, associei o conceito ao de *Service Account* pela minha familiaridade com o Google Cloud. Nos dois casos, uma aplicação pode acessar recursos sem usar as credenciais pessoais de um usuário.

- **AWS IAM Role** — uma entidade autorizada assume a role e recebe credenciais temporárias para a sessão.
- **Google Cloud Service Account** — uma conta de serviço é uma identidade não humana que pode ser associada a uma aplicação. Outras identidades autorizadas também podem agir em nome dessa conta por meio de *impersonation*.

![Comparação entre IAM Role na AWS e Service Account no Google Cloud](../imagens/rolexserviceAcount.png)
