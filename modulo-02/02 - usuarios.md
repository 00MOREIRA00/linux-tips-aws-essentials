# Usuários (IAM Users)

Um usuário IAM é uma identidade criada dentro de uma conta AWS.

Essa identidade pode possuir credenciais próprias e permissões específicas para interagir com os serviços da AWS.

Um usuário pode possuir:

* Nome de identificação
* Senha para acessar o console AWS
* Acess Key ID 
* Secret Acess Key
* Autenticação multifator (MFA)
* Políticas de acesso

As Acess Keys permitem realizar acessos programáticos através da AWS CLI, SDKs e APIs.

## Usuário Root vs Usuário IAM

Quando você cria uma conta na AWS, automaticamente possui um usuário chamado Root User.

| Característica | Root User | IAM User |
|---|---|---|
| Criação | Ao criar a conta AWS | Criado posteriormente |
| Permissões | Controle total da conta, sujeito a eventuais restrições organizacionais | Configuráveis |
| Uso diário recomendado | Não | Preferir acesso federado |
| Quantidade | Um por conta | Múltiplos |

O usuário Root deve ser protegido com MFA e utilizado somente para operações que realmente exigem essa identidade.