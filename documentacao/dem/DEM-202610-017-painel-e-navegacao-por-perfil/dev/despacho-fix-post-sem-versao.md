# Despacho ao DEVS — os POSTs do Estudo sem versão (500 → 404)

```
PARA: DEVS
DEM:  DEM-202610-017
GATE: spec — nível 1 da ADR-018 (correção pequena): CI verde, sem EVAL, sem aguardar "segue"
```

## 1. O quê

Num `Estudo` **sem `EstudoVersao`**, os 5 POSTs dão **500**. Devem dar **404**, como o GET já dá.

| Rota | Ações |
|---|---|
| `/admin/estudos/{id}/…` | `liberar`, `alterar`, `reenviar` |
| `/revisor/avaliacoes/{id}/…` | `revisar`, `recusar` |

**A causa:** o `executar` dos dois routers chama `flow_estudo.versao_corrente` **fora do `try`**
(`v1/routers/admin_estudos.py:81` e `v1/routers/revisor_avaliacoes.py:44`, no `ded7c05`). O
`FluxoBloqueado` sobe sem tratamento.

## 2. O porquê

É a mesma causa da ressalva (1) do EVAL; o fix `808cfee` cobriu só os GETs. Impacto baixo: a página
dá 404 e não oferece o formulário, então só um POST direto e autenticado chega ao erro.

**Atenção:** mover a chamada para dentro do `try` **não resolve**. O `except` responderia pelo
`contexto_estudo`, e o `versao` ainda não existiria. O tratamento tem de ser o mesmo do GET.

## 3. O teste (`v1/tests/test_estudos.py`)

- os 5 POSTs num estudo sem versão → **404** exato, com CSRF válido e o papel certo;
- o teste **falha** no `ded7c05` (não é vacuoso);
- os testes atuais de 400, 409 e 303 continuam verdes **sem alteração**.

## 4. O DoD

- branch **nova** a partir da `develop` (`ded7c05`) e PR **novo** para a `develop`;
- suítes da v0 e da v1 verdes, CI verde;
- registro na `jornada.md`; conferência do PLANNER; merge por ordem do ARQUITECT.

## 5. O que NÃO fazer

O seed (`seed_homolog_estudo.py`), o fluxo das obras, os templates, a v0, o `subir.sh`.

**Ambiente:** os worktrees antigos (`C:/Projetos/EM_ESTUDO/…`) não existem mais nesta máquina, e o
checkout de `ESTUDOS_BIBLICOS/GSI_EBD` está na branch do PR #5. Criar um worktree novo.
