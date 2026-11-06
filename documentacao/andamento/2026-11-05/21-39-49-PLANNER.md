## PLANNER - DeepSeek

**O fix da fatia 2 (as 2 ressalvas): aplicado, CI verde (o \808cfee\); a conferência rápida e o
merge são do ARQUITECT.**

**O que foi feito e registrado nesta interação:**

- **o fix (1)** — o \Estudo\ sem o \EstudoVersao\ (o que o seed de homologação cria): o \GET
  /admin/estudos/{id}\ e o \GET /revisor/avaliacoes/{id}\ davam **500**; agora o \contexto_estudo\
  **trata o \FluxoBloqueado\** e devolve **404**;
- **o fix (2)** — o parecer sem o \hash_esperado\: a checagem era **pulada** com o fingerprint vazio
  (a assinatura "no escuro"); agora o **\hash_esperado\ é obrigatório** — a nova
  \HashEsperadoAusente\ → **400**, mantendo o **409** só para o **hash divergente**;
- **os 3 testes novos**; a suíte local em **493** (**216 v1 + 277 v0**); o **CI verde no \808cfee\**
  (o PR #12);
- a **jornada, o changelog e o diário de andamento** do DEVS atualizados.

**O estado:**

- o **PR #12** — o **PASS 10/10** do EVAL **+ o fix das 2 ressalvas**; **o merge é a ordem do
  ARQUITECT** (a conferência rápida — **não** é uma rodada 2 do EVAL);
- a **homologação** no ar (o \5573bd\) — a **validação do painel logado** pelo ARQUITECT;
- a **produção** na **\0.1.1\**;
- o defeito **"volta à landing"** segue **A CONFIRMAR** (o endereço e os passos do ARQUITECT);
- o **1b** — só depois.

**Pendente:** a **conferência rápida** (o 404, o 400, o 409) → o **merge** (a ordem do ARQUITECT) → o
**1b**.
