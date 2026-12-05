# Roteiro do vídeo (3–5 min)

## 1. Abertura (20s)
- "Esta é minha atividade final: uma aplicação web com CI/CD completo usando GitHub Actions e Cloudflare Pages."
- Mostrar o site no ar: https://SEU-PROJETO.pages.dev — destacar **Versão publicada: v1.0**.

## 2. Arquitetura (30s)
- git push → GitHub → GitHub Actions (CI) → Cloudflare Pages (CD) → site publicado.

## 3. O pipeline (60s)
- Abrir `.github/workflows/ci.yml` no VS Code/GitHub.
- Explicar: gatilho `on: push` na `main`; 4 jobs (Setup, Validação, Build, Deploy);
  `needs` cria a dependência/ordem; `dist/` é o artefato.
- Mostrar no Cloudflare: projeto conectado ao repositório (Settings → Builds), branch de produção `main`.

## 4. Alteração real (90s)
1. No `index.html`, trocar `v1.0` por `v2.0` (e, se quiser, o texto do `<h1>`).
2. No terminal:
   ```
   git add .
   git commit -m "Atualiza site para v2.0"
   git push
   ```
3. GitHub → aba **Actions**: mostrar a execução Setup → Validação → Build → Deploy ficando verde.
4. Cloudflare → **Workers & Pages → projeto → Deployments**: mostrar o novo deploy com o commit "Atualiza site para v2.0".
5. Recarregar o site (Ctrl+F5): aparece **v2.0**.

## 5. (Opcional) Pipeline barrando erro (40s)
- Criar branch? Não precisa: renomear `index.html` → `home.html`, commit e push.
- Mostrar o job **Validação** falhando em vermelho. Desfazer (`git revert HEAD` + push).
- Observação: o Cloudflare também tenta publicar; vale comentar que, num cenário real,
  o deploy seria feito pelo próprio Actions só se a validação passar.

## 6. Encerramento (15s)
- Recapitular: CI = GitHub Actions, CD = Cloudflare Pages, pipeline = YAML, stages = jobs.
