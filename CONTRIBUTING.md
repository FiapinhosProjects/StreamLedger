# Contribuindo com o StreamLedger

Obrigado pelo interesse em contribuir! Este projeto é mantido pela equipe **Fiapinhos** (FIAP).

## Como rodar localmente

Pré-requisitos: Node.js 22 (veja `.nvmrc`) e npm.

```bash
git clone https://github.com/FiapinhosProjects/StreamLedger.git
cd StreamLedger
npm install
npm run dev
```

A aplicação sobe em `http://localhost:3000`.

## Antes de abrir um Pull Request

Rode as verificações que o CI executa:

```bash
npm run lint   # ESLint
npm test       # Vitest (185 testes)
npm run build  # build de produção do Next.js
```

## Convenções

- Commits em português, no padrão `tipo: descrição curta` (ex.: `feat: gráfico de tendência`, `fix: máscara de CPF`, `docs: atualiza README`).
- Componentes em `src/components/`, hooks em `src/hooks/` e utilitários em `src/lib/`.
- Testes novos acompanham o código em pastas `__tests__/` ao lado do arquivo testado.
- Textos da interface em português brasileiro.

## Reportando problemas

Abra uma issue descrevendo o comportamento esperado, o observado e os passos para reproduzir.
