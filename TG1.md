# Cenário de negócio / Concepção
## 1. O problema ou oportunidade percebida
Com o enorme crescimento na quantidade de senhas utilizadas em diversas plataformas, a dificuldade de armazená-las e gerenciá-las de forma segura vem sendo cada vez mais difícil. Utilizando uma plataforma de gerenciamento de senhas, autenticação multifator e pagamento, pode oferecer uma solução fácil e eficaz para o auxílio dos usuários.  

## 2. A razão ou justificativa para esta demanda
A criação dessa plataforma irá proporcionar que suas senhas e cartões sejam gerenciadas por um único sistema, onde facilitará seu acesso pelo usuário e aumentando sua segurança

## 3. A descrição sucinta do produto de software que será produzido
A Plataforma de Gerenciamento de Senhas e Autenticação Multifator será um aplicativo onde sua ideia principal é proteger seus dados, podendo gerar senhas fortes e exclusivas para cada conta, utilizar autenticação multifator, monitorar violação de dados e tendo uma interface de fácil uso. 

## 4. Identifique os clientes, usuários e demais envolvidos/impactados com o produto
-Clientes: Usuários de internet que buscam uma solução segura e fácil de usar para gerenciar suas senhas.

-Usuários: Pessoas que possuem diversas contas online e precisam gerenciar suas senhas de forma eficiente e segura.

-Envolvidos: Equipe de desenvolvimento de software, especialistas em segurança digital, empresas de tecnologia.

## 5. Identifique os principais critérios de qualidade para o produto
-Usabilidade: Interface amigável e intuitiva, de fácil navegação para usuários de todos os níveis de conhecimento.

-Segurança: Proteção robusta dos dados dos usuários e da plataforma contra acessos não autorizados e ataques cibernéticos.

-Confiabilidade: Funcionamento ininterrupto da plataforma, mesmo em caso de falhas de internet.

-Escalabilidade: Possibilidade de expansão da plataforma para atender às necessidades específicas de cada usuário.

# Modelo de caso de uso
## 1. Identificar casos de uso de negócio por ator (cumprir metas do usuário)
### Usuário:

**»Autenticar:**
**»Gerenciar Senha;**  
**»Gerar Senha;**  
**»Acessar Senha;**  
**»Ativar 2FA;**  
**»Compartilhar Senhas;**  
**»Monitorar Dados;**  


## 2. Descrever os casos de uso de forma resumida
**Autenticar:** O Usuário pode se autenticar utilizando sua "senha mestre", digital, facial ou chave fisica.

**Gerenciar Senha:** O Usuário pode cadastrar, editar ou excluir senhas.

**Gerar Senha:** O Sistema gera senhas únicas para cada conta do usuario, podendo escolher que haja complexidade na senha.

**Acessar Senha:** O usuário pode acessar suas senhas de forma segura através do aplicativo, web ou dispositivo fisico.

**Ativar 2FA:** O Usuário pode ativar a autentificação multifator para seus acessos.

**Compartilhar Senhas:** O Usuário pode escolher quais senhas deseja compartilhar, gerindo um token de acesso para aquele que deseja compartilhar.

**Monitorar Dados:** O usario pode ativar a monitoração de seus dados, assim sendo notificado quando houver que tomar alguma ação necessaria em relação ao vazamento de seus dados.

## 3. Descrever 1 caso de uso crítico/mais importante do sistema de forma completa;

### Especificação de caso de uso
| Identificador  | UC01|
| ------------- | ------------- |
| Nome| Acessar Senha|
| Atores| Usuário|
| Sumário| O usuário busca pela senha desejada e a plataforma a apresenta de forma segura|
| Pré-condição  |  O Usuário deve estar autenticado na plataforma|
| Pós-condição  | O Usuário terá acessa à suas senhas|
| Pontos de Inclusão  |   |
| Pontos de Extesão  |   |

### Fluxo principal

| Ações do ator  | Ações do sistema|
| ------------- | ------------- |
| 1. O usuário busca pela senha desejada| |
| | 2. O sistema devolve os resultados similares a busca do usuário|
| 3. O usuário escolhe uma das opções apresenta pelo sistema | |
| | 4. O sistema devolve a senha a qual foi pedido|
| | |

## 4. Desenvolver um diagrama de caso de uso UML para facilitar a visualização dos casos de uso listados no item 1.
[Blank diagram.pdf](https://github.com/RicardoALIkeda/DS2/files/14581040/Blank.diagram.pdf)

