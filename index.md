---
layout: home
title: Início
---

# Changelog público — TK2000

Histórico de mudanças dos produtos públicos da [TK2000](https://www.tk2000.com.br).

Este site é o **espelho público** dos changelogs dos produtos comerciais TK2000.
A fonte primária do código está em um repositório privado.

## Produtos

| Produto                                                       | Descrição                                                          |
| ------------------------------------------------------------- | ------------------------------------------------------------------ |
| [**TKSysLoja**](./tksysloja/CHANGELOG.md)                     | Retaguarda principal (inclui Gerador SPED, Gerenciador de Relatórios) |
| [**TKPDV**](./tkpdv/CHANGELOG.md)                             | Frente de caixa (inclui Integração K8)                             |
| [**TKPDV Offline**](./tkpdv-offline/CHANGELOG.md)             | PDV em modo offline (inclui TEF)                                   |
| [**TKDash Sincronizador**](./tkdash-sync/CHANGELOG.md)        | Sincronização de dados com a plataforma TKDash                     |
| [**TKSales**](./tksales/CHANGELOG.md)                         | Força de vendas                                                    |
| [**TKServer**](./tkserver/CHANGELOG.md)                       | Servidor de integração                                             |
| [**BuscaPreço**](./buscapreco/CHANGELOG.md)                   | Terminal de consulta de preço                                      |
| [**SysLoja Update Online**](./sysloja-update/CHANGELOG.md)    | Atualizador automático do SysLoja                                  |

## Como ler

Cada produto evolui de forma **independente** e segue
[Versionamento Semântico](https://semver.org/lang/pt-BR/) (`MAJOR.MINOR.PATCH`):

- **MAJOR** — mudança que quebra compatibilidade com versões anteriores
  (ex: migração obrigatória de banco de dados, mudança de formato de arquivo)
- **MINOR** — funcionalidade nova adicionada sem quebrar nada existente
- **PATCH** — correção de bug, ajuste interno, melhoria de performance

O formato dos changelogs segue
[Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/).

## Suporte

Se você é cliente TK2000 e tem dúvidas sobre uma versão específica, entre em
contato pelos canais oficiais de suporte. Este repositório é **somente leitura**.
