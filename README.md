# Zendesk AI Agents: migrar Diálogo para Procedimento (Skill para Claude)

**Skill open source para migrar casos de uso do tipo diálogo (fluxos de nós e botões) para procedimentos generativos no Zendesk AI Agents Advanced**, com análise do fluxo original, plano enxuto, construção no editor de procedimentos, testes automatizados no Web Widget e as correções mais comuns já documentadas.

> Em inglês: *A Claude Agent Skill to migrate Zendesk AI Agents Advanced dialogue-based use cases (flow builder / dialogue nodes) to generative procedures, with planning, build, Web Widget testing and known pitfalls.*

---

## Para que serve

O Zendesk AI Agents Advanced (antigo Ultimate) permite responder a um caso de uso com **diálogos** (fluxos rígidos de nós, botões e condições) ou com **procedimentos** (instruções em linguagem natural que o agente de IA generativo executa). Migrar de diálogo para procedimento costuma:

- reduzir dezenas de nós para poucos passos em texto, facilitando a manutenção;
- trocar botões de "sim/não" por **conversa natural**;
- manter o resultado de negócio: **campos e tags no ticket, integrações de API, validações e escalonamentos**.

Esta skill ensina o Claude (Claude Code, Cowork ou Agent SDK) a fazer essa migração de ponta a ponta, de forma repetível, em qualquer caso de uso.

## O que a skill cobre

1. **Levantamento do diálogo**: extração de nós, ações, integrações, modelos e variáveis pelas APIs internas do painel e pela API do Zendesk Support (ticket fields, formulários, grupos, audits).
2. **Plano enxuto**: conversa natural por padrão e **modelos do tipo Inserido** (embedded templates) só onde o procedimento não resolve sozinho, como **carrossel dinâmico** de produtos ou pedidos.
3. **Construção do procedimento**: estrutura de passos, mensagens exatas, regras gerais de estilo e inserção de referências com `/` no editor.
4. **Ações e integrações**: Sunshine Conversations (`updateConversation`, `addConversationTags`, `updateUser`), campos dropdown (tagger), JSONata nos mapeamentos de variáveis.
5. **Testes no Web Widget (messaging)**: envio de mensagens, cliques em carrossel e upload de imagens automatizados, com bateria mínima de caminhos.
6. **Verificação no ticket**: conferência de campos, tags e grupo via audits e log de conversa.
7. **Entrega**: relatório de funcionamento, pendências e recomendação de piloto.

## Problemas comuns que a skill já resolve

| Sintoma | Causa | Correção |
|---|---|---|
| Campos não aparecem no ticket | Metadados da conversa só são aplicados na **transferência** (handoff) | Garantir que o modelo final escala em todos os ramos |
| Tags somem ou só a última fica | **Condição de corrida**: ações no mesmo turno sobrescrevem metadados | Uma única ação `addConversationTags`, executada sozinha |
| Ação não grava o campo | Chave com prefixo antigo `zen:ticket_field:` | Usar apenas o ID do campo |
| Validação de duplicidade não bloqueia | Variável indefinida na URL da integração | Alinhar o parâmetro de entrada ao nome usado no bot |
| Campo de telefone vazio | Só o dado *novo* era gravado | Gravar também o dado *confirmado* |
| Agente mostra códigos internos ou número em vez do texto | Instrução ambígua no procedimento | Rótulos para o cliente, códigos só nas variáveis |

## Requisitos

- Conta Zendesk com **AI Agents Advanced** e acesso de administrador ao painel, que pode estar em `https://<subdominio>.zendesk.com/ai-agents/dashboard/` (versões recentes) ou em `dashboard.<região>.ultimate.ai` (versões anteriores).
- Acesso de administrador ao **Zendesk Support**.
- Claude com acesso ao navegador já logado (por exemplo, **Claude in Chrome**) para operar o painel e o preview do Web Widget.
- Preferencialmente, um **bot de homologação (HML)** para construir e testar antes de produção.

## Instalação

### Claude Code

```bash
git clone https://github.com/athossouza/zendesk-ai-agents-dialogo-para-procedimento.git
mkdir -p ~/.claude/skills
cp -r zendesk-ai-agents-dialogo-para-procedimento/skills/migrar-dialogo-para-procedimento-ai-agents-zendesk ~/.claude/skills/
```

### Claude (claude.ai / Cowork)

Baixe o arquivo `migrar-dialogo-para-procedimento-ai-agents-zendesk.zip` da [última release](https://github.com/athossouza/zendesk-ai-agents-dialogo-para-procedimento/releases/latest) e envie em **Configurações → Capacidades → Skills**.

## Como usar

Peça algo como:

> "Migre o caso de uso *Troca e Devolução* do bot *Atendimento HML*, que hoje é do tipo diálogo, para procedimento. Use modelo inserido só no carrossel de pedidos e teste no Web Widget com estes dados de teste: …"

A skill conduz as etapas: perguntas iniciais, inventário do diálogo, plano para aprovação, construção, testes, correções e relatório final.

## Estrutura do repositório

```
skills/
  migrar-dialogo-para-procedimento-ai-agents-zendesk/
    SKILL.md
README.md
LICENSE
```

## Perguntas frequentes

**O que é um procedimento no Zendesk AI Agents?**
É uma forma de responder a um caso de uso com instruções em linguagem natural. O agente de IA generativo segue os passos, coleta parâmetros, chama ações e integrações e decide o caminho conforme a conversa, sem um fluxo rígido de nós.

**Qual a diferença entre diálogo e procedimento?**
O diálogo é um fluxo determinístico de nós e botões, desenhado no flow builder. O procedimento é generativo: mais natural e mais fácil de manter, mas exige instruções claras e monitoramento dos logs.

**Quando usar um modelo Inserido (embedded template) dentro de um procedimento?**
Quando é preciso um elemento visual ou estruturado que o texto não resolve, como um carrossel dinâmico com ação por item. O resto pode ser conversa natural.

**Funciona com WhatsApp?**
Sim. A skill trata a detecção de canal e o envio de listas via Sunshine Conversations, mas recomenda validar cada canal separadamente.

**É oficial da Zendesk ou da Anthropic?**
Não. É um projeto independente da comunidade, baseado em uma migração real.

## Autor

**Athos Alves de Souza** — Arquiteto Técnico Zendesk AI e CX  
[consultor.cx](https://consultor.cx) · [LinkedIn](https://www.linkedin.com/in/athossouza) · [YouTube](https://www.youtube.com/@ATVEZATechnology)

Consultoria e mentoria em Zendesk: governança, automação e IA para reduzir custo operacional e aumentar retenção.

## Licença

[MIT](LICENSE)

---

*Palavras-chave: Zendesk AI Agents, Zendesk AI Agents Advanced, Ultimate.ai, procedimentos generativos, generative procedures, migração de diálogo para procedimento, dialogue to procedure migration, flow builder, casos de uso, use cases, modelos inseridos, embedded templates, carrossel, Sunshine Conversations, Web Widget, Zendesk messaging, Claude Skill, Agent Skills, Claude Code, automação de atendimento, chatbot Zendesk, IA no atendimento ao cliente, CX.*
