
Bem vindo ao Netshare wiki!




## Fluxo das Atividades de Negócios:
***
![net](https://i.imgur.com/QbvR3fI.jpg)

## Diagrama de Classes de Uso:
![uso](https://i.imgur.com/JWNaD5a.png)


Cliente.
- Cadastre-se na plataforma, informando seus dados pessoais.
- Solicite o serviço de aluguel da conta.
- Efetuar o pagamento.


Colaborador.
- Cadastrar a conta.
- Receber o pagamento.

Netshare.
- Gerenciar todas os cadastros dos clientes.
- Registrar os pedidos de contas.
- Verificar a elegibilidade das contas em seu estoque.
- Entregar a conta ao cliente.

## Especificação de Cenário de Caso de Uso:
- REGRAS:
- RN1: Cliente só poderá realizar pedido após validar documentos
- RN2: Colaborador precisa fornecer uma conta autenticada
- RN3: A conta fornecida será posse da Netshare durante o período do aluguel
- RN4: Cliente não terá contato com o colaborador

## Caso de Uso - Realizar Pedido 
- Feito por: Victor Costa 
- Descrição: Permitir o cliente realizar um pedido no sistema
- Ator: Cliente
- Regras: RN1, RN4.
- Pré-Condição: Cliente se cadastrar no sistema
- Pós-Condição: Informação e pagamento do pedido registrado no sistema

![REGRAS DE USO](https://i.imgur.com/aSnPMIm.png)

## Protótipo de Telas - Realizar Pedido
- Feito por: Victor Costa
![proto1](https://i.imgur.com/gHHccQh.png)
Link do Protótipo no Figma: https://www.figma.com/proto/pOwoNXU6iXYAtSUa95de0Y/Prototyping-in-Figma?node-id=0%3A2&scaling=scale-down&page-id=0%3A1&starting-point-node-id=0%3A2

## Diagrama de Sequência Inicial - Realizar Pedido
- Feito por: Victor Costa

![seq2](https://i.imgur.com/NNdRqIK.png)

## Diagrama de Sequência - Realizar Pedido
- Feito por: Victor Costa

![seq1final](https://i.imgur.com/1b2aNJu.png)

## Diagrama de Classes de Projeto - Realizar Pedido
- Feito por: Victor Costa

![pj1](https://i.imgur.com/lsPuYS5.png)


## Caso de Uso - Entregar Pedido 
- Feito por: Lucas Tonin 
- Descrição: Gerenciamento de pedidos e liberação de contas
- Ator: Funcionário
- Regras: RN3, RN4.
- Pré-condição = solicitação de serviço.
- Pós-condição = liberação de conta para o cliente e liberação de pagamento para o colaborador.

![Finaliza pedido](https://i.imgur.com/OlraK6G.png)

## Protótipo de Telas - Entregar pedido
- Feito por: Lucas Tonin

![proto2](https://i.imgur.com/5hONwfz.png)

Link do Protótipo no Figma: https://www.figma.com/proto/pOwoNXU6iXYAtSUa95de0Y/Prototyping-in-Figma?node-id=112%3A1363&scaling=scale-down&page-id=108%3A1604&starting-point-node-id=112%3A1363&show-proto-sidebar=1

## Diagrama de Sequência Inicial - Entregar Pedido
- Feito por: Lucas Tonin

![seq1](https://i.imgur.com/AC16oSt.png)

## Diagrama de Sequência - Entregar Pedido
- Feito por: Lucas Tonin


![seq2final](https://i.imgur.com/IT6uj2C.png)

## Diagrama de Classes de Projeto - Entregar Pedido
- Feito por: Lucas Tonin

![pj2](https://i.imgur.com/v8Z0Uv5.png)


## Caso de Uso - Solicitação de colaboração 
- Feito por: João Pedro Bianchini 
- Descrição: Ceder conta e dados para o sistema empresa afim de receber em troca um contrato financeiro entre cliente e colaborador.
- Ator: Colaborador
- Regras: RN2, RN3, RN4.
- Pré-condição = ceder credenciais.
- Pós-condição = Contrato financeiro como pré-requisito.


![Colaborador](https://i.imgur.com/x2xyFba.png)

## Protótipo de Telas - Solicitação de colaboração
- Feito por: João Pedro B. Ramos
![proto3](https://i.imgur.com/IcZVovs.png)
Link do Protótipo no Figma: https://www.figma.com/proto/pOwoNXU6iXYAtSUa95de0Y/Prototyping-in-Figma?node-id=108%3A447&scaling=scale-down&page-id=108%3A382&starting-point-node-id=108%3A447


## Diagrama de Sequência Inicial - Solicitação de colaboração
- Feito por: João Pedro B. Ramos

![seq3](https://i.imgur.com/FNWjrW2.png)

## Diagrama de Sequência - Solicitação de colaboração
- Feito por: João Pedro B. Ramos

![seq3final](https://i.imgur.com/nsQ8mY4.png)

## Diagrama de Classes de Projeto - Solicitação de colaboração
- Feito por: João Pedro B. Ramos

![pj3](https://i.imgur.com/QGpp0Fx.png)

# Classes de domínio
![Dominio](https://i.imgur.com/aeqDGHU.png)

# Dicionário
### **Cliente:**

- Atributos: Usuario, senha e cpf.

- Funções: realizar pedidos.

### **Colaborador:**

- Atributos: usuário, senha e cpf.

- Funções: fornecer contas.

### **Pedido de aluguel:**

- Atributos: período e preço.

- Funções: possuir conta e solicitar pagamento.

### **Pagamento:**

- Atributos: valor e estado.

- Funções: solicitado pelo pedido.

### **Conta:**

- Atributo: login e senha

- Função: ficar no armazenamento.

### **Armazenamento:**

- Atributos: quantidades de contas.

- Função: armazenar contas.

## Membros:

> João Pedro Bianchini Ramos 🙏
> * = Cursando Ciência Da Computação na Faculdade Presbiteriana Mackenzie;
> * = Conhecimento na área de E-commerce e Marketplace (ex-estagiário), conhecimento básico em Python e C;
> * = Hobbies: Editar vídeos.

> Lucas Tonin Leite 🙏
> * = Cursando Ciência Da Computação na Faculdade Presbiteriana Mackenzie;
> * = Interessado em Ciência Aeroespacial, conhecimento em Python e C;
> * = Fã numero 1 de Dragon Ball, amante de gatos e pássaros.

> Victor Costa Nova Alexandre 🙏
> * = Cursando Ciência Da Computação na Faculdade Presbiteriana Mackenzie; 
> * = Interesse na área de criação de apps/jogos, conhecimento básico em Python e C;
> * = Como hobbie, curto jogar videogames. 🎮


