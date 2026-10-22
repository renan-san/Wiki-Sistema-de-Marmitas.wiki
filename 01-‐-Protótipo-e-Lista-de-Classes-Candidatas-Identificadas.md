# Projeto: Plataforma Minha Refeição 

**Universidade Presbiteriana Mackenzie**  
**Curso:** Ciência da Computação  
**Disciplina:** Projeto de Software  

---

## Visão Geral do Projeto
A plataforma **Minha Refeição** é um serviço de alimentação por assinatura que permite aos clientes receberem refeições prontas em casa. O sistema possibilita contratar planos de assinatura, definir a periodicidade, selecionar pratos e acompanhamentos, registrar preferências alimentares, informar endereço e efetuar o pagamento.

## Objetivo desta Entrega (Entrega 1)
Apresentar o protótipo e o fluxo de navegação principal (Caminho Feliz) para o cenário de negócio **Assinar Plano de Refeições**.
*   **Ator Principal:** Assinante.
*   **Ator Secundário:** Operadora de Cartão de Crédito.

## Links Importantes
*   **Protótipo Interativo (Figma):** [Acessar Protótipo](https://www.figma.com/proto/nE7LPY0XSAsMsOTVRmASM5/Sistema-de-Marmitas?node-id=0-1&t=L64IPhfzMGAJaKjZ-1)
*   **Vídeo de Apresentação:** [Assistir no YouTube](https://youtu.be/fcTLTQqnB_o?is=irvL3N6QeavnBn63)

## Fluxo de Navegação (Caminho Feliz)
A sequência de telas prototipada reflete estritamente os passos do fluxo principal:

**1. Tela de Autenticação**  
*O usuário informa o seu número de celular para iniciar o acesso à plataforma.*  
![Tela 1 - Autenticação](https://github.com/user-attachments/assets/cd0606f8-49d5-442f-8cec-bf74ec5647c6)

**2. Tela de Validação SMS**  
*O sistema solicita o código de confirmação enviado por SMS e realiza a validação de segurança.*  
![Tela 2 - Validação SMS](https://github.com/user-attachments/assets/bbec09dd-4a83-47ff-bc41-f111de67ff14)

**3. Tela de Planos de Assinatura**  
*Apresentação dos planos disponíveis, detalhando a quantidade de refeições, a periodicidade de entrega e o valor do pacote.*  
![Tela 3 - Planos de Assinatura](https://github.com/user-attachments/assets/31534c25-0dd9-423c-9294-5ca5a267ea09)

**4. Tela de Preferências Alimentares**  
*Solicitação e armazenamento das restrições do cliente, com as opções: tradicional, vegetariana ou sem lactose.*  
![Tela 4 - Preferências Alimentares](https://github.com/user-attachments/assets/f2048eda-2264-4c1e-8713-c6501f1ca911)

**5. Tela de Pratos Principais**  
*Exibição e seleção dos pratos principais disponíveis no cardápio, filtrados pelas preferências informadas.*  
![Tela 5 - Pratos Principais](https://github.com/user-attachments/assets/a4057130-df35-483f-9baf-30edfccb18e3)

**6. Tela de Acompanhamentos**  
*Exibição e seleção das opções de acompanhamentos para compor as refeições.*  
![Tela 6 - Acompanhamentos](https://github.com/user-attachments/assets/0d351195-d589-4109-9c94-7eb10d921d5c)

**7. Tela de Sobremesas**  
*Exibição e seleção das opções de sobremesas disponíveis para o plano.*  
![Tela 7 - Sobremesas](https://github.com/user-attachments/assets/8870a759-023b-435d-94c3-e25faa16ae9e)

**8. Tela de Resumo do Pedido**  
*Apresentação da composição completa do pedido, agrupando os itens escolhidos para a conferência do assinante.*  
![Tela 8 - Resumo do Pedido](https://github.com/user-attachments/assets/32654416-b29e-422c-81cf-e8a08de9d185)

**9. Tela de Endereço de Entrega**  
*Formulário para o assinante informar, confirmar e armazenar o endereço onde as marmitas serão entregues.*  
![Tela 9 - Endereço de Entrega](https://github.com/user-attachments/assets/19a3d0ae-a2f8-497c-bbff-289f35b1a315)

**10. Tela de Pagamento**  
*Com a assinatura com status de Aguardando Pagamento, o sistema apresenta o valor total e solicita os dados do cartão de crédito.*  
![Tela 10 - Pagamento](https://github.com/user-attachments/assets/9abd8cb8-f839-419e-a0b4-2ec50539d59d)

**11. Tela de Confirmação Final**  
*Tela de sucesso gerada após a aprovação do pagamento, exibindo o número de protocolo gerado, o resumo do plano e a previsão da primeira entrega.*  
![Tela 11 - Confirmação Final](https://github.com/user-attachments/assets/37dc3de9-051c-4135-97e9-73de32a83f58)

---

## Lista de Classes Candidatas Identificadas

- **`Assinante`:**
  * **Descrição:** Representa o cliente que realiza a contratação do plano de refeições e a seleção dos pratos.
  * **Atributos:** `numeroCelular`, `codigoConfirmacao`, `statusValidacao`.

- **`PlanoAssinatura`:**
  * **Descrição:** Define as opções de pacotes disponíveis para contratação.
  * **Atributos:** `nomePlano`, `quantidadeRefeicoes`, `periodicidadeEntrega`, `valor`.

- **`PreferenciasAlimentares`:**
  * **Descrição:** Agrupa as restrições e tipos de alimentação definidos pelo assinante.
  * **Atributos:** `tipoPreferencial` (ex: Tradicional, Vegetariana, Sem Lactose).

- **`CardapioSemana`:**
  * **Descrição:** Estrutura as refeições disponíveis no período ativo, filtradas conforme o plano e preferências.
  * **Atributos:** `dataInicio`, `dataFim`, `listaRefeicoes`.

- **`Refeicao`:**
  * **Descrição:** Item individual disponível no cardápio.
  * **Atributos:** `idRefeicao`, `nome`, `categoria`.
  * **Especializações / Subclasses:**
    * **`PratoPrincipal`:** Opções de pratos principais disponíveis.
    * **`Acompanhamento`:** Opções de acompanhamentos disponíveis.
    * **`Sobremesa`:** Opções de sobremesas disponíveis.

- **`Assinatura`:**
  * **Descrição:** Representa o contrato de assinatura ativo ou pendente do usuário no sistema.
  * **Atributos:** `numeroProtocolo`, `statusAssinatura`, `dataAtivacao`.

- **`PedidoPlano` / `Carrinho`:**
  * **Descrição:** Agrupa as seleções feitas pelo assinante para o ciclo contratado.
  * **Atributos:** `pratosPrincipaisSelecionados`, `acompanhamentosSelecionados`, `sobremesasSelecionadas`.

- **`EnderecoEntrega`:**
  * **Descrição:** Armazena as informações do local onde as marmitas serão entregues.
  * **Atributos:** `endereço`, `complemento`, `bairro`, `cidade`,`estado`, `cep`.

- **`Pagamento`:**
  * **Descrição:** Modela a transação financeira da assinatura e a interação com a operadora de cartão.
  * **Atributos:** `dadosCartao`, `statusPagamento`, `dataHoraTransacao`.

---

## Equipe e Distribuição de Responsabilidades
*   **Renan Dos Santos Jesus (RA: 10748027)** - Estruturação da WIKI e criação de telas.
*   **João Pedro Nascimento Simões (RA: 10427517)** - Estruturação do fluxo no Figma e criação de telas.
