# Dumpo de Conhecimento

Esse documento tem como objetivo despejar o conhecimento inicial passado na primeira aula, depois destrinchar las de acordo com as aulas.

## VPC (Virtual Private Cloud)

Uma **VPC** é uma rede virtual logicamente isolada na AWS. Nela, podemos definir os intervalos de endereços IP, dividir a rede em sub-redes e configurar rotas e regras de segurança para controlar a comunicação entre os recursos e o acesso à internet.

Imagine que queremos publicar uma API em Spring Boot e permitir que apenas a aplicação acesse o banco de dados PostgreSQL. Uma forma de organizar a rede é colocar a API em uma sub-rede pública e o banco em uma sub-rede privada.

![Usuários acessam a API na sub-rede pública, e a API consulta o PostgreSQL na sub-rede privada](../imagens/rede.png)

Nesse exemplo, os usuários enviam requisições à API. A aplicação consulta o banco de dados e devolve a resposta aos usuários. A VPC fornece a rede para essa comunicação.

## Regiões e zonas de disponibilidade

Uma **região** é uma área geográfica onde a AWS mantém sua infraestrutura. Cada região contém várias **zonas de disponibilidade** (AZs), que são grupos de um ou mais data centers fisicamente separados dos de outras zonas.

| Região            | Identificador  |
| ----------------- | -------------- |
| São Paulo         | `sa-east-1`    |
| Norte da Virgínia | `us-east-1`    |
| Ohio              | `us-east-2`    |
| Irlanda           | `eu-west-1`    |
| Frankfurt         | `eu-central-1` |

**Uma VPC pertence a uma única região** e pode abranger várias zonas de disponibilidade dessa região. Para executar recursos em VPCs em São Paulo e no Norte da Virgínia, precisamos de pelo menos uma VPC em cada região.

![VPC A em São Paulo e VPC B no Norte da Virgínia](../imagens/vpc-region.png)

## Sub-redes (subnets)

Uma **sub-rede** é uma parte do intervalo de endereços IP de uma VPC. **Cada sub-rede fica em uma única zona de disponibilidade.** Para distribuir uma aplicação entre duas zonas, criamos pelo menos uma sub-rede em cada uma delas.

![VPC com uma sub-rede pública para a API e uma privada para o banco em cada uma de duas zonas](../imagens/exemplo-vpc-subrede.png)

No diagrama, a VPC usa o bloco de endereços IPv4 `10.0.0.0/16`. As quatro sub-redes usam blocos menores, sem sobreposição. Por exemplo, na zona A, a API usa a sub-rede `10.0.1.0/24` e o banco de dados usa a sub-rede `10.0.3.0/24`.

## O que torna uma sub-rede pública ou privada?

A diferença está na **tabela de rotas** associada à sub-rede. Essa tabela indica para onde encaminhar o tráfego de acordo com o endereço de destino. Um **Internet Gateway** é o componente que conecta a VPC à internet.

- **Sub-rede pública** — tem uma rota direta para um Internet Gateway.
- **Sub-rede privada** — não tem uma rota direta para um Internet Gateway.

![Comparação entre sub-redes públicas e privadas, com exemplos de recursos em cada uma](../imagens/pubepriv.png)

### Uma instância em uma sub-rede pública pode receber conexões da internet?

Depende. Para receber conexões diretamente pela internet via IPv4, uma instância EC2 precisa de um endereço IPv4 público, de uma rota de retorno pelo Internet Gateway e de regras de segurança que permitam o tráfego. No exemplo inicial, podemos permitir conexões HTTPS na porta TCP `443` da instância que executa a API.

### Uma instância em uma sub-rede privada pode acessar a internet?

Sim. Por exemplo, para baixar atualizações via IPv4, a instância pode usar um **NAT Gateway público** em uma sub-rede pública. Nesse caso, a rota padrão (`0.0.0.0/0`) da sub-rede privada aponta para o NAT Gateway. A da sub-rede pública aponta para o Internet Gateway.

O NAT Gateway permite que a instância inicie conexões e receba as respostas. Ele impede que hosts na internet iniciem conexões com a instância por esse caminho.

## Exemplo com um balanceador de carga público

Podemos manter as instâncias da API em sub-redes privadas e usar um **balanceador de carga** (*load balancer*) como ponto de entrada público.

![Balanceador público distribui requisições entre duas instâncias privadas da API que acessam o PostgreSQL no Amazon RDS](../imagens/exemplopubeprivaplicacoes.png)

1. O cliente envia uma requisição HTTPS ao endereço público do balanceador.
2. O balanceador encaminha a requisição a uma das instâncias disponíveis da API.
3. Se precisar de dados, a API consulta o PostgreSQL no Amazon RDS.
4. A API devolve a resposta ao cliente por meio do balanceador.

Para restringir o acesso entre as camadas, podemos configurar os **grupos de segurança** (*security groups*) com as seguintes regras de entrada. Neste exemplo, o balanceador encerra a conexão HTTPS e encaminha a requisição à API por HTTP.

| Recurso | Origem permitida | Protocolo e porta |
| --- | --- | --- |
| Balanceador público | Internet IPv4 (`0.0.0.0/0`) | HTTPS (TCP `443`) |
| Instâncias da API | Grupo de segurança do balanceador | HTTP (TCP `8080`) |
| Banco de dados | Grupo de segurança da API | PostgreSQL (TCP `5432`) |

Assim, os usuários continuam acessando a API pelo endereço público do balanceador. As instâncias da aplicação e o banco de dados permanecem sem acesso direto pela internet.

## Referências

- [Sub-redes de uma VPC](https://docs.aws.amazon.com/pt_br/vpc/latest/userguide/configure-subnets.html)
- [Internet Gateway](https://docs.aws.amazon.com/pt_br/vpc/latest/userguide/VPC_Internet_Gateway.html)
- [NAT Gateway](https://docs.aws.amazon.com/pt_br/vpc/latest/userguide/vpc-nat-gateway.html)
