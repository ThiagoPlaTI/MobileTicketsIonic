# MobileTicketsIonic
Trabalho terceiro período faculdade
Sistema de Controle de Atendimento
📌 Descrição

Este projeto consiste em um Sistema de Controle de Atendimento para laboratórios médicos, desenvolvido como atividade acadêmica da disciplina de Desenvolvimento Web.

O sistema tem como objetivo controlar filas de atendimento através da emissão e gerenciamento de senhas, permitindo a organização dos atendimentos conforme regras de prioridade previamente definidas.

A aplicação foi desenvolvida utilizando:

Ionic Framework
Angular
TypeScript
Node.js
MySQL
🎯 Objetivos
Emitir senhas para atendimento.
Gerenciar filas de atendimento.
Aplicar regras de prioridade.
Registrar atendimentos realizados.
Exibir painel de chamadas.
Gerar relatórios estatísticos.
🏥 Tipos de Senha

O sistema trabalha com três categorias de atendimento:

SP - Senha Prioritária

Possui a maior prioridade na fila de atendimento.

SE - Senha para Retirada de Exames

Possui prioridade intermediária devido ao baixo tempo médio de atendimento.

SG - Senha Geral

Possui a menor prioridade entre os tipos de atendimento.

🔢 Formato das Senhas

As senhas seguem o padrão:

YYMMDD-PPSQ

Exemplo:

260601-SP01

Onde:

YY = Ano
MM = Mês
DD = Dia
PP = Tipo da Senha
SQ = Sequência diária da senha
⚙️ Regras de Atendimento

A ordem de chamada segue o modelo:

SP → SE/SG → SP → SE/SG

Regras:

Senhas SP possuem prioridade máxima.
Após uma SP, o sistema busca uma SE.
Caso não exista SE, será chamada uma SG.
O ciclo continua até o encerramento das filas.
📊 Funcionalidades
Emissão de senhas.
Controle de filas.
Chamada de próxima senha.
Histórico das últimas 5 senhas chamadas.
Controle de horário de expediente.
Registro de atendimentos.
Relatórios diários.
Relatórios mensais.
🖥️ Tecnologias Utilizadas
Frontend
Ionic Framework
Angular
TypeScript
HTML5
SCSS
Backend
Node.js
Express.js
Banco de Dados
MySQL 8.0
📂 Estrutura do Projeto
controle-atendimento/
│
├── frontend/
│   ├── src/
│   ├── assets/
│   └── pages/
│
├── backend/
│   ├── controllers/
│   ├── routes/
│   ├── services/
│   ├── database/
│   └── app.js
│
└── README.md
▶️ Como Executar
Instalar dependências
npm install
Executar aplicação Ionic
ionic serve
Executar backend
npm start
