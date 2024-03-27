# Levantamento de requisitos:
 - Gerenciar senhas: O sistema permite que o usuário crie, edite e exclua senhas
 - Ver senha: O sistema permite que o usuário visualize os detalhes de suas senhas
 - Gerar senhas: O sistema auxilia o usuário na criação de senhas fortes e seguras, evitando senhas fracas, já utilizadas ou fáceis de adivinhar
 - Copiar senhas: O sistema permite o uso das senhas por outros aplicativos permitindo que as copie ou sejam completadas automaticamente
 - Filtrar senhas: O sistema auxilia o usuário na localização rápida e eficiente de suas senhas, permitindo filtrar por diversos critérios, como login, usuário ou email.
 - Login: O sistema permite que o usuário se autentique no sistema utilizando login/senha, reconhecimento facial ou digital, ou uma chave física.
 - Autenticação de dois fatores: O sistema exige o 2FA, fazendo com que o usuário utilize o google authenticator ou plataformas similares. 
 - Recuperação de senha: O sistema auxilia na recuperação de sua senha por meio de código de recuperação, email ou sms.
 - Importar senhas: O sistema facilita a migração de senhas de outros gerenciadores, permitindo a importação de dados de diversos formatos.
 - exportar senhas: O sistema permite a exportação de suas senhas para diversos formatos(CSV, JSON).
 - Monitorar dados: O sistema monitora dados de forma proativa para detectar e prevenir vazamentos de senhas ou roubo de informações. 

# Especificação de requisitos:
## Introducao:
O documento descreve os requisitos funcionais e não funcionais do Sistema de Gerenciamento de Senhas. A especificação serve como base para o desenvolvimento, teste e implementação do sistema.
## Requisitos funcionais:

### Gerenciamento de Senhas:
- Armazenamento seguro de senhas em formato criptografado.
- Criação, edição e exclusão de senhas.
- Visualização de senhas.
- Organização de senhas em categorias personalizáveis.
- Geração de senhas fortes e aleatórios.
- Importação de senhas de outros gerenciadores ou de arquivos.
- Exportação de senhas para diversos formatos.
### Autenticacao:
- Autenticação de usuários por login/senha, reconhecimento facial ou digital, ou chave física.
- Suporte para autenticação de dois fatores, utilizando métodos como Google Authenticator.
- Implementação de medidas de segurança contra ataques de força.

### Recuperação de senha:
- Opções de recuperação de senha por meio de email, código de recuperação ou SMS.
- Implementação de medidas de segurança para evitar ataques de força bruta em recuperações de senhas.
### Filtragem e busca: 
- Mecanismo para filtrar e busca senhas por diversos critérios, como nome, login, email, categoria, data de criação, data da ultima modificacao ou data de último uso.
- Integração com a pesquisa do sistema operacional ou do navegador para facilitar a localização de senhas.
## Requisitos não funcionais:
### Seguranca: 
Criptografia de senhas em repouso
Implementacao de politicas de acesso e controle de permissoes
Monitoramento de atividades suspeitas

### Desempenho:
Tempo de resposta rapido para operacoes de gerenciamento de senhas
Capacidade de ligar com um grande numero de usuarios sem comprometer o desempenho
Otimizacao de consultas de pesquisa para fornecer resultados rapidos e precisos

### Usabilidade:
Interface intuitiva e amigavel para facilitar o gerenciamento
Suporte para diferente idiomas e personalizacao de interface
Tutoriais para auxiliar os usuarios na utilizacao do sistema.

### Acessibilidade:
Adaptacao de interface para diferentes tamanhos de telas e dispositivos.


## Regras de Negócio:
- As senhas devem ter no minimo 8 caracteres e incluir letras maiusculas, minusculas, numeros e caracteres especiais
- O histórico de senhas antigas deve ser armazenado para evitar a reutilização de senhas comprometidas.
- O sistema deve bloquear o acesso após um número definido de tentativas de login inválidas.
- Os administradores do sistema devem ter acesso a logs para monitorar atividades e detectar anomalias


