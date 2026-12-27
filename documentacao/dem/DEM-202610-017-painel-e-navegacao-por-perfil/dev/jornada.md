# Jornada — DEM-202610-017

## 2026-12-26 — Fix dos POSTs do Estudo sem versão (PR #13)

Despacho `dev/despacho-fix-post-sem-versao.md`. Executado pelo Auggie no papel de DEVS, por pedido
explícito do ARQUITECT (a mesma instância exerce o PLANNER). Branch nova
`feature/DEM-202610-017-fix-post-sem-versao`, a partir da `develop` `ded7c05`.

1. **Fix.** O tratamento que o `contexto_estudo` já fazia (`FluxoBloqueado` → 404) virou
   `versao_corrente_estudo` em `v1/views.py`, no padrão do `versao_corrente` das obras. O
   `contexto_estudo` e o `executar` dos dois routers passam a usá-lo.
2. **Teste.** `test_post_estudo_sem_versao_404`: as 5 ações, 404 exato e nada gravado. Falha nos 5
   casos no `ded7c05`. Os testes de 400, 409 e 303 não foram alterados.

Suíte local (contêiner Python 3.12): 277 v0 + 221 v1 = **498**. Commit GSI_EBD `da8ddef`.
[CI verde](https://github.com/egarabini/gsi_ebd/actions/runs/52042372990) no
[PR #13](https://github.com/egarabini/gsi_ebd/pull/13). Sem `subir.sh`, sem merge.

## 2026-11-05 — Fix das 2 ressalvas do EVAL (fatia 2, PR #12)

Despacho `dev/despacho-fatia2-fix.md`. No mesmo worktree `.worktrees/DEM-017-fatia2`, branch
`feature/DEM-202610-017-fatia2-estudo` (sem branch nova — as 2 ressalvas estao fora dos 10
criterios do EVAL; a decisao do ARQUITECT foi corrigir antes do merge, opcao a).

1. **Estudo sem `EstudoVersao` → 500.** O `v1/seed_homolog_estudo.py:91` cria o `Estudo` sem
   a versao inicial. `flow_estudo.versao_corrente()` levantava o `FluxoBloqueado`, que
   `contexto_estudo` (em `v1/views.py`) nao tratava — propagava sem handler ate o FastAPI,
   500. Fix: `contexto_estudo` agora captura o `FluxoBloqueado` e levanta
   `HTTPException(404, ...)`. Como o GET `/admin/estudos/{id}` e o GET
   `/revisor/avaliacoes/{id}` chamam a mesma funcao, os dois ficam cobertos com uma unica
   mudanca.
2. **Parecer sem `hash_esperado` → 303.** Em `flow_estudo._conferir_visto` (linha 178), o
   `if hash_esperado and atual != hash_esperado` pulava a checagem com o fingerprint vazio —
   o Revisor assinava sem provar que viu o snapshot (furo no ADR-020). Fix: `hash_esperado`
   passa a ser obrigatorio; vazio/ausente levanta a nova excecao `HashEsperadoAusente`
   (subclasse de `FluxoBloqueado`, em `erros_fluxo.py`). No router do Revisor
   (`revisor_avaliacoes.py`), essa excecao vira **400**, capturada **antes** do
   `except FluxoBloqueado` generico que continua respondendo **409** para o hash divergente
   — preserva a distincao pedida pelo despacho sem duplicar logica de negocio no router.
3. **Os 3 testes** em `v1/tests/test_estudos.py`: estudo sem versao → GET 400/404 (nao 500) e
   a lista continua 200; revisar sem hash → 400; revisar com hash **errado** → 409/400 (prova
   que a checagem **roda** — o teste da vacuidade).

Suite local: 216 v1 (213+3) + 277 v0 = **493**. Commit GSI_EBD `808cfee`.
[CI verde](https://github.com/egarabini/gsi_ebd/actions/runs/42137414660) no
[PR #12](https://github.com/egarabini/gsi_ebd/pull/12). Pendente: a conferencia rapida do
ARQUITECT (nao e rodada 2 do EVAL) e a ordem do merge. Sem `subir.sh`.

## 2026-10-24 — Homologação do painel (develop pós-merge, `b5573bd`)

Despacho `dev/despacho-deploy-homolog-painel.md`. Ato direto na VPS (DEPLOY), clone
`/home/didasko-deploy/homolog-v1`.

1. `git fetch origin` + `git switch --detach FETCH_HEAD` (sem remote-tracking de `develop` nesse
   clone — o fetch refspec é restrito a `feature/DEM-202610-005-marco1`; `FETCH_HEAD` após
   `git fetch origin develop` já apontava para o commit certo). HEAD antes: `0d86a25` (PR #10).
   HEAD depois: **`b5573bd`** (merge do PR #11) — confirmado com `git log --oneline -1`.
2. `bash deploy/subir.sh --v1`: `didasko_v1_app` e `didasko_v1_landing` recriados/buildados;
   `didasko_v1_postgres` só conferido (banco `didasko_v1` já com 7 usuários — seed **pulado**,
   dívida 15 intacta); Traefik **não** reiniciado.
3. Conferência HTTP anônima em `https://homolog.didasko.app.br`: `/` 200, `/homenagens` 200,
   `/login` 200, `/admin` 401, `/admin/obras` 401.
4. `StartedAt` (`docker inspect`): `didasko_v1_app` 2026-10-24T15:30:40Z; `didasko_v1_landing`
   2026-10-24T15:30:45Z; `didasko_v1_postgres` 2026-10-20T21:42:39Z (intocado);
   `didasko_traefik` 2026-10-18T17:27:43Z (intocado). Produção confirmada intocada:
   `didasko_app`/`didasko_landing` em 2026-10-23T23:40 (deploy anterior, sem relação com este
   ato), `didasko_postgres` desde 2026-10-18.

Sem seed, sem Traefik, sem produção — conforme o despacho. Pendente: validação do painel
logado (Admin/Revisor) pelo ARQUITECT, na janela anônima.

## 2026-10-24 — Fatia 2: criação do Estudo e avaliações

Despacho `dev/despacho-fatia2-estudo.md`. Branch nova a partir da `develop` `b5573bd`. Worktree
`.worktrees/DEM-017-fatia2`. **Não reusa o PR #11.**

1. **Criação.** Admin cria o Estudo (obra aplicada em capítulos) em `/admin/estudos/nova`.
   `Estudo` + `EstudoCapitulo` + `EstudoVersao` N=1 em `em_revisao`.
2. **Avaliações/liberações (ADR-020).** Fila em `/revisor/avaliacoes`; parecer `revisar`/`recusar`;
   liberação só com assinatura do Revisor **e** ato do Admin. A N liberada fica no snapshot;
   `alterar` cria a N+1. Hash LF+NFC.
3. **Fake.** GET `/admin` lista "Aluno Fake A/B" com `Progress` e `UserResponse`.

Rotas novas na matriz, sem teste vacuoso. Suíte: 213 v1 + 277 v0.
[CI verde](https://github.com/egarabini/gsi_ebd/actions/runs/40106321822) no [PR #12](https://github.com/egarabini/gsi_ebd/pull/12).
EVAL cego (máximo de 2) fica com o ARQUITECT. Sem `subir.sh`, sem merge.

## 2026-10-24 — Fix das 4 ressalvas do EVAL (PR #11)

Despacho `dev/despacho-fatia1-fix.md`. As 4 ressalvas no mesmo commit, no #11, **antes** do merge.
Não é nova rodada do EVAL — conferência rápida do ARQUITECT.

1. **Casas por versão.** `HOME_DO_PAPEL` da v0 volta exatamente ao que era (REVISOR → `/admin`).
   A v1 ganha `HOME_DO_PAPEL_V1` (REVISOR → `/revisor`); o `destino()` da v1 consulta esse mapa,
   não o `AuthService.redirect_for_role`. As chaves `rota:/admin` e `rota:/revisor` continuam
   compartilhadas. O `guarda_rota` da v0 deixa o papel entrar na própria casa, para o REVISOR
   não cair em 404 nem em loop. O teste `revisor entra: 9.2a` foi revertido. A invariante da
   casa vale para cada mapa (`test_invariante_casa_do_papel` na v0; `test_rf02_invariante_casa_v1`
   na v1).

2–3. **Cobertura e VinculoObra.** O painel do Admin renderiza `bloco.obras`. A fixture libera a
   obra (`versao_liberada_id` + `aberta`), cria `VinculoObra`, um assignment `completed=True` e o
   fluxo do Revisor passa por `recusar` antes de reenviar/revisar/liberar.

4. **Alterar senha e Sair.** `ITENS_MENU` ganha Alterar senha com a chave `_TODOS`
   `rota:/perfil/alterar-senha`. O Sair permanece no `base.html` para qualquer autenticado. O
   restante do menu dos demais papéis fica na fatia 3.

Suíte: 172 v1 + 277 v0. [CI verde](https://github.com/egarabini/gsi_ebd/actions/runs/40100843953) (`testes (pytest)`). Sem `subir.sh`, sem merge.

## 2026-10-24 — Painéis só leitura e menu derivado

Despacho `dev/despacho-fatia1-painel.md` (já na develop, `e7afc82`). Worktree isolado
`.worktrees/DEM-017-painel`, branch `feature/DEM-202610-017-fatia1-painel` a partir de
`origin/develop` (`0d86a25`, merge do PR #10). Não reusa o PR #5 nem o worktree da fatia 2
de obras.

A matriz da v0 tinha `/admin` = ADMIN+REVISOR (decisão 9.2a da DEM-002, porque a casa do
Revisor era `/admin`). A fatia pede `/admin` = ADMIN e `/revisor` = REVISOR como chaves
únicas. A casa do Revisor passou a `/revisor` para a invariante da casa continuar válida
(sem loop). A v0 Reflex não ganha página em `/revisor`; o despacho exclui o roteamento de
produção (Traefik/compose), não o ajuste das chaves da fonte única.

Implementado: consultas agregadas (`v1/paineis.py`) sem N+1 por linha; routers GET-only;
templates `admin/painel.html` e `revisor/painel.html`; `base.html` itera `menu`;
`views.render` preenche `itens_do_menu(papel)`. Estudos/Alunos no menu são âncoras
`/admin#estudos` e `/admin#alunos` (a criação é a fatia 2). Catálogo e Trocar senha saíram
do nav para o menu bater com a lista do despacho.

Testes em `v1/tests/test_paineis.py` (plano §5): painel 200+dados; fila/histórico; 10
células com permitido e negado; vacuidade nas 4; menu ADMIN/REVISOR/anônimo; menu deriva
da matriz; POST 405/403. Inventário RF-02 e destino RF-01 atualizados: login do ADMIN vai
a `/admin`, o do REVISOR a `/revisor`; Coordenador ainda cai na raiz (casa ainda não
existe na v1).

Suíte local: 166 v1 + 274 v0. [PR #11](https://github.com/egarabini/gsi_ebd/pull/11).
[CI verde](https://github.com/egarabini/gsi_ebd/actions/runs/40097452147) (`testes (pytest)`).
Sem `subir.sh`, sem EVAL (quem dispara é o Architect), sem merge.
