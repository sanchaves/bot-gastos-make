# FinBot Gastos

Automação de controle financeiro pessoal usando **Telegram**, **Make** e **Google Sheets**.

O projeto permite registrar receitas e despesas em uma planilha apenas enviando uma mensagem para um bot no Telegram. A automação recebe a mensagem, interpreta os dados, identifica se o lançamento é uma entrada ou uma saída e adiciona uma nova linha na base de dados da planilha.

## Objetivo

O objetivo do projeto é facilitar o registro diário de gastos e receitas, evitando que informações financeiras sejam esquecidas durante a rotina.

A proposta surgiu da necessidade de alimentar uma planilha de controle financeiro de forma mais rápida, sem precisar abrir manualmente o Google Sheets a cada novo lançamento.

## Tecnologias utilizadas

* Telegram Bot
* Make
* Google Sheets
* Text Parser
* Router / Flow Control

## Como funciona

O usuário envia uma mensagem no Telegram no seguinte formato:

```text
Mês, Descrição, Valor, Categoria, Método de Pagamento
```

Exemplo de despesa:

```text
Junho, Mercado, 50, Fixa, Cartão de Crédito
```

Exemplo de receita:

```text
Junho, Precision, 2400, Receita, Depósito
```

O Make recebe a mensagem enviada ao bot, separa os dados com o módulo Text Parser, verifica a categoria do lançamento e insere as informações na aba `Base` do Google Sheets.

## Demonstração do fluxo

### Cenário no Make

![Fluxo no Make](assets/fluxo-make.png)

### Exemplo de mensagem no Telegram

![Exemplo no Telegram](assets/exemplo-telegram.png)

### Registro criado na planilha

![Exemplo na planilha](assets/exemplo-planilha.png)

------------------------------------------------


Para reproduzir o projeto, cada usuário deve criar seu próprio bot no Telegram, sua própria conexão no Make e sua própria planilha no Google Sheets.

## Status do projeto

Projeto funcional em versão MVP.

## Melhorias futuras

* Aceitar mensagens com formato mais curto.
* Permitir categorias abreviadas.
* Identificar o mês automaticamente.
* Validar categorias antes de inserir na planilha.
* Criar comando de ajuda no Telegram.
* Enviar resumo semanal ou mensal.
* Integrar futuramente com WhatsApp.
* Criar dashboard mais completo no Google Sheets ou Looker Studio.

## Autor
Alessandra Chaves Vedoy

Projeto desenvolvido como estudo prático de automação e integração entre sistemas.
