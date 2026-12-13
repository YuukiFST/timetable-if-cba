# Scraper EdUpage → JSON estático

Extrai a grade regular do IFMT Cuiabá de `ifmtcba.edupage.org` e escreve `web/public/data/{cursos.json, turmas/*.json}`.

## Endpoints (engenharia reversa, capturados em 2026-07-10, sessão exigida desde 2026-12)

Antes dos POST, `GET /timetable/` abre uma sessão anônima: o cookie `PHPSESSID` vem no `Set-Cookie` e o hash `ASC.gsechash="xxxxxxxx"` no HTML.
Sem o cookie e o hash corretos os endpoints respondem `{"reload":true}`.

Ambos POST JSON com o cookie de sessão, body `{"__args": [...], "__gsh": "<gsechash>"}`:

1. `POST /timetable/server/ttviewer.js?__func=getTTViewerData` — args `[null, <ano>]`.
   Resposta: `r.regular.timetables[] = { tt_num, year, text, datefrom, hidden }`.
   O scraper escolhe o timetable de `datefrom` mais recente.
2. `POST /timetable/server/regulartt.js?__func=regularttGetData` — args `[null, "<tt_num>"]`.
   Resposta: `r.dbiAccessorRes.tables[]`, cada uma `{ id, data_rows }`.
   Tabelas usadas: `classes`, `subjects`, `teachers`, `classrooms`, `periods`, `lessons`, `cards`.

Modelo: `card` (dia via bitmask `days` "010000" = terça, período inicial, salas) → `lesson` (matéria, professores, turmas, duração em períodos) → `class`/`subject`/`teacher`/`classroom`.

Respostas reais gravadas em `fixtures/` — os testes de transform rodam sobre elas e detectam drift de formato.

## Rodar

```sh
npm run scrape   # na raiz do repo
```

Pipeline Effect: `openSession → fetchTimetables → fetchRegularTT → decode (Schema) → transform → validar → comparar → escrever`.
Retry com backoff exponencial (máx. 6 tentativas, a partir de 2 s). Nenhum arquivo é escrito antes de decode + transform + validação completos: falha preserva o JSON anterior. Escrita atômica em staging antes de substituir `turmas/` e `cursos.json`.

Compara o conteúdo novo com o existente **ignorando `generatedAt`**. Se nada mudou, loga `Sem mudanças nos horários — arquivos não alterados` e não reescreve os JSON (evita diff falso no git). Se mudou, loga quais turmas/cursos alteraram antes de escrever.

## CI (GitHub Actions)

Workflow `scrape.yml` (domingo 06:00 UTC + `workflow_dispatch`):

1. Roda `npm run scrape` no primeiro runner que alcança o EdUpage: parte dos IPs de runner do GitHub leva timeout de conexão, então até 5 runners tentam em sequência
2. Se houver diff em `web/public/data`, roda typecheck, testes e build do web (commits com `GITHUB_TOKEN` não disparam o CI)
3. Com tudo verde, commita direto em `main`; a Vercel faz o deploy a partir desse push
4. Em falha, abre (ou comenta) a issue "Scraper EdUpage falhou" e os dados anteriores permanecem; o próximo run bem-sucedido fecha a issue

## Semestre / curso por turma

Derivados do nome da turma (`DCOM 7131.2A Inform. Integ.` → curso "DCOM 7131 Inform. Integ.", semestre 2; `DEEA Eng. Elétrica 3º Sem` → semestre 3).
Nomes fora dos padrões: corrigir em [overrides.json](overrides.json) (chave = nome exato da turma).
