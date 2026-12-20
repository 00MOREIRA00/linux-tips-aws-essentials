# Políticas (IAM Policies)

Uma **política** (*policy*) é um documento que define quais ações são permitidas ou negadas sobre recursos da AWS e em quais condições.

Em geral, as políticas são escritas em JSON e podem ser associadas a identidades ou recursos.

## O que uma política define?

Uma política pode responder a quatro perguntas fundamentais:

- **Quem?** Qual identidade pode realizar a ação?
- **O quê?** Qual ação pode ser realizada?
- **Onde?** A quais recursos a ação se aplica?
- **Em quais condições?** Quais requisitos precisam ser atendidos?

> Nem toda política explicita os quatro elementos. Em uma política baseada em identidade, por exemplo, a associação da política ao usuário, grupo ou role determina a quem ela se aplica.

## Estrutura de uma política

A política abaixo permite ler objetos do bucket `meu-bucket` no Amazon S3.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PermitirLeituraS3",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::meu-bucket/*"
    }
  ]
}
```

## Elementos de uma política

| Elemento    | Responsabilidade                                                        |
| ----------- | ----------------------------------------------------------------------- |
| `Version`   | Versão da linguagem de políticas.                                       |
| `Statement` | Conjunto de declarações de autorização.                                 |
| `Sid`       | Identificador opcional da declaração.                                   |
| `Effect`    | Indica se a declaração permite (`Allow`) ou nega (`Deny`) a ação.       |
| `Action`    | Especifica as operações do serviço.                                     |
| `Resource`  | Recursos aos quais a regra se aplica.                                   |
| `Condition` | Condições para aplicação da regra.                                      |
| `Principal` | Identifica a quem a regra se aplica, quando o tipo de política permite. |

Os exemplos a seguir mostram quatro desses elementos isoladamente.

### `Effect` — Permitir ou negar

O valor `Allow` permite a ação, enquanto `Deny` a nega explicitamente.

```json
{
  "Effect": "Allow"
}
```

### `Action` — Quais operações estão incluídas?

Neste exemplo, a declaração abrange a leitura (`s3:GetObject`) e a gravação (`s3:PutObject`) de objetos.

```json
{
  "Action": [
    "s3:GetObject",
    "s3:PutObject"
  ]
}
```

### `Resource` — A quais recursos a regra se aplica?

O ARN (*Amazon Resource Name*) identifica um recurso da AWS. Neste exemplo, o curinga `*` após a barra indica que a regra se aplica a todos os objetos do bucket `meu-bucket`.

```json
{
  "Resource": "arn:aws:s3:::meu-bucket/*"
}
```

### `Condition` — Quando a regra se aplica?

A condição abaixo restringe a aplicação da declaração às requisições cujo endereço IP de origem pertence à faixa `203.0.113.0/24`.

```json
{
  "Condition": {
    "IpAddress": {
      "aws:SourceIp": "203.0.113.0/24"
    }
  }
}
```

> Para facilitar a AWS já disponibiliza um conjunto de politicas criadas para a utilização. Logo podemos criar personalziadas