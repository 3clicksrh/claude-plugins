# 3ClicksRH — Plugins pro Claude Code

## Instalar (produção)

```
claude plugin install 3clicksrh --marketplace 3clicksrh/claude-plugins
```

Na primeira vez, rode `/mcp` no Claude Code, escolha o servidor `3clicksrh` e
siga a autorização: o navegador abre, digite a URL/nome da sua empresa e faça
login normalmente. Em produção o login é sempre manual e os dados são reais.

## O que o plugin faz

- **Leitura** (colaboradores, férias, estrutura, avaliações, admissões):
  acontece direto, sem aprovação.
- **Escrita** (criar, alterar, aprovar, desligar): o Claude só **propõe**. A
  proposta fica pendente e você aprova ou rejeita em
  **3ClicksRH > Ações do assistente**. Nada muda sem a sua aprovação.
- Segue o **seu perfil**: o Claude nunca vê nem altera o que você não poderia
  ver ou alterar na tela do sistema.

## Testar em development

O plugin aponta para produção. Para testar sem risco, com dados de teste:

```
claude mcp add --transport http 3clicksrh-dev https://api-development.3clicksapp.com.br/api/v2/mcp/rpc
```

## Guia completo

Passo a passo no app do Claude, primeiro teste, problemas comuns e cuidados em
produção: `docs/mcp/guia-de-conexao.md` no repositório `3clicksrh/3ClicksRH-API`.
