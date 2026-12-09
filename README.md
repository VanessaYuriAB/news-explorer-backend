# 🗞️ News Explorer — Backend

API **back-end** do projeto **News Explorer**, responsável por autenticação, gerenciamento
de usuários e persistência de artigos salvos.

Este repositório implementa uma **API REST** robusta, segura e desacoplada, com foco em
**boas práticas de backend**, **segurança** e **testabilidade**.

> 📌 _Repositório do front-end: https://github.com/VanessaYuriAB/news-explorer-frontend_

---

## 🌐 API Online

Base URL: https://api.newsexplorer.sevencomets.com

---

## 🧠 Destaques Técnicos

- Node.js + Express
- MongoDB com schemas bem definidos
- Autenticação e autorização via **JWT**
- Rotas protegidas e separação clara de responsabilidades
- Validação rigorosa de dados
- Tratamento centralizado de erros
- Logs de requisição e erro
- Testes de integração com **Jest** e **Supertest**
- Deploy, inicialmente, em servidor próprio na **Google Cloud**, posteriormente, em **Render**
  (**Web Service**) com domínio customizado
- Banco de dados gerenciado via MongoDB Atlas

---

## 🧱 Stack

- **Runtime:** Node.js
- **Framework:** Express
- **Banco de dados:** MongoDB (Atlas)
- **Auth:** JWT
- **Testes:** Jest, Supertest
- **Deploy:** Render

---

## 🚀 Evolução da Infraestrutura

Durante a manutenção do projeto, a infraestrutura foi migrada de uma máquina virtual no Google
Cloud para uma arquitetura baseada em serviços gerenciados.

#### Arquitetura atual

- Frontend: Vercel
- Backend: Render
- Banco de dados: MongoDB Atlas
- Autenticação: JWT
- Domínio personalizado da API: `api.newsexplorer.sevencomets.com`

#### Motivações da migração

- Redução de custos operacionais
- Simplificação do processo de deploy
- Eliminação da necessidade de gerenciamento manual de servidor
- Preservação do domínio público da API sem impacto para o frontend

#### Atividades realizadas

- Publicação do backend no Render a partir do GitHub
- Configuração de variáveis de ambiente em produção
- Configuração de domínio personalizado
- Atualização dos registros DNS
- Emissão automática de certificado SSL
- Integração com MongoDB Atlas
- Validação completa do fluxo de autenticação e persistência de dados

A aplicação continua acessível pelos mesmos endpoints públicos, mantendo compatibilidade total
com o frontend já hospedado na Vercel.

---

## 🔗 Integração

Este backend é consumido pelo front-end React disponível em:

👉 https://news-explorer-front-end.vercel.app

---

## 📂 Documentação Técnica

O projeto contém um **README técnico** detalhado com arquitetura, fluxos de autenticação,
estrutura, decisões técnicas e roadmap — está disponível aqui:

➡️ [_README.technical.md_](https://github.com/VanessaYuriAB/news-explorer-backend/blob/main/README.technical.md)

---

## 🚀 Status

✔️ API estável e em produção  
✔️ Coberta por testes de integração  
✔️ Projeto final do bootcamp TripleTen

---

Desenvolvido por **Vanessa Yuri A. Brito**
