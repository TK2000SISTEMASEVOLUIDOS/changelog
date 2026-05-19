# Como manter o changelog público

Documento interno para o time TK2000. Usuários finais devem ignorar este arquivo
e usar os canais oficiais de suporte para dúvidas sobre versões.

## Visão geral

Este repositório é **espelho público** dos changelogs dos produtos comerciais
TK2000. A fonte primária do código está no repositório privado
[`Sistemas_XE8_MySQL`](https://github.com/TK2000SISTEMASEVOLUIDOS/Sistemas_XE8_MySQL).

Atualização hoje é **manual**. A automação via GitHub Action (Fase 3) entrará em
vigor depois — ver issue
[#23](https://github.com/TK2000SISTEMASEVOLUIDOS/Sistemas_XE8_MySQL/issues/23)
e [`docs/contributing/RELEASES.md`](https://github.com/TK2000SISTEMASEVOLUIDOS/Sistemas_XE8_MySQL/blob/develop/docs/contributing/RELEASES.md)
no repo privado.

## Fluxo manual atual

Para cada release de produto:

1. **No repo privado** (`Sistemas_XE8_MySQL`):
   - Bumpar versão: `scripts/bump-version.sh <slug> <patch|minor|major>`
   - Compilar e validar (Delphi 10.3.3 + Inno Setup 6)
   - Commit + tag: `git tag <slug>-v<versão>`
   - Push: `git push origin develop <slug>-v<versão>`

2. **Neste repo público** (`changelog`):
   - Abrir `<slug>/CHANGELOG.md`
   - Mover itens de `[Não lançado]` para uma nova seção `[<versão>] - <data>`
   - **Filtrar/reescrever** o que foi mudado para linguagem clara ao cliente
   - **Remover**: IDs internos (`TKSYS-XXXX`), nomes de clientes específicos,
     detalhes técnicos sem valor para o usuário final
   - Commit + push: `git push origin main`

3. **GitHub Pages publica automaticamente** em ~30 segundos.

## Convenção de seções (Keep a Changelog)

Dentro de cada versão, use uma ou mais das seções abaixo (em PT-BR):

- **Adicionado** — funcionalidade nova
- **Alterado** — mudança em funcionalidade existente
- **Descontinuado** — funcionalidade que será removida em versão futura
- **Removido** — funcionalidade que foi removida
- **Corrigido** — correção de bug
- **Segurança** — em caso de vulnerabilidade corrigida

## O que NÃO publicar aqui

- Refatorações internas sem impacto visível no produto.
- Mudanças em documentação técnica ou scripts internos.
- IDs internos do time (Jira/Linear/`TKSYS-XXXX`).
- Nomes ou identificadores de clientes específicos.
- Detalhes de bugs sensíveis (especialmente os relacionados a fiscal, pagamentos).

## Mapa de produto → pasta

| Slug             | Pasta neste repo     | Fonte no repo privado                                     |
| ---------------- | -------------------- | --------------------------------------------------------- |
| `tksysloja`      | `tksysloja/`         | `D7_SysLoja/` + `Utilitarios/SPED/` + Gerenciador Relatórios |
| `tkpdv`          | `tkpdv/`             | `D7_Pdv/` + `Utilitarios/IntegracaoK8/`                   |
| `tkpdv-offline`  | `tkpdv-offline/`     | `PDVOffline/` + `Utilitarios/TEF/`                        |
| `tkdash-sync`    | `tkdash-sync/`       | `Utilitarios/SincronizadorTKDash/`                        |
| `tksales`        | `tksales/`           | `Utilitarios/TKSales/`                                    |
| `tkserver`       | `tkserver/`          | `Utilitarios/TKServer/`                                   |
| `buscapreco`     | `buscapreco/`        | `Utilitarios/BuscaPreco/`                                 |
| `sysloja-update` | `sysloja-update/`    | `Utilitarios/SysLoja Update Online/`                      |

## Critérios SemVer

Ver [`docs/contributing/RELEASES.md`](https://github.com/TK2000SISTEMASEVOLUIDOS/Sistemas_XE8_MySQL/blob/develop/docs/contributing/RELEASES.md)
no repo privado para regras detalhadas e exemplos.

## Rodar o Pages localmente (opcional)

Pra previsualizar antes de fazer push:

```bash
gem install bundler jekyll
echo "source 'https://rubygems.org'" > Gemfile
echo "gem 'github-pages', group: :jekyll_plugins" >> Gemfile
bundle install
bundle exec jekyll serve
```

Abre em `http://localhost:4000`. Não é obrigatório — o GitHub Pages renderiza
automaticamente após push.
