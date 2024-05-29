# Diagrama de pacote
![image](https://github.com/RicardoALIkeda/DS2/assets/89215809/9cd507c4-de99-4ab8-9aab-165d83277e49)

## Apresentação
UIApresentações: Responsável por gerenciar a exibição das diferentes telas e elementos da interface do usuário.

UIGerenciadorSenha: Responsável por fornecer a interface gráfica para o usuário interagir com as funcionalidades de gerenciamento de senhas do sistema.

## Negócio
MngAcessarSenha, MngGerarSenha, MngMonitorarDados, MngAtivar2FA: Classes que representam os diferentes casos de uso do sistema (acessar, gerar, monitorar e ativar 2FA).

MngGerenciadorSenha: Classe principal da camada de negócio, responsável por coordenar as ações.

MngEntidadeSenha: Classe que representa a entidade "Senha" no sistema.

## Persitência
DAORepositorioSenha: Interface que define os métodos para acessar e manipular as senhas no banco de dados.

## DataBase
DBRepositorioSenha: Implementação interface DAORepositorioSenha.
