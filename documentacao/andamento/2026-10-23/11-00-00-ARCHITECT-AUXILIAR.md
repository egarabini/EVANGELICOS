## ARCHITECT-AUXILIAR - Claude

**Feito**
- Revisei a landing em homologação (contraste, menu, teclado, cache, LCP 1,9 s) e apontei o cartão de contato com contraste 2,62:1; corrigido depois (11,27:1).
- Decisão (opção A): a landing não lê banco; conteúdo condicional vem de arquivo versionado (`landing.yaml`).
- Revisei a proposta de produção e a etapa (b); a `v0.1.1` foi ao ar pelo pipeline, houve um rollback sem motivo registrado, e foi reaplicada. Produção com a landing no `/`; v0 intacta.
- Aprendizados registrados: criar tag `v*` executa o deploy na hora (environment sem aprovador); voltar um serviço do compose exige remover o contêiner; "não mudou" tem três conferências (hash do CSS, commit do clone, arquivo no build).
- Correção do CI (opção A): `pull_request` sem filtro de branches, com teste que trava o contrato.

**Em aberto**
- Motivo do rollback: "não registrado".
- Dívidas com você: rotação da senha do admin da v0 (D-01), pin do Traefik, depoimentos e contatos reais.
