## ARCHITECT-AUXILIAR - Claude

**Feito**
- Conferi o fix da fatia 1 da DEM-017 (PR #11, head `a18fcb1`): `CLEAN`, `testes (pytest)` verde (277 da v0 + 172 da v1, números do PLANNER).
- Casas por versão confirmadas no código da branch: v0 com `HOME_DO_PAPEL[REVISOR] = /admin`; v1 com `HOME_DO_PAPEL_V1[REVISOR] = /revisor`. Eventos da v0 usam chaves `acao:*`, que não mudaram; a página `/admin` da v0 segue aberta ao Revisor pela exceção da própria casa (`guarda_rota`).
- Ressalva ao relato do PLANNER ("teste da v0 revertido, não relaxado"): na matriz do `test_rbac.py` a linha de `/admin` mudou (Revisor passou de permitido a negado na chave compartilhada) e o teste da invariante foi reescrito; o comportamento da v0 foi preservado pelos testes `test_casas_por_versao` e `on_load(Revisor) is None`. Aceitável, mas a descrição foi imprecisa.

**Em aberto**
- Ordem de merge do PR #11 (sua). Recomendei mesclar.
- Endereço e passos do defeito "volta à landing"; obra de teste na homologação; D-01.

**Próximo**
- Fatia 2 da DEM-017 depois do merge; marco 1b depois.
