---
name: "migrar-dialogo-para-procedimento-ai-agents-zendesk"
description: "Migra um caso de uso de diálogo (fluxo de nós) do Zendesk AI Agents Advanced para procedimento generativo: análise, plano enxuto, construção, testes no widget e correções."
---

# Migração de caso de uso: Diálogo → Procedimento (Zendesk AI Agents Advanced)

Objetivo: recriar um caso de uso do tipo diálogo como procedimento generativo, com o mesmo resultado de negócio (dados e tags no ticket, escalonamentos, validações), conversa mais natural e manutenção mais simples. Responder ao usuário em português do Brasil.

## 0. Insumos e regras antes de começar

Confirmar (via AskUserQuestion se faltar):
- Bot e caso de uso de origem (nome do diálogo / reply id) e o caso de uso de destino (pode já existir um procedimento antigo → usar "Recomeçar").
- Acesso ao painel do AI Agents Advanced e ao Zendesk Support como admin (normalmente PRODUÇÃO — cuidado: nada de alterar config compartilhada sem autorização). O painel pode estar em dois endereços, conforme a versão da conta:
  - Versões mais recentes: `https://<subdominio>.zendesk.com/ai-agents/dashboard/...`
  - Versões anteriores: `https://dashboard.us.ultimate.ai/...` (ou outra região)
  Identifique qual a conta usa pela URL da aba aberta. Os caminhos de API citados abaixo são relativos à origem do painel; se a conta usar o endereço novo, confirme o prefixo real das chamadas observando as requisições de rede da própria página (read_network_requests) antes de chamá-las.
- Escopo de canais (ex.: só Web Widget agora, WhatsApp depois).
- URL do preview do Web Widget para testes e dados de teste (CPFs/clientes para cada caminho: vários produtos, um produto, sem cadastro/sem produto).
- Regras para tickets de teste (padrão recomendado: NÃO resolver; mover para um grupo de TI com nota interna "TESTE - … pode desconsiderar"; se o ticket ainda estiver com o agente de IA, clicar "Assuma o controle" antes de mudar o grupo).
- Para alterar integrações, ações ou modelos compartilhados com outros fluxos, pedir autorização explícita, dizendo quem mais usa.

## 1. Extrair e entender o diálogo (sem adivinhar)

No painel do AI Agents (mesma origem, via javascript no tab logado; caminhos relativos à origem do painel):
- `GET /api/replies?botId=<bot>&limit=5000&nodesOnlyFromReplyId=<replyId>` → nós do diálogo (type, textData, actionIds, answerOptions, integrationData, conditionData, carouselData, formData, saveAnswerToSession). Salvar em arquivo (nodes.json) e montar o grafo.
- `POST /api/action/read-list` {botId} → resposta `{actions:[...]}` (task, inputs key/values/saveAs).
- `POST /api/integration/read-list` {botId} e `POST /api/integration/read-by-id` {id, botId} → apiParams, URL/método, answerScenarios e variableMappings (JSONata).
- `GET /api/template/index` → modelos (Inserido vs Padrão).
- `GET /api/replies/read?limit=5000&botId=` → para descobrir quais outros fluxos usam uma integração/ação/variável (buscar pelo id no JSON).
- Logs de conversa: `POST /api/conversation-log/read-by-conversation-id` {botId, conversationId} → mostra variáveis (valores reais), ações executadas, ordem e horário. É a melhor fonte para depurar.

No Zendesk Support (API com sessão do agente): ticket_fields, ticket_forms, groups, triggers, tickets e audits. Mapear para cada dado: variável do bot → ação → campo/tag do ticket.

Produzir um inventário: passos do fluxo, perguntas, botões, variáveis, integrações (entradas/saídas), ações (o que gravam), condições, escalonamentos, mensagens literais e todos os finais (BSAT, transferência, menu).

## 2. Plano enxuto (aprovar antes de construir)

