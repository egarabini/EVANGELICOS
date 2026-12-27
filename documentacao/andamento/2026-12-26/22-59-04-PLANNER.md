## PLANNER - Auggie

**Conferência rápida do fix da fatia 2 da DEM-017 (PR #12, `808cfee`): o fix está correto. O merge é
ordem do ARQUITECT.**

**Troca de instância:** por ordem do ARQUITECT, o papel de PLANNER passa a ser exercido pelo Auggie.

**Conferido** (contêiner Python 3.12 descartável; não é rodada 2 do EVAL):

- suíte no `808cfee`: **277 v0 + 216 v1 = 493**, tudo verde; o CI `42137414660` é do mesmo hash;
- ressalva (1): GET do estudo sem versão → **404** para Admin e Revisor; as duas listas → 200;
- ressalva (2), em `revisar` e `recusar`: hash ausente, vazio ou só com espaços → **400**; hash
  divergente → **409**; hash correto → **303**. Nos casos negados, nada é gravado;
- os testes das ressalvas (1) e (2) falham no código anterior (`3e0e48f`): não são vacuosos;
- o fluxo das **obras** (`flow.py`) não tem o furo do hash (leitura do código).

**Achado novo (fora do despacho do fix):** num estudo **sem versão**, os 5 POSTs ainda dão **500**
(`revisar`, `recusar`, `liberar`, `alterar`, `reenviar`): `versao_corrente` é chamado fora do `try`
em `v1/routers/admin_estudos.py:81` e `v1/routers/revisor_avaliacoes.py:44`. Impacto baixo: a página
do estudo dá 404, então a tela não oferece o formulário; só um POST direto e autenticado chega lá.

**Recomendação:** mesclar o PR #12 e corrigir o achado em um fix pequeno à parte.

**Pendente do ARQUITECT:** a ordem do merge; a decisão sobre o achado; a validação do painel logado;
o endereço e os passos do defeito "volta à landing".
