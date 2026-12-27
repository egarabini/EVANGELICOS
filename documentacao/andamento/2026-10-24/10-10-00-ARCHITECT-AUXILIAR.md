## ARCHITECT-AUXILIAR - Claude

**Feito hoje**
- Mescladas na `develop`: PR #8 (landing, com `--admin` por falha de associação do CI), PR #9 (obras, fatia 2) e PR #10 (seed falha sem obra liberada).
- Landing da `v0.1.1` conferida de fora em produção (`/` com `landing.<hash>.css`; v0 e `/login` intactos). Homologação com obras e alunos fake (seed ainda não executado: falta uma obra liberada).
- Passada técnica anônima na homologação: rotas das obras dão 401, POST sem sessão dá 403, `/docs` e `/openapi.json` dão 404; a produção não tem as rotas das obras.
- DEM nova (017): painel e menu por perfil. Fatia 1 (Admin e Revisor, só leitura) com EVAL PASS; PR #11 `CLEAN`, **ainda não mesclado**.

**Decisões minhas pendentes de você / em aberto**
- PR #11: o PLANNER pediu correção antes do merge (casa do Revisor por versão, v0 intacta, "Alterar senha" para todos os papéis). Merge só com sua ordem.
- Defeito "volta à landing após login": causa desconhecida; preciso do **endereço exato e dos passos** que você usou.
- Para você fazer: criar e liberar uma obra de teste na homologação (Admin cria; Revisor assina; Admin libera); depois o DEPLOY roda o seed dos alunos fake.

**Próximo**
- Fatia 2 da DEM-017 (criar Estudo e avaliações) depois do #11; marco 1b (Zitadel) só depois, com sua autorização de infra e a licença AGPL.
- Produção segue na `v0.1.1`. Rotação da senha do admin da v0 (D-01) com você.
