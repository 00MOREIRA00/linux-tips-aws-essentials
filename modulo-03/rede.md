# VPC (Virtual Private Cloud)

Uma **VPC** é uma rede virtual logicamente isolada na AWS. Nela, podemos executar nossos recursos e controlar a comunicação entre eles.

Ao criar uma VPC, podemos definir vários aspectos da rede.

- O intervalo de endereços IP.
- A divisão da rede em sub-redes.
- Quais recursos podem se comunicar entre si.
- Quais recursos podem acessar a internet.
- Como o tráfego será roteado.
- Quais regras de segurança serão aplicadas.

## Exemplo de uso

Imagine que queremos disponibilizar uma API em Spring Boot com um banco de dados PostgreSQL na AWS. Podemos configurar a rede para que os usuários acessem a API sem ter acesso direto ao banco de dados.

![Comunicação entre os usuários, a API e o banco de dados](/imagens/rede.png)

A VPC fornece o ambiente de rede em que os recursos operam. Ela não executa a aplicação nem armazena os dados.

> **Por que usar uma VPC?** Para isolar recursos, organizar a rede e controlar a comunicação entre os recursos.

## Regiões da AWS

Uma região é uma área geográfica onde a AWS mantém infraestrutura para oferecer seus serviços. A tabela mostra alguns exemplos.

| Região            | Identificador  |
| ----------------- | -------------- |
| São Paulo         | `sa-east-1`    |
| Norte da Virgínia | `us-east-1`    |
| Ohio              | `us-east-2`    |
| Irlanda           | `eu-west-1`    |
| Frankfurt         | `eu-central-1` |

> **Uma VPC pertence a uma única região.**

![Escopo regional de uma VPC na AWS](/imagens/vpc-region.png)

Se criarmos uma VPC em São Paulo, todas as suas sub-redes deverão ficar nessa região. Para usar também a região do Norte da Virgínia, podemos criar outra VPC lá e configurar a comunicação entre as duas.

## Sub-redes (subnets)

Uma **sub-rede** é uma divisão lógica da rede de uma VPC com seu próprio intervalo de endereços IP. Ela permite organizar os recursos e aplicar configurações de roteamento específicas.

> **Cada sub-rede pertence a uma única zona de disponibilidade (AZ).**

Dentro da mesma VPC, podemos criar sub-redes públicas e privadas em diferentes zonas de disponibilidade. Assim, podemos distribuir os recursos entre várias zonas da mesma região.

![VPC com sub-redes públicas e privadas distribuídas entre duas zonas de disponibilidade](/imagens/exemplo-vpc-subrede.png)

No exemplo, uma única VPC reúne **quatro sub-redes** distribuídas entre duas zonas de disponibilidade.

- Duas sub-redes públicas.
- Duas sub-redes privadas.

## Subrede pública e privada