# Relatório — Biblioteca pessoal — semana 5

## Viabilidade

- Grupo: Dupla 12
- Integrantes: Artur Gevasio Lira da Silva e João Vitor Bezerra Moura
- Repositório: https://github.com/arturgevasio/desenvolvimentocomia
- Exemplo: https://github.com/arturgevasio/desenvolvimentocomia/commit/c35043e879c87e555daf2d14b2bb244a6e8b7089
- Veredito: Atende

O link do commit abre. O texto nomeia o caso: o agente propôs busca com SQL concatenado; a dupla recusou essa parte por injeção e reescreveu com consulta parametrizada; ficou a estrutura e os nomes. A capa local entrou como função à parte. O critério está escrito: segurança e legibilidade.

## SWOT

### Forças

A decisão não fica em “revisamos o código”. Há recusa, reescrita e um pedaço aceito, cada um com motivo. A porta humana é o merge e a mudança do contrato da API, porque alteram o comportamento visível. A constitution entra com a regra de que entrada de usuário não vai para SQL sem parametrização.

### Fraquezas

O PDF não cola o trecho antes e depois. A leitura do que mudou depende de abrir o commit. A função de capas locais aparece no relato sem o mesmo critério de aceite da consulta.

### Oportunidades

Um comentário no commit, apontando a linha concatenada e a linha parametrizada, deixa a recusa visível sem precisar do PDF.

### Ameaças

Aceitar de novo SQL montado por string, em outra rota, desfaz a regra que a dupla acabou de aplicar.

## Stack técnica

**Parecer: Sem mudança.** Python, Tkinter, sqlite3 e pathlib continuam. A capa local segue arquivo no disco, não busca externa de ISBN.

## Recomendação

**Mantenham a consulta parametrizada como regra do repositório, inclusive nas rotas que ainda não passaram por este commit.**

O caso mostra proposta, recusa e reescrita. A porta humana ficou no merge e no contrato da API.
