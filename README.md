# 3ClicksRH para o Claude

Conecte o Claude ao seu 3ClicksRH e use o sistema conversando. Pergunte sobre colaboradores, férias, admissões e avaliações, e peça ao Claude para preparar ações. Nada é alterado sem a sua aprovação.

Funciona no **app do Claude** (web, desktop e celular) e no **Claude Code**. Leva de 10 a 15 minutos.

- [O que você pode fazer](#o-que-você-pode-fazer)
- [Antes de começar](#antes-de-começar)
- [Conectar no app do Claude](#conectar-no-app-do-claude)
- [Conectar no Claude Code](#conectar-no-claude-code)
- [Primeiro teste](#primeiro-teste)
- [Como funciona a aprovação](#como-funciona-a-aprovação)
- [Segurança e privacidade](#segurança-e-privacidade)
- [Desconectar](#desconectar)
- [Problemas comuns](#problemas-comuns)

## O que você pode fazer

Conectado, você pede em linguagem normal **o que o seu perfil já faz no 3ClicksRH**. O plugin cobre os três produtos:

| Produto                  | Exemplos de pedido                                                                                                                                             |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Portal RH**            | "Quais colaboradores estão com férias vencidas?" · "Prepare a solicitação de férias da Maria de 12 a 26 de janeiro." · "Resuma as pendências da minha equipe." |
| **Gestão de Desempenho** | "Como está o ciclo de avaliação desta empresa?" · "Quem ainda não respondeu a avaliação?"                                                                      |
| **Admissão Digital**     | "Mostre as admissões em andamento e o que está pendente em cada uma."                                                                                          |

Dica: peça o que você faria na tela. Se uma resposta parecer estranha, peça ao Claude para **mostrar de onde veio o dado**.

## Antes de começar

Você precisa de:

1. Um usuário **ativo** no 3ClicksRH da sua empresa (o mesmo login do dia a dia).
2. O **endereço ou o nome da sua empresa** no 3ClicksRH, por exemplo `suaempresa.3clicksapp.com.br`.
3. Uma conta do Claude que aceite **conectores personalizados** (app) ou o **Claude Code** instalado.

> O login é sempre feito por você, com o seu usuário. Não use senha compartilhada nem automação.

## Conectar no app do Claude

1. No Claude, abra **Configurações > Conectores** e escolha **Adicionar conector personalizado**. Os nomes do menu podem mudar um pouco com o tempo.
2. Em **Nome**, escreva `3ClicksRH`.
3. Em **URL**, cole:

   ```
   https://api.3clicksapp.com.br/api/v2/mcp/rpc
   ```

4. Salve e clique em **Conectar**. O navegador abre a tela **Conectar agente de IA** do 3ClicksRH.
5. Digite a **URL ou o nome da sua empresa** e clique em **Continuar**.
6. Entre com o seu usuário e senha de sempre.
7. Você volta ao Claude e o conector aparece como conectado.

**Conta do Claude de organização (Team ou Enterprise):** quem administra a organização precisa adicionar o conector primeiro, em Configurações da organização. Depois, cada pessoa só clica em **Conectar** e faz o login.

## Conectar no Claude Code

Instale o plugin oficial:

```
claude plugin install 3clicksrh --marketplace 3clicksrh/claude-plugins
```

Depois rode `/mcp` no Claude Code, escolha o servidor `3clicksrh` e siga a autorização: o navegador abre, você digita a empresa e faz login.

Para receber melhorias do plugin, atualize quando quiser:

```
claude plugin marketplace update 3clicksrh-plugins
```

## Primeiro teste

Peça ao Claude, nesta ordem:

1. **"Quem sou eu no 3ClicksRH e de qual empresa?"**
2. **"Liste os 5 colaboradores mais recentes da minha empresa."**

Se ele respondeu com dados da sua empresa, está conectado.

## Como funciona a aprovação

| Tipo de pedido                                                                 | O que acontece                                                                     |
| ------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------- |
| **Leitura**: consultar colaboradores, férias, estrutura, avaliações, admissões | Acontece direto, sem aprovação.                                                    |
| **Escrita**: criar, alterar, aprovar, desligar                                 | O Claude só **propõe**. A proposta fica **pendente** até você aprovar ou rejeitar. |

- Você aprova ou rejeita em **3ClicksRH > Ações do assistente**. Se o seu cliente do Claude mostrar a confirmação na própria conversa, pode aprovar ali. Sem resposta em 55 segundos, a proposta vai para a tela.
- **Nenhuma escrita acontece sem a sua aprovação.** Propostas pendentes e vencidas expiram.
- Revise a proposta antes de aprovar: ela altera dados reais da sua empresa.

## Segurança e privacidade

- **Seu perfil manda.** O Claude só enxerga e altera o que você poderia ver e alterar na tela do sistema.
- **Uma empresa por sessão.** A sessão fica ligada à empresa em que você fez login. Quem é multiempresa escolhe a empresa no login; para trocar, desconecte e conecte de novo.
- **Tudo é registrado.** Toda escrita aprovada fica na auditoria do 3ClicksRH.
- **Nada de segredo neste repositório.** Aqui há só a descrição do plugin e o endereço público do serviço, que responde `401` a quem não está autenticado.
- **Dados pessoais:** não cole CPF, endereço ou outros dados de colaboradores em conversas fora do conector.

## Desconectar

- **App do Claude:** Configurações > Conectores > 3ClicksRH > **Desconectar**.
- **Claude Code:** `claude plugin uninstall 3clicksrh`.

A sessão também expira sozinha. O acesso se renova em segundo plano por até 180 dias; depois disso, é só conectar de novo.

## Problemas comuns

| Sintoma                                                                 | O que fazer                                                                                                                                          |
| ----------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| O navegador não abre, ou o login não volta para o Claude                | Tente de novo pelo botão **Conectar**. Confira se o navegador não bloqueou a janela e use o mesmo navegador em que você já está logado no 3ClicksRH. |
| "Acesso proibido"                                                       | Você tentou entrar numa empresa onde o seu usuário não existe, ou usou o endereço de outra empresa. Confira a URL ou o nome da empresa no login.     |
| "Usuário não encontrado" ou senha inválida                              | É o mesmo login do 3ClicksRH. Se esqueceu a senha, use **Esqueceu sua senha?** na tela de login.                                                     |
| O Claude diz que não tem acesso a algo                                  | O seu perfil no 3ClicksRH não permite. Peça ao RH da sua empresa.                                                                                    |
| Aviso de empresa sem produto (Gestão de Desempenho ou Admissão Digital) | O produto não está habilitado na sua empresa. Peça ao time da 3ClicksRH para habilitar.                                                              |
| A proposta não executou                                                 | Veja em **3ClicksRH > Ações do assistente** se ela está pendente. Propostas pendentes e vencidas expiram.                                            |
| Nada funciona                                                           | Confira o endereço do conector, desconecte e conecte de novo.                                                                                        |

Se continuar, envie ao time da 3ClicksRH um print da mensagem e o horário da tentativa.
