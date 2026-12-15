# Fluxo de trabalho com Git

O ciclo deste repositório é sempre o mesmo:

```
issue → branch → commits → push → PR → revisão → squash merge → branch apagada
```

Se você decorar uma linha só, decore essa. O resto é consequência.

## As três regras

1. **`main` é estável.** Nada de commit direto. Se `main` quebrar, não existe versão boa para onde voltar.
2. **Uma branch por issue.** O nome carrega o número: `docs/1-adr-shared-schema`. Assim PR, card e código ficam ligados sem esforço.
3. **Um commit por mudança que faz sentido sozinha.** "wip", "ajustes" e "correções" são sinais de que você commitou tarde.

## Passo a passo (exemplo: issue #1)

### 1. Atualize a main

```bash
git switch main
git pull
```

`switch` troca de branch. `pull` traz o que está no GitHub (`origin`) para a sua máquina. Faça isso **antes** de criar a branch — branch criada em cima de `main` velha gera conflito depois.

### 2. Crie a branch

```bash
git switch -c docs/1-adr-shared-schema
```

`-c` = create. A partir daqui, todo commit fica na branch; `main` não se mexe.

Convenção do nome: `<tipo>/<número-da-issue>-<descrição-curta>`.

| Tipo | Quando usar |
|---|---|
| `feat` | funcionalidade nova |
| `fix` | correção de bug |
| `test` | só teste |
| `docs` | só documentação |
| `chore` | configuração, dependência, build |
| `refactor` | muda código sem mudar comportamento |

> Atenção: o número é da **issue**, não da etapa. A etapa 0 é a issue #1; a etapa 3 é a issue #4.

### 3. Trabalhe e confira

```bash
git status   # o que mudou, o que já está no stage
git diff     # o que mudou, linha por linha
```

`git add` escolhe o que entra no próximo commit; `git commit` grava. Commit é local — só o `push` publica.

### 4. Commit

```bash
git add docs/adr
git commit -m "docs: registra decisao de multi-tenant shared schema"
```

Mensagem no padrão `tipo: descrição no imperativo, minúscula, sem ponto final`.

Se precisar de corpo:

```bash
git commit -m "feat: cria paciente por tenant" -m "Paciente tem tenant_id NOT NULL e o repository so expoe findByIdAndTenantId."
```

### 5. Publique a branch

```bash
git push -u origin docs/1-adr-shared-schema
```

`-u` liga a branch local à remota. Depois disso, `git push` sozinho já sabe para onde ir.

### 6. Abra o PR

```bash
gh pr create --fill
```

`--fill` usa o título e o corpo dos commits. Funciona, mas o corpo fica pobre. O jeito completo:

```bash
gh pr create --title "docs: registra decisoes de multi-tenancy" --body-file pr-body.md
```

Ou `gh pr create --web` para escrever no navegador. O template de PR aparece automaticamente.

**O título do PR vira o commit na `main`.** Como usamos squash, escreva o título como escreveria o commit: `docs: ...`, nunca "Adiciona ADRs".

No corpo, a linha que fecha a issue:

```
Closes #1
```

Só funciona com palavra-chave (`Closes`, `Fixes`, `Resolves`) + `#número`, e só quando o PR é mergeado na branch padrão.

### 7. Revise antes de mergear

Abra o PR no navegador e leia a aba **Files changed** como se fosse código de outra pessoa. É o hábito que mais pega erro.

Pelo terminal:

```bash
gh pr view --web    # abre o PR no navegador
gh pr diff          # o diff do PR da branch atual
gh pr checkout 1    # traz a branch do PR para a sua máquina
```

### 8. Merge

```bash
gh pr merge --squash --delete-branch
```

Por que squash: commits de "wip" somem e cada card vira **um** commit na `main`, com o título do PR. O histórico fica legível — `git log --oneline` mostra uma linha por entrega.

Use merge commit (sem `--squash`) só quando cada commit da branch for uma unidade que você quer preservar, como um refactor dividido em passos.

### 9. Volte para a main

```bash
git switch main
git pull
git branch -d docs/1-adr-shared-schema
```

O `--delete-branch` do passo 8 apaga a branch **no GitHub**. A local continua existindo até você rodar `git branch -d`.

## O que é cada coisa

| Conceito | O que é, na prática |
|---|---|
| `origin` | o apelido do repositório no GitHub |
| `main` | a branch que representa o que está no ar |
| branch | um ponteiro móvel para um commit; criar uma é instantâneo e barato |
| commit | um retrato do projeto + mensagem + ponteiro para o commit anterior |
| `push` | publica seus commits no GitHub |
| PR | um pedido para alguém revisar e integrar a branch |
| merge | junta a branch na `main` |

## Quando dá errado

### Commitei na `main` sem querer

Não entre em pânico e **não** rode `reset --hard` ainda. O commit não sumiu:

```bash
git switch -c docs/1-adr-shared-schema   # leva o commit junto
git switch main
git reset --hard origin/main             # main volta ao que está no GitHub
```

O commit está a salvo na branch nova. O `reset --hard` só é seguro aqui porque o commit já está em outra branch.

### Escrevi a mensagem errada e ainda não fiz push

```bash
git commit --amend -m "docs: mensagem correta"
```

Se já fez push, o amend reescreve histórico. Só faça em branch sua e com `git push --force-with-lease`. Nunca em `main`.

### Esqueci um arquivo no último commit

```bash
git add arquivo-esquecido
git commit --amend --no-edit
```

### A `main` andou enquanto eu trabalhava

```bash
git switch main
git pull
git switch docs/1-adr-shared-schema
git rebase main
```

Conflito? O Git para e marca os arquivos. Abra, resolva, `git add` e `git rebase --continue`. Se travar: `git rebase --abort` volta tudo como estava.

### Quero descartar o que fiz e não commitei

```bash
git restore arquivo.java            # descarta as mudanças do arquivo
git restore --staged arquivo.java   # tira do stage, mantém a mudança
```

### Preciso trocar de branch mas não quero commitar agora

```bash
git stash      # guarda
git switch outra-branch
git stash pop  # traz de volta
```

### Já mergeei e quero desfazer

```bash
git revert <hash>
```

`revert` cria um commit que desfaz outro. É o jeito seguro em branch compartilhada — `reset` reescreve história e quebra o repositório de quem já baixou.

## Cheat sheet

```bash
git switch main && git pull            # atualiza a main
git switch -c feat/3-auth-jwt          # nova branch
git status                             # estado atual
git diff                               # mudanças não commitadas
git add .                              # prepara tudo
git commit -m "feat: ..."              # commita
git push -u origin HEAD                # publica (primeira vez)
git push                               # publica (depois)
gh pr create --fill                    # abre o PR
gh pr merge --squash --delete-branch   # mergeia e limpa
git switch main && git pull            # volta para a main
git log --oneline --graph --all        # histórico
```

## Sua vez

O próximo PR é seu, e é a issue #1 (etapa 0):

```bash
git switch main
git pull
git switch -c docs/1-adr-shared-schema
```

Escreva os dois ADRs, commite, faça push e abra o PR. Se quiser, mande o link e eu reviso como se fosse um PR de time — comentando no GitHub, não no chat.
