## PLANNER - DeepSeek

**A DEM-017 (o painel e a navegação por perfil na v1) — criada e em andamento.**

- **O intent**: a investigação mostrou que **a hierarquia coordenador/instrutor/aluno já existe no
  modelo** (`Ambiente`, `Equipe`/`EquipeInstrutor`, `Turma`/`TurmaMembro`, `VinculoObra.coordenador_id`,
  `StudyAssignment`, `Progress`); **faltam as telas**. As 4 fatias: (1) o Admin/o Revisor, só leitura;
  (2) a criação do Estudo; (3) os demais perfis; (4) a hierarquia nas telas.
- **A fatia 1 entregue no PR #11** (o commit `9efe747`; o CI `40097452147`): o painel do Admin e do
  Revisor (só leitura), o **menu derivado do `rbac.py`**, a matriz (o `/admin` = ADMIN; o `/revisor` =
  REVISOR) e os testes (**166 v1 + 274 v0**).
- **O EVAL cego**: **PASS nos 7 critérios**, com **1 ressalva que bloqueia o merge** — o `rbac`
  compartilhado (o `HOME_DO_PAPEL[REVISOR]` = `/revisor`) e a **v0 não tem o `/revisor`** → o **404**.
- **O fix despachado** (`e54b4be`): as **casas por versão** (a v0 congelada no `/admin`; a v1 no
  `/revisor`; o **teste da v0 revertido**), a cobertura do `test_painel_admin`, o `VinculoObra`
  (renderizar) e o **"Alterar senha"/"Sair" no menu de TODOS os papéis**.
- **A produção**: a **`v0.1.1`** (a landing) **no ar**; o **seed fail-closed** (o PR #10, o `0d86a25`)
  mergeado; as obras na homologação (o **seed dos fake não rodado** — a dívida 15).
- **Pendente**: o fix da fatia 1 (o DEVS) → o CI → a **conferência rápida do ARQUITECT** → a **ordem
  do merge**; o defeito **"volta à landing"** segue **A CONFIRMAR** (o endereço e os passos do
  ARQUITECT); o **1b** depois; as **fatias 2–4** da DEM-017.