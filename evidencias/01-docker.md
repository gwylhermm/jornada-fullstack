# Evidência 01 - Docker

**Data:** 15/12/2026
**Ambiente:** Pop!_OS 24.04 LTS, Docker Engine 29.10.1, Node.js v22.23.5 (local, usado apenas para testar antes do build)
**Pasta do projeto:** ~/jornada-fullstack

## Comandos executados e resultados

1. `npm ci`, `npm test` e `npm run build` (teste local antes do Docker)
   - Resultado: 4 testes aprovados (pass 4, fail 0). O build gerou `dist/` com app.js, index.html, modulos.js e style.css.

2. `docker build -t jornada-fullstack:v1 .`
   - Resultado: build concluído (FINISHED) sem erros, com 15 etapas. Estágio `build` com Node 22 Alpine (npm ci e npm run build) e estágio final com Nginx 1.27 Alpine.

3. `docker images`
   - Resultado: imagem `jornada-fullstack:v1` criada, com 73.6MB (21MB de conteúdo).

4. `docker run -d --name jornada-web -p 127.0.0.1:18081:80 jornada-fullstack:v1`
   - Resultado: container criado, ID fa77b8bc858d.

5. `docker ps`
   - Resultado: `jornada-web` com status Up e porta 127.0.0.1:18081->80/tcp.

6. `docker logs jornada-web`
   - Resultado: Nginx 1.27.5 iniciado, "Configuration complete; ready for start up" e workers em execução, sem erros.

7. `curl -I http://localhost:18081`
   - Resultado: `HTTP/1.1 200 OK`, `Server: nginx/1.27.5`, `Content-Type: text/html`.

8. `docker stop jornada-web` e `docker ps -a`
   - Resultado: container com status `Exited (0)`, mas ainda existente na lista.

9. `docker start jornada-web` e `curl -I http://localhost:18081`
   - Resultado: container reiniciado e novamente `HTTP/1.1 200 OK`.

## Verificação no navegador (http://localhost:18081)

- Conferido no navegador: a página abriu e mostra 11 módulos e 372h (turma 2026.1).
- Ao pesquisar "React", aparecem 2 módulos.

## Capturas de tela

- Build: `01-build.png`
- Imagem e container: `01-ps.png`
- HTTP 200: `01-curl.png`
- Página no navegador: `01-pagina.png`
- Filtro "React": `01-filtro-react.png`

## Explicações

**Por que Node.js e Nginx ficam em estágios diferentes?**
O Node.js é necessário apenas para construir o site (executar `npm run build` e gerar a pasta `dist/`). A página final é estática (HTML, CSS e JS), então basta um servidor web para entregá-la. No Dockerfile multi-stage, o primeiro estágio usa Node para o build e o segundo usa só o Nginx com o resultado (`COPY --from=build`). Assim a imagem final não carrega o Node nem as ferramentas de build, fica menor (73.6MB) e tem menos superfície de ataque.

**Qual a diferença entre imagem e container?**
A imagem (`jornada-fullstack:v1`) é o pacote pronto e imutável, criado pelo `docker build` a partir do Dockerfile. O container (`jornada-web`) é uma instância dessa imagem em execução, criada pelo `docker run`. Ao parar o container (`docker stop`) ele continua existindo e pode ser iniciado de novo (`docker start`). A imagem existe independentemente de haver container rodando, e uma imagem criada não significa que o site esteja no ar.
