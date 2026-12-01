# SPX OnHold — Dia da rota para Service Point (SP)

**Data do registro:** 01/12/2026. **Repositório:** `RAlDE/spx-onhold`. **Mudança prevista/publicada:** v0.3.31, apenas no cálculo do campo visual `Dia da rota`. Referência estável anterior: v0.3.30 (usuário validou a expansão de `Em rota` quando `Ocorrências = 0`). **O SPX-DV não faz parte desta mudança.**

## Solicitação e evidências do operador

O operador relatou BRs cujo `Dia da rota` aparecia como `não localizado` apesar de terem saído para entrega em **Service Point (SP)**. Duas capturas da linha do tempo do rastreio foram apresentadas:

**Exemplo SP — 21/11/2026**
- 20/11, 21:50:30 — `LMHub_Atribuído`, processamento na Assignment Task.
- 21/11, 06:02:20 — `LMHub_Atribuído`, pedido adicionado à Assignment Task.
- **21/11, 06:02:57 — `Transportado para SP`**, mensagem: **`Pacote coletado pelo transportador`**.
- 21/11, 08:25:08 — `Em Espera`, mensagem `Pedido em espera: [Comércio Fechado]`.
- Regra desejada: **`Dia da rota: sábado 06:02:57`** — não usar o horário de atribuição ou a ocorrência posterior.

**Exemplo normal — 01/12/2026**
- 01/12, 00:29:06 — `LMHub_Atribuído`, processamento em Assignment Task.
- 01/12, 05:18:37 — `LMHub_Atribuído`, pedido adicionado.
- **01/12, 05:19:01 — `Em entrega`**, mensagem `Pedido em processo de entrega`.
- 01/12, 09:53:57 — `Em Espera`, cliente ausente.
- Regra preservada: **`Dia da rota: terça-feira 05:19:01`**.

**Importante:** as capturas revelam os rótulos e mensagens visuais, **não** o código numérico interno do evento Service Point em `tracking_info`. **Não inventar código** nem assumir que o status da API seja `137` ou qualquer outro. Os números desconhecidos usados nos testes são apenas dados simulados.

## Diagnóstico do código anterior

Em v0.3.30, `realRouteWeekday(tracking)` selecionava o evento de saída em rota mais recente por `timestamp`, usando `nodeRepresentsDelivering()`, que reconhecia somente:
- `Delivering` (nome literal) / status `2`;
- `Return_LMHub_Returning` / status `124`.

O rótulo `Transportado para SP` e a mensagem `Pacote coletado pelo transportador` não eram reconhecidos como marco do dia da rota. Logo o campo podia ficar `não localizado`, mesmo havendo uma saída legítima para Service Point.

## Implementação restrita — v0.3.31

- Foi criada a função `nodeRepresentsServicePointRoute(node)`, invocada **somente** por `nodeRepresentsDelivering(node)` durante `realRouteWeekday(tracking)`.
- Reconhece exatamente o rótulo de estado `Transportado para SP` em campos textuais típicos do rastreio (status/name/title), com normalização de acentos, hífens e sublinhados.
- Aceita as variantes inglesas textuais `Transported to SP` e `Transported to service point` como compatibilidade defensiva, **sem alegar que tenham sido vistas na API real**.
- Se o JSON apresentar apenas código numérico desconhecido e `message`, utiliza **somente a mensagem exata observada** `Pacote coletado pelo transportador`, sem aceitar qualquer texto genérico sobre coleta.
- Guardas explícitas impedem que códigos conhecidos `4`, `5`, `119`, `120`, `125` e `126` sejam classificados como saída SP pela mensagem genérica.
- `realRouteWeekday` mantém seleção do evento de saída **mais recente**, com horário válido, no fuso `America/Sao_Paulo`, e o formato antigo `Dia da rota: <dia-da-semana> HH:mm:ss`.
- **Não altera** `trackingNodeCategory`, `classifyCurrentAssignmentOrder`, `scanAssignmentStatuses`, contagens, `Em rota`, `Ocorrências`, lista expansível, motoristas, ATs, cookies, permissões ou telas. A regra Service Point aqui é **para Dia da rota**, conforme pedido do usuário.

## Testes / validação

**21/21 testes locais passaram**, executados contra as funções reais injetadas a partir da cópia do módulo, incluindo:
1. Status textual SP, campos de nome do status, variante de rótulo em inglês e mensagem exata;
2. Mensagem observada com/sem ponto final; dia **21/11 sábado 06:02:57**;
3. `Delivering 2` e `Return 124` mantidos;
4. Dois inícios de rota no mesmo histórico, usando o mais recente;
5. OnHold após SP não substitui horário de início de rota;
6. Eventos de atribuição, espera ou devolução concluída não contam como saída;
7. Mensagem de coleta genérica ou parcial não é suficiente; sem timestamp válido, nenhuma data é inventada.

**Limite:** os testes usam fixtures reproduzindo os eventos vistos nas capturas; a forma exata dos campos/status do JSON para este BR não foi coletada. **Validação em SPX real pendente.** Se o campo continuar `não localizado`, coletar apenas um recorte sanitizado de `tracking_info` do evento (id/status/timestamp/message/status_name/event_name), sem cookies, tokens ou cabeçalhos de autenticação.

## Continuidade

- Conferir `PROJECT_CONTEXT.md`, catálogo e módulo no GitHub antes de alterar.
- Confirmar na tela da extensão se o BR do Service Point passa a mostrar **`Dia da rota: sábado 06:02:57`**.
- Depois registrar resultado real e eventual ajuste pontual; não regredir o status Return nem a funcionalidade validada v0.3.30.
- Handoff histórico de Return/idioma e AT: [HANDOFF_2026-11-18_PESQUISA_ONHOLD_STATUS_RETURN_IDIOMA.md](HANDOFF_2026-11-18_PESQUISA_ONHOLD_STATUS_RETURN_IDIOMA.md).