Princípio: conversa natural por padrão; modelo Inserido só quando o procedimento não consegue fazer sozinho.
- Botões de sim/não, confirmação, escolha simples → conversa natural ("aceite respostas livres: sim, pode ser, quero, não, agora não").
- Listas de opções curtas → lista numerada em texto; aceitar número ou texto.
- Carrossel dinâmico, seleção visual com ação por item → modelo Inserido (ex.: "M01 · Seleção de produto · Web": mensagem curta + carrossel dinâmico + botão com ações + fallback curto).
- Envio por API de canal (lista do WhatsApp via SunCo) → integração chamada no passo.
- Escalonamentos/encerramentos existentes → "Link para" o modelo Padrão já existente.

O plano (doc com diagrama) traz: passos numerados, o que cada um executa, o que salva, ramificações de erro (Failure, sem dados, tentativas máximas), lista de modelos (idealmente 1), ações novas necessárias e riscos. Atualizar o plano quando o usuário simplificar.

## 3. Construir o procedimento

Estrutura do texto (um passo numerado por etapa; mensagens exatas entre aspas):
1. Detectar canal (ação que obtém integrationId) – comparar com o id exato do Web Widget; qualquer outro = WhatsApp.
2. Abertura e consentimento.
3. Identificação (documento) → integração de cadastro com tratamento Success/No user (máx. 2 tentativas)/Failure.
4. Consulta de itens → 0 itens / 1 item (confirmar em texto) / vários (Web: modelo inserido; WhatsApp: lista).
5. Consulta do item selecionado → validações (duplicidade) → bloqueio com mensagem e número do ticket.
6. Coleta livre (ex.: defeito) + classificação em códigos oficiais (lista completa com rótulo=código; nunca mostrar código ao cliente; se vago, lista numerada).
7. Anexos obrigatórios um por um ("Envie a foto N de 4, por favor."), contar só imagens, limite de recusas → escalonar.
8. Confirmação de contato com dados mascarados; mensagens exatas para pedir dado novo.
9. Registro (ações) → mensagem final → Link para o modelo de escalonamento que transfere (os dados só chegam ao ticket na transferência).
REGRAS GERAIS: breve (1–2 frases), sem explicar para que serve o dado, sem antecipar passos, sem oferecer humano a cada mensagem; pedido de humano a qualquer momento → escalonamento; nunca mostrar CPF/e-mail/telefone completos nem códigos internos; nunca inventar dados.

No editor:
- Inserir referências (ações, integrações, modelos, casos de uso) digitando "/" ou "+" e escolhendo no submenu (Ações configuradas, Integrações de API, Casos de uso e modelos). Texto puro com o nome NÃO vira referência.
- "Gerar" / "Atualizar procedimento" e depois revisar o fluxo gerado (blocos Coletar parâmetro, Verificar condição, Executar ação/integração/modelo, Link para) e "Publicar procedimento".
- Ajustes posteriores: escrever no chat do procedimento o que mudar e o MOTIVO; cada atualização regenera tudo → retestar o caminho principal.

## 4. Ações e integrações – regras aprendidas

