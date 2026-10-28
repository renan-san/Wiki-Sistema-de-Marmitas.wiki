## Diagrama de Classes do Projeto (Arquitetura)

Este diagrama representa o modelo de classes de projeto atualizado, incluindo as camadas de controladores, serviços e as entidades do sistema.

Diagrama de Classes de Projeto
<img width="1509" height="822" alt="Captura de tela 2026-10-26 194315" src="https://github.com/user-attachments/assets/c5829fd1-e455-4e59-9063-772f9b813b1e" />

### Estrutura do Diagrama de Classes:
O diagrama de projeto detalha a arquitetura do sistema com as seguintes adições:
*   **Controllers:** Representados por `AssinaturaController`, responsável por gerenciar operações como `criarAssinatura()` e `cancelarAssinatura()`.
*   **Services:** Contém classes de serviço como `AssinaturaService` (delega regras de negócios como `processarAssinatura()` e `aplicarPlano()`) e `PagamentosService` (que delega operações como `autorizarPagamento()` e `estornarPagamento()`).
*   **Entidades:** Classes fundamentais do negócio, como `Assinante`, `Assinatura`, `PlanoAssinatura`, `Pedido`, `ItemPedido` e `Pagamento`, possuindo métodos e tipos de dados estruturados.
*   **Atores Externos:** Inclusão da classe `OperadoraCartaoCredito` (marcada com o estereótipo `<<external>>`), que é utilizada pela classe `Pagamento` para processar transações financeiras.

### **Diagrama de Sequências**

<img width="1337" height="393" alt="1" src="https://github.com/user-attachments/assets/f0040b48-1769-4814-942f-d6af25d855e1" />
<img width="1333" height="365" alt="2" src="https://github.com/user-attachments/assets/fcfef17c-f370-404a-b69c-3bdf9ee42935" />
<img width="1305" height="521" alt="3" src="https://github.com/user-attachments/assets/215ac22c-e69f-4a1f-b955-06edc5e9bdf7" />
<img width="1302" height="477" alt="4" src="https://github.com/user-attachments/assets/0ae9fa69-99a0-4824-90d9-6da92c17d3fe" />
<img width="1343" height="450" alt="5" src="https://github.com/user-attachments/assets/65c80d7f-5093-45b7-b099-23d51a8c2402" />

Nome dos integrantes:

Renan Dos Santos Jesus (RA: 107480)
Mateus Fernandes de Araujo (RA: 107310580)
João Pedro Nascimento Simões (RA: 10427517)
