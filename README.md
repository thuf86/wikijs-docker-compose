# 📚 Wiki.js — Ambiente Docker Compose

![Wiki.js](https://img.shields.io/badge/Wiki.js-2-blue) ![Database](https://img.shields.io/badge/PostgreSQL-13-green) ![Documentação](https://img.shields.io/badge/Documenta%C3%A7%C3%A3o-PT--BR-yellow)

## 🎯 Visão geral

Configuração Docker Compose para uma instância Wiki.js com PostgreSQL.

## 📁 Estrutura

- `docker-compose.yml`: definição dos serviços e dependências.

## 📋 Requisitos

Docker Engine e Docker Compose compatíveis com as imagens definidas no arquivo.

## 🚀 Preparação do ambiente

Revise o arquivo `docker-compose.yml`, configure credenciais exclusivas e confira portas, volumes e permissões antes da implantação. Não publique senhas ou arquivos de configuração privados.

Validação local da configuração:

```bash
docker compose config --quiet
```

Após revisão e autorização para iniciar os serviços:

```bash
docker compose up -d
docker compose ps
```

## 📚 Referências

- [Wiki.js](https://docs.requarks.io/)
- [Docker Compose](https://docs.docker.com/compose/)

## 🔒 Limitações

A implantação não foi executada nesta revisão. Verifique atualizações de segurança e compatibilidade antes do uso em produção.