- Campos de ticket via SunCo `updateConversation`: a chave é só o ID do campo (ex.: `<ID_DO_CAMPO>`), SEM o prefixo `zen:ticket_field:`. Revisar ações antigas que ainda usam o prefixo (ex.: assunto).
- Campo dropdown (tagger) é preenchido gravando o valor/tag da opção; usar os valores oficiais do campo (buscar em ticket_fields).
- Metadados da conversa só são aplicados ao ticket na TRANSFERÊNCIA (handoff). Se o final do fluxo não escala, nada aparece no ticket → garantir que o modelo final transfere em todos os ramos (inclusive fallback).
- CONDIÇÃO DE CORRIDA: ações que rodam no mesmo turno gravam metadados ao mesmo tempo e uma apaga a outra (aconteceu com tags). Use UMA ação `addConversationTags` com todas as tags e execute-a SOZINHA, num turno sem outras ações (ex.: logo após receber as fotos). Nunca várias ações de tag juntas.
- Variável indefinida em ação/URL vira falha silenciosa: conferir no log se a variável existe (ex.: URL usava `{{cpf}}` mas o parâmetro de entrada era outro). Preferir alinhar o parâmetro de entrada ao nome já usado no bot quando a variável é usada em vários lugares.
- Dado confirmado também precisa ser gravado (ex.: telefone confirmado → ação que grava o telefone do cadastro; telefone novo → ação do novo; exatamente uma roda).
- Texto livre para campos de "problema relatado": salvar palavras; se o cliente responder só o número da opção, salvar o rótulo.
- Mapeamentos JSONata: validar localmente (npm jsonata) com payload real antes de salvar; tratar tipos (string/null) e defaults. Mapear para o valor que será mostrado (ex.: retornar o id do ticket, não boolean).
- Criar ação via API: `POST /api/action/create` {botId, name, task, target:"sunshine", sanitize:false, inputs:[{key, values}]}. Atualizar integração: `POST /api/integration/update` com o corpo do read-by-id trocando `_id`→`id`, incluindo botId e SEM o campo `organizations` (senão 403). Sempre ler de volta e conferir URL/autenticação intactas.
- Nomear tudo que for novo com um prefixo do caso de uso (ex.: "[ABC] …") para facilitar manutenção.

## 5. Testes no Web Widget (automação)

- Resetar sessão: `localStorage.clear(); sessionStorage.clear(); location.reload()` e clicar no lançador.
- O widget está num iframe de mesma origem ("Janela de mensagens"/"Messaging window"): enviar texto setando o value do textarea pelo setter nativo + evento input + keydown Enter. Aguardar a resposta antes da próxima mensagem (mensagem enviada antes do bot pronto se perde).
- Botões/carrossel: clicar no `button` pelo texto (ex.: "Selecionar pedido").
- Imagens: gerar PNG em canvas, colocar via DataTransfer no `input[type=file]` do iframe, disparar change e clicar em "Enviar mensagem". Não arrastar arquivo.
- Bateria mínima: cada caminho (vários itens, um item, sem cadastro, sem itens, duplicidade, pedido de humano, recusa de fotos, troca de contato, descrição vaga, resposta por número).
- Após cada ticket: conferir via API campos, tags e grupo; comparar com um ticket antigo do fluxo de diálogo; usar audits para saber QUANDO/por quem cada campo/tag foi gravado e o log de conversa para ver variáveis e ordem das ações. Depois mover o ticket para o grupo de teste com nota interna.

## 6. Dicas de automação do painel

- Saída do javascript_tool é curta e filtrada: escrever resultados num `<pre>` no DOM e ler com get_page_text, ou mascarar dados pessoais/URLs antes de retornar; para fetch demorado, usar `.then()` e ler depois.
- Slate do procedimento: ctrl/cmd+A falha → selecionar via Range em JS + Backspace; no menu "/" Enter insere quebra → clicar no item (ou disparar mousedown/mouseup/click no li).
- O botão "Atualizar procedimento" às vezes precisa de um segundo clique; a geração leva 30–60 s.
- Preferir refs/find e painel lateral a cliques no canvas (zoom muda as coordenadas).
- Rotas (após a base do painel, em qualquer dos dois endereços): caso de uso em `.../bot/<bot>/intents/<intentId>/general` e editor em `.../intents/<intentId>/procedure`. Se a rota mudar, navegar pelo menu Conteúdo → Casos de uso e pesquisar o nome.

## 7. Entrega e avaliação

Ao final, reportar de forma curta: o que funciona (por caminho), o que foi corrigido (causa → correção), pendências (canais não testados, ações herdadas com prefixo antigo, tags que vêm de fora do procedimento, ativação do caso de uso e desativação do diálogo, promoção do bot HML para produção com IDs diferentes) e recomendação de piloto com monitoramento dos logs. Atualizar o doc do plano com a implementação final, se o usuário quiser.
