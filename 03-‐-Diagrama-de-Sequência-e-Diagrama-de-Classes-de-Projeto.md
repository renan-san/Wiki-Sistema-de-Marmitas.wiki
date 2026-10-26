## Diagrama de Classes do Projeto (Arquitetura)

Este diagrama representa o modelo de classes de projeto atualizado, incluindo as camadas de controladores, serviços e as entidades do sistema.

Diagrama de Classes de Projeto
<img width="1509" height="822" alt="Captura de tela 2026-10-26 194315" src="https://github.com/user-attachments/assets/c5829fd1-e455-4e59-9063-772f9b813b1e" />
ub.com/renan-san/Wiki-Sistema-de-Marmitas/blob/main/Diagrama_em_branco.pdf)

### Estrutura do Diagrama de Classes:
O diagrama de projeto detalha a arquitetura do sistema com as seguintes adições:
*   **Controllers:** Representados por `AssinaturaController`, responsável por gerenciar operações como `criarAssinatura()` e `cancelarAssinatura()`.
*   **Services:** Contém classes de serviço como `AssinaturaService` (delega regras de negócios como `processarAssinatura()` e `aplicarPlano()`) e `PagamentosService` (que delega operações como `autorizarPagamento()` e `estornarPagamento()`).
*   **Entidades:** Classes fundamentais do negócio, como `Assinante`, `Assinatura`, `PlanoAssinatura`, `Pedido`, `ItemPedido` e `Pagamento`, possuindo métodos e tipos de dados estruturados.
*   **Atores Externos:** Inclusão da classe `OperadoraCartaoCredito` (marcada com o estereótipo `<<external>>`), que é utilizada pela classe `Pagamento` para processar transações financeiras.


Nome dos integrantes:

Renan Dos Santos Jesus (RA: 107480
Mateus Fernandes de Araujo (RA: 107310580)
João Pedro Nascimento Simões (RA: 10427517)
