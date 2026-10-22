## Modelo de Domínio — Serviço de Assinatura de Marmitas

### Participantes 
* João Pedro Nascimento Simões - 10427517  
* Renan Dos Santos Jesus - 10748027

**Caso de uso:** Assinar Plano de Refeições

### Dicionário de Classes (Modelo de Domínio)

| Classe | Descrição | Atributos |
|---|---|---|
| Assinante | Contrata o serviço, identificado por celular validado via SMS | `numeroCelular`, `preferenciaAlimentar` |
| EnderecoEntrega | Endereço de entrega vinculado ao assinante | `logradouro`, `numero`, `cep` |
| Assinatura | Contrato ativo do assinante com um plano | `numeroProtocolo`, `status` |
| PlanoAssinatura | Regras comerciais contratadas | `nome`, `quantidadeRefeicoes`, `periodicidade`, `valor` |
| Pedido | Seleção de itens do cardápio gerada dentro de uma assinatura | `status` |
| Pagamento | Tentativa/transação de cobrança da assinatura | `dadosCartaoCredito`, `statusAutorizacao` |
| ItemCardapio | Prato/acompanhamento/sobremesa, diferenciado por `categoria` | `nome`, `categoria` |

*Nota: Operadora de Cartão de Crédito não entrou como classe no modelo de domínio, pois é um ator externo, fora do domínio interno.*

### Diagrama de Domínio Inicial

<img width="1450" height="1151" alt="Diagrama de Domínio" src="https://github.com/user-attachments/assets/eaf95d02-044e-4a41-ba3b-6aa4d4026dff" />

### Associações (Modelo de Domínio)

| Associação | Sentido | Multiplicidade | Tipo |
|---|---|---|---|
| possui | Assinante → EnderecoEntrega | 1 — 1..* | Simples |
| realiza | Assinante → Assinatura | 1 — 0..* | Simples |
| vincula | Assinatura → PlanoAssinatura | 0..* — 1 | Simples |
| contém | Assinatura → Pedido | 1 — 1..* | Composição |
| processa | Assinatura → Pagamento | 1 — 1..* | Simples |
| contém | Pedido → ItemCardapio | 1 — 1..* | Composição |
