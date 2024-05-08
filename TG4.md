# Modelos de interação com aplicação de padrões GRASP
## Diagrama de sequência
![image](https://github.com/RicardoALIkeda/DS2/assets/89215809/1b0d59eb-87a9-4750-87b6-7deccda25954)


## Descreva como os padrões foram aplicados e o motivo de sua utilização.

### Criador
  A responsabilidade de criar objetos está atribuída à classe Controller, onde cria o método silicitarLogin(), que cria e retorna uma nova instância de Autenticação.
### Especialista na Informação
  O padrão é aplicado ao componente GerenciadorSenha, que é especialista em informações de login e senha dos usuários, contendo a lógica de armazenamento e recuperação de senhas, getSenha() e retornaSenha.
### Acoplamento Baixo
  É utilizado o padrão entre os objetos Controller e Autenticação, onde  depende apenas da classe Autenticação realizar a autenticação dos usuários, demonstrando que alteração de Autenticação não afetaria o funcionamento da Controller.
### Controlador
  O Componente Controller, atua como um controlador, recebendo as solicitações do Actor através da tela e delegando as tarefas para Autenticação e GerenciadorSenha.
### coesão Alta
  O padrão de coesão alta é utilizado em Autenticação, onde opera apenas a lógica de validação de credenciais.



