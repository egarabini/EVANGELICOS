# Changelog — DEM-202610-017

## 2026-12-26 — fix dos POSTs do Estudo sem versão (PR #13)

- Os 5 POSTs (`liberar`, `alterar`, `reenviar`, `revisar`, `recusar`) num Estudo sem `EstudoVersao`
  → **404** (era 500). Commit `da8ddef`; suíte 277 v0 + 221 v1; CI verde no
  [PR #13](https://github.com/egarabini/gsi_ebd/pull/13). Mesclado por ordem do ARQUITECT: `b453f29`; CI da
  `develop` (`52042653491`) verde.

## 2026-12-26 — merge da fatia 2 (PR #12)

- PR #12 mesclado na `develop` por ordem do ARQUITECT: merge commit `ded7c05`, head conferido
  `808cfee`. [CI da develop](https://github.com/egarabini/gsi_ebd/actions/runs/52041588982) verde.
- Despachados: a homologação (`despacho-deploy-homolog-fatia2.md`) e o fix dos 5 POSTs do Estudo sem
  versão (`despacho-fix-post-sem-versao.md`).

## 2026-11-05 — fix das 2 ressalvas do EVAL (fatia 2)

- Estudo sem `EstudoVersao` (o `seed_homolog_estudo.py:91`): `contexto_estudo` trata o
  `FluxoBloqueado` de `versao_corrente` → **404** (era 500). Cobre o GET do Admin e do Revisor.
- Parecer sem `hash_esperado`: `flow_estudo._conferir_visto` não pula mais a checagem com o
  fingerprint vazio; nova excecao `HashEsperadoAusente` → **400** no router do Revisor
  (distinto do **409** do hash divergente).
- No mesmo branch/PR #12, **antes** do merge — mesmo padrão do fix da fatia 1.
- Commit GSI_EBD `808cfee`. Suíte: **216** v1 + **277** v0 (3 testes novos em
  `test_estudos.py`). [CI verde](https://github.com/egarabini/gsi_ebd/actions/runs/42137414660)
  no [PR #12](https://github.com/egarabini/gsi_ebd/pull/12). Conferência rápida do ARQUITECT
  (não é nova rodada do EVAL — as 2 ressalvas estão fora dos 10 critérios). Sem `subir.sh`, sem
  merge.

## 2026-10-24 — fatia 2 (criação do Estudo)

- Branch **nova** `feature/DEM-202610-017-fatia2-estudo` a partir da `develop` `b5573bd` (merge do PR #11). Worktree `.worktrees/DEM-017-fatia2`. **Não reusa o #11.**
- Criação: `/admin/estudos` + `/admin/estudos/nova` (ADMIN). Avaliações: `/revisor/avaliacoes` (REVISOR). ADR-020: assinatura + liberação; N imutável; hash LF+NFC.
- Commit GSI_EBD `3e0e48f`. [PR #12](https://github.com/egarabini/gsi_ebd/pull/12). [CI `pull_request` 40106321822](https://github.com/egarabini/gsi_ebd/actions/runs/40106321822) verde. Suíte: **213** v1 + **277** v0. EVAL cego pendente. Sem `subir.sh`, sem merge.

## 2026-10-24 — fix das 4 ressalvas do EVAL

- Casas por versão: `HOME_DO_PAPEL` da v0 (REVISOR → `/admin`); `HOME_DO_PAPEL_V1` (REVISOR → `/revisor`). Chaves de `PERMISSOES` inalteradas.
- Teste da v0 `revisor entra: 9.2a` revertido. `VinculoObra` renderizado. Cobertura: obra disponível, `completed=True`, `recusada`. Alterar senha + Sair no menu de todos os papéis.
- Commit GSI_EBD `a18fcb1`. Suíte: **172** v1 + **277** v0. [CI `pull_request` 40100843953](https://github.com/egarabini/gsi_ebd/actions/runs/40100843953) verde. Conferência rápida do ARQUITECT (não é nova rodada do EVAL). Sem merge.

## 2026-10-24

- Branch **nova** `feature/DEM-202610-017-fatia1-painel` a partir da `develop` `0d86a25` (merge do PR #10). Worktree `.worktrees/DEM-017-painel`.
- `rota:/admin` = ADMIN; `rota:/revisor` = REVISOR; `HOME_DO_PAPEL[REVISOR] = /revisor`. Menu derivado (`ITENS_MENU` / `itens_do_menu`) no `rbac.py`; `base.html` só renderiza o que o papel pode.
- GET `/admin` e GET `/revisor` só leitura (consultas agregadas em `v1/paineis.py`). POST → 405/403.
- Commit GSI_EBD `9efe747`. Suíte local: **166** v1 + **274** v0. [CI `pull_request` 40097452147](https://github.com/egarabini/gsi_ebd/actions/runs/40097452147) verde no [PR #11](https://github.com/egarabini/gsi_ebd/pull/11). EVAL cego pendente (máximo de 2 rodadas, ADR-018). Sem `subir.sh`, sem merge.
