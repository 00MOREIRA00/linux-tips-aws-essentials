# Grupos (IAM Groups)

Um grupo IAM é uma coleção de usuários que permite centralizar o gerenciamento de permissões.

Em vez de configurar as mesmas permissões individualmente para cada usuário, você pode crir um grupo associar políticas a ele e adicionar os usuários correspondentes.

Imagine uma empresa com três equipes:

![alt text](/imagens/exemplo-grupos.png)

Todos os usuários do grupo recebem as permissões concedidas pelas politicas associadas a ele.

## Caracteristicas dos grupos

* Um usuário pode pertencer a múltiplos grupos 
* Um grupo pode possuir múltiplas políticas 
* Um usuário pode existir sem pertencer a um grupo
* Um grupo não pode conter outros grupos
* Um grupo não possui crednciais proprias 
* Um grupo não pode reazlizar autenticação

O grupo existe exclusivamente para facilicar o gerenciamento de permissões dos usuários do IAM