# Despacho ao DEPLOY — a homologação da fatia 2 (a develop pós-merge dos PRs #12 e #13)

```
PARA: DEPLOY
DEM:  DEM-202610-017
GATE: deploy (homologação)
```

> A **produção NÃO é tocada**. Depois deste ato, o ARQUITECT valida o painel e a fatia 2 de uma vez.

## 1. O alvo

- clone `/home/didasko-deploy/homolog-v1`; hoje no `b5573bd`;
- commit alvo: **`b453f2936b070676eebd75e44d2f524c22e9d902`** (merge do PR #13; inclui o #12);
- CI da `develop` nesse commit: run `52042653491`, **success**.

## 2. O banco

A fatia 2 cria **duas tabelas novas** (`estudoversao` e `estudoversaocapitulo`) e não altera nenhuma
existente. O `create_all` da partida do `app-v1` as cria. **Não há migração a rodar.**

## 3. O que fazer

1. `git fetch origin develop` e `git switch --detach FETCH_HEAD` (o refspec desse clone é restrito:
   `origin/develop` não existe nele);
2. conferir **antes** do `subir.sh`: `git rev-parse HEAD` = `b453f293…`. Se for outro, **parar e
   devolver ao PLANNER**;
3. `bash deploy/subir.sh --v1`;
4. **não** rodar o `v1.seed_homolog_estudo` (dívida 15: falta uma obra liberada).

## 4. A conferência

- 200: `/`, `/homenagens`, `/login`;
- 401 (anônimo): `/admin`, `/admin/obras`, `/admin/estudos`, `/revisor/avaliacoes`;
- as duas tabelas novas existem no `didasko_v1`;
- `StartedAt`: `app-v1` e `landing` recriados; `postgres-v1`, Traefik e produção intocados.

## 5. A volta atrás

`git switch --detach b5573bd` e `bash deploy/subir.sh --v1`. As tabelas novas podem ficar: o código
anterior não as usa. **Não** apagar tabela nem dado.

## 6. O que NÃO fazer

Produção, Traefik, seed e qualquer exclusão de dado. Registro na `jornada.md` da DEM e callback ao
PLANNER com o HEAD, os códigos HTTP e os `StartedAt`.

## 7. O que o ARQUITECT valida depois (janela anônima)

1. **Admin e Revisor:** painel e menu de cada um, "Alterar senha" e "Sair";
2. **Obra:** o Admin cria; o Revisor assina; o Admin libera;
3. **Estudo:** o Admin cria a partir da obra; o Revisor assina em Avaliações; o Admin libera.

A obra liberada no passo 2 também destrava o seed dos alunos fake (dívida 15).
