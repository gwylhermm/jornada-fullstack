# Evidência 02 - GitHub

**Data:** 15/12/2026
**Ambiente:** Pop!_OS 24.04 LTS

## Repositório

- URL: https://github.com/gwylhermm/jornada-fullstack

## Comandos executados e resultados

1. `git init -b main`
   - Resultado: repositório Git vazio inicializado com a branch `main`.

2. `git add .` e `git diff --cached --stat`
   - Resultado: 18 arquivos preparados (306 inserções): código em `src/`, testes em `test/`, `scripts/build.mjs`, `package.json`, `package-lock.json`, `Dockerfile`, `.dockerignore`, `.gitignore`, `README.md` e os arquivos de `evidencias/`. Não entraram `node_modules/`, `dist/` nem credenciais.

3. `git commit -m "feat: adiciona jornada fullstack dockerizada"`
   - Resultado: commit `04efa94` criado (root-commit), com 18 arquivos.

4. `git remote add origin https://github.com/gwylhermm/jornada-fullstack.git` e `git remote -v`
   - Resultado: remoto `origin` configurado para fetch e push.

5. `git push -u origin main`
   - Resultado: `main -> main` enviada e a branch local passou a acompanhar `origin/main`.

## Histórico

`git log --oneline`:

```text
04efa94 (HEAD -> main, origin/main) feat: adiciona jornada fullstack dockerizada
```

## Confirmação no GitHub

O código e o `Dockerfile` aparecem no repositório.

## Commit versus push

O **commit** registra uma versão do projeto no histórico do repositório **local**, no meu computador. Ele acontece com `git commit`, depende só do Git e não precisa de internet. O **push** envia os commits locais para o repositório **remoto** no GitHub, e é só depois dele que o código fica visível online e disponível para o CI/CD. Fazer commit sem push deixa o histórico apenas na minha máquina.
