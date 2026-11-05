# Despacho ao DEVS — o fix da fatia 2 (as 2 ressalvas do EVAL)

> **O quê / o porquê / o DoD / o risco.** As 2 ressalvas **fora da régua** do EVAL da fatia 2 — **as
> duas são defeitos reais** e a **decisão do ARQUITECT é corrigir antes do merge** (a opção a).

## 1. O quê — a ressalva (1): o `Estudo` sem o `EstudoVersao` → 500

**O defeito**: o `Estudo` pré-existente **sem o `EstudoVersao`** — **é o que o
`v1/seed_homolog_estudo.py:91` cria** — e o `GET /admin/estudos/{id}` → **500**: o
`flow_estudo.versao_corrente()` levanta o `FluxoBloqueado` (**não** o `HTTPException`) e o
`contexto_estudo` **não trata**. **A lista mostra o estudo e o link quebra.**

**O fix**: o **handler do `FluxoBloqueado`** no `contexto_estudo` (ou no router) → **400/404** com a
mensagem clara (o "estudo sem versão — crie a versão inicial" ou o "estudo inválido"); **o link da
lista não quebra**.

## 2. O quê — a ressalva (2): o parecer sem o `hash_esperado` → 303

**O defeito**: o `flow_estudo.py:178` — o `if hash_esperado and atual != hash_esperado` — com o
**fingerprint vazio**, a checagem **é pulada** e a **assinatura é aceita**: o Revisor **assina sem
provar que viu aquele snapshot**.

**O fix**: o **`hash_esperado` OBRIGATÓRIO** — o **400** se **vazio/ausente** (o revisor assina **com**
o fingerprint da página que viu).

## 3. O porquê

- **(1)** é **o seed que a fatia 1 deixou na homologação** (a dívida 15): o `Estudo` **sem a versão**
  aparece na **lista do Admin** e **o link quebra** — é a **primeira coisa** que o Admin vê;
- **(2)** é **um furo no ADR-020**: a assinatura do Revisor **sem o `hash_visto`** — a garantia de
  que ele **viu o snapshot** que assinou **não existe**. **A assinatura sem o fingerprint é uma
  assinatura no escuro.**

## 4. O teste (o `test_estudos.py`)

| # | O teste | A prova |
|---|---|---|
| 1 | **O estudo sem a versão** | o `GET /admin/estudos/{id}` → **400/404** (não o 500); a lista → **200** (o link não quebra o render) |
| 2 | **O parecer sem o hash** | o `POST .../revisar` sem o `hash_esperado` → **400** (não o 303) |
| 3 | **O parecer com o hash errado** | o `POST .../revisar` com o `hash_esperado` divergente → **409/400** (a checagem **roda**) |

**O ponto do teste 3**: a checagem **não pode ser vacuosa** — ela tem de **falhar** com o hash
errado. **Sem o teste 3, o fix do (2) não prova nada.**

## 5. O DoD

- os **3 testes** (o (1), o (2) e o (3) da vacuidade);
- o **CI verde**;
- **a conferência rápida do ARQUITECT** (não é uma rodada 2 do EVAL — as 2 ressalvas estão **fora
  dos 10 critérios**).

## 6. O risco

| O risco | A mitigação |
|---|---|
| o (2) fixado só no front (o campo obrigatório no HTML) | o teste 2 **por HTTP** (sem o campo → 400) |
| o (1) virar um 500 diferente | o teste 1 **o código exato** (400/404) |
| a checagem do hash **vacuosa** | o teste 3 (o hash errado → falha) |

## 7. O prompt para o DEVS

```text
O fix da fatia 2 da DEM-202610-017 (as 2 ressalvas do EVAL; o PR #12).

1. O ESTUDO SEM O ESTUDOVERSAO (o seed_homolog_estudo.py:91): o GET /admin/estudos/{id} -> 500 porque
   o versao_corrente levanta o FluxoBloqueado (nao o HTTPException) e o contexto_estudo nao trata.
   O FIX: o handler do FluxoBloqueado -> o 400/404 com a mensagem clara; a lista nao quebra o link.
2. O PARECER SEM O HASH_ESPERADO: o flow_estudo.py:178 (o "if hash_esperado and ...") pula a checagem
   com o fingerprint vazio -> o 303. O FIX: o hash_esperado OBRIGATORIO (o 400 se vazio/ausente).

O TESTE (o test_estudos.py):
- o estudo sem a versao -> o GET /admin/estudos/{id} -> 400/404 (nao o 500); a lista -> 200;
- o revisar sem o hash -> o 400;
- o revisar com o hash ERRADO -> o 409/400 (a checagem roda; o teste 3 e o da vacuidade).

O CI verde; a conferencia rapida do ARQUITECT (nao e uma rodada 2 do EVAL).
NAO: alterar o resto da fatia 2; o banco da v0; o roteamento; o subir.sh.
```
