# STS (Security Token Service)

O AWS STS (Security Token Service) é um serviço da AWS responsável por emitir credenciais de segurança temporárias para identidades autorizadas.

Enquanto o IAM é responsável pelo gerenciamento de identidades e permissões, o STS é responsável pela emissão das credenciais temporárias que permitem utilizar essas identidades.

## Como funciona o STS ? 

![alt text](/imagens/exemploSTS.png)

O processo funciona da seguinte maneira: Uma entidade solicita assumir uma IAM Role. A AWS verifica se essa entidade está autorizada a assumir a Role. O STS emite credenciais temporárias. A aplicação utiliza essas credenciais para acessar recursos da AWS. Quando as credenciais expiram, precisam ser subistituidas por novas redenciais.

```json
{
  "Credentials": {
    "AccessKeyId": "ASIA...",
    "SecretAccessKey": "...",
    "SessionToken": "...",
    "Expiration": "2026-12-20T21:00:00Z"
  }
}
```

> Exemplo de retorno do STS