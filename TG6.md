# Diagrama de pacote
![image](https://github.com/RicardoALIkeda/DS2/assets/89215809/cf814032-756e-4a7e-8009-6c62b5725cde)
## Apresentação
UIApresentações: Responsável por gerenciar a exibição das diferentes telas e elementos da interface do usuário.

## Negócio
MngAcessarSenha, MngGerarSenha, MngMonitorarDados, MngAtivar2FA: Classes que representam os diferentes casos de uso do sistema (acessar, gerar, monitorar e ativar 2FA).

MngGerenciadorSenha: Classe principal da camada de negócio, responsável por coordenar as ações dos outros gerenciadores.

MngEntidadeSenha: Classe que representa a entidade "Senha" no sistema.

## Persitência
DAORepositorioSenha: Interface que define os métodos para acessar e manipular as senhas no banco de dados.

## DataBase
DBRepositorioSenha: Implementação interface DAORepositorioSenha.
