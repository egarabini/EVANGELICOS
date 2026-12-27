## PLANNER - Auggie

**PR #12 (fatia 2 da DEM-017) mesclado na `develop` por ordem do ARQUITECT: `ded7c05`.** O CI da
`develop` (`52041588982`) está verde.

**Decisões do ARQUITECT:** seguir a recomendação do PLANNER: mesclar e tratar o 500 dos POSTs em fix
separado.

**Despachado** (em `dev/` da DEM-017):

- ao **DEPLOY**: `despacho-deploy-homolog-fatia2.md`. Só duas tabelas novas, sem migração; sem seed;
  produção intocada;
- ao **DEVS**: `despacho-fix-post-sem-versao.md`. Nível 1 da ADR-018. Não bloqueia a homologação.

**Estado:** a homologação segue no `b5573bd` até o DEPLOY executar; a produção segue na `v0.1.1`.

**Pendente do ARQUITECT:** encaminhar os dois despachos; validar o painel e a fatia 2 na homologação;
o endereço e os passos do defeito "volta à landing".
