## ARCHITECT-AUXILIAR - Claude

**Feito nesta resposta**
- Adotado o novo padrão de registro: uma pasta por data e um arquivo por registro, `HH-MM-SS-ARCHITECT-AUXILIAR.md`, com o título `## ARCHITECT-AUXILIAR - Claude`. O conteúdo é o que foi feito e registrado na resposta.

**Desde o último registro (10-10-00)**
- Parecer do EVAL da fatia 1 da DEM-017 (PR #11) conferido: PASS nos 7 critérios, com 1 ressalva que bloqueia o merge: o `rbac.py` é compartilhado e o `HOME_DO_PAPEL[REVISOR] = /revisor` daria 404 na v0, que só tem `/revisao`.
- Minha recomendação: casas por versão (a v0 como estava, a v1 em `/revisor`), reverter o teste da v0 que foi relaxado, cobrir os casos faltantes no `test_painel_admin` e restaurar "Alterar senha" e "Sair" no menu de todos os papéis agora. O PLANNER despachou isso (`e54b4be`).
- Defeito "volta à landing após login": o código da v0 não sustenta a hipótese de que ela retorna ao `/` (o login redireciona para a casa do papel, e `/admin`, `/coordenador`, `/revisao` e `/aluno` respondem 200 na produção). Causa segue "a confirmar".

**Em aberto (com você)**
- Endereço exato e passos do defeito "volta à landing".
- Criar e liberar uma obra de teste na homologação (Admin cria; Revisor assina; Admin libera); depois o DEPLOY roda o seed dos alunos fake.
- Ordem de merge do PR #11 depois do fix e da conferência rápida.
- Rotação da senha do admin da v0 (D-01).

**Próximo**
- Fatia 2 da DEM-017 (criar Estudo e avaliações). O marco 1b (Zitadel) fica depois, com sua autorização de infra e a licença AGPL.
- Produção segue na `v0.1.1`.
