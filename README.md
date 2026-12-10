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

## Guia completo

Passo a passo no app do Claude, primeiro teste e problemas comuns: peça o guia
de conexão ao time da 3ClicksRH.
