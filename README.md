# Projeto EduTech — Plataforma de Cursos

Plataforma web de cursos desenvolvida de forma guiada com a turma do curso **Técnico em Desenvolvimento de Sistemas do Senac Sobradinho — Polo Planaltina/DF**, durante a **UC7 — Desenvolver aplicações web**.

## Contexto

Este é o projeto integrador prático da UC7: ao longo das missões da disciplina, os estudantes construíram, passo a passo, uma aplicação web completa — do HTML/CSS inicial até servidor, banco de dados, cadastro, login e contato gravando no banco. Este repositório é a versão de referência do instrutor, usada para demonstrar cada etapa em sala e validar o que era pedido nas entregas.

## Objetivo

- Servir como modelo funcional do projeto que cada estudante desenvolve na UC7.
- Demonstrar na prática front-end, servidor Node.js/Express e persistência em MySQL trabalhando juntos.
- Apoiar a avaliação das competências da UC7 com um exemplo real e executável.

## O que contém

- `public/` — páginas, estilos e scripts do front-end.
- `server.js` — servidor Express com rotas da aplicação.
- `db.js` — conexão e consultas ao banco de dados MySQL.
- `DATA/` e `IMAGES/` — dados e imagens utilizados pela plataforma.
- Autenticação com sessão e senha protegida com bcrypt.

## Tecnologias

HTML, CSS, JavaScript, Node.js, Express, MySQL (`mysql2`), `express-session`, `bcryptjs`, `cors` e `dotenv`.

## Como executar

Requer Node.js e um banco MySQL configurado em arquivo `.env` local (não versionado).

```bash
npm install
npm start
```

## Status

Projeto ativo, em uso com a turma da UC7 (criado em novembro de 2026 e atualizado continuamente durante a disciplina). O manual de finalização para os estudantes está no repositório `Manual-EduTech`.

## Autor

Rickson Jordan — Instrutor de TI e Desenvolvedor de Sistemas, Brasília/DF.
