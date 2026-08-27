@AGENTS.md

# v4 — app de Estruturação Estratégica (ORIGINAL, PARADO)

> O `AGENTS.md` importado acima é boilerplate gerado pelo `create-next-app` e é
> idêntico em vários repos desta árvore. Não é contexto deste projeto.

**Parado desde 18/06/2026.** O fork vivo é `../ee-oxicore`, que tem a rota
`/diagnostico` a mais e virou marketplace de plugin. Antes de mexer aqui, confirme
que é mesmo este repo — quase sempre não é.

- Dados por cliente: `data/clientes/<cliente>/outputs/ee-s*.json` — saídas das
  etapas da Estruturação. Não editar à mão sem saber qual etapa gerou.
- Código: `src/app` (rotas), `src/components`, `src/lib`, `src/proxy.ts`.
- Gate: `npm run lint && npm run build`. Não há testes.
