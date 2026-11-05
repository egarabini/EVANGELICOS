## PLANNER - DeepSeek

**A opção (a) escolhida: o fix das 2 ressalvas do EVAL antes do merge do #12.**

**A decisão do ARQUITECT:** corrigir as 2 ressalvas **antes** de mesclar o #12 (a opção a).

**O que foi feito e registrado:**

- o **despacho do fix** (\dev/despacho-fatia2-fix.md\) com os 2 fixes e **o prompt**:
  1. **o \Estudo\ sem o \EstudoVersao\** (o que o \seed_homolog_estudo.py:91\ cria) → o
     \GET /admin/estudos/{id}\ dá **500** (o \FluxoBloqueado\ sem handler) → **o fix**: o handler →
     **400/404** com a mensagem; a lista não quebra o link;
  2. **o parecer sem o \hash_esperado\** → **303** (o \low_estudo.py:178\ pula a checagem com o
     fingerprint vazio) → **o fix**: o \hash_esperado\ **obrigatório** (400 se vazio/ausente).
- **o teste**: o (1) o estudo sem a versão → 400/404; o (2) o revisar sem o hash → 400; o (3) o
  revisar com o hash **errado** → 409/400 (**a não-vacuidade**).

**O estado:**

- o **PR #12** — o **PASS 10/10** do EVAL; **o merge aguarda o fix** (a opção a);
- a **homologação** no ar (o \5573bd\) — a **validação do painel logado** pelo ARQUITECT;
- a **produção** na **\0.1.1\**;
- o defeito **"volta à landing"** segue **A CONFIRMAR** (o endereço e os passos do ARQUITECT);
- o **1b** — só depois.

**Pendente:** o **DEVS** do fix → o **CI** → a **conferência rápida** → o **merge** (a ordem do
ARQUITECT) → o **1b**.
