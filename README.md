# Aderência C21 · Inpasa — app para celular

App instalável (PWA) do painel de aderência do contrato C21 (Inpasa Nova Mutum), da JFI.

- A tela e os dados vêm do Apps Script "Aderência C21 - Inpasa" (mesmo link do painel). Toda versão publicada lá aparece aqui automaticamente.
- O app só substitui as chamadas `google.script.run` por chamadas à API (`doPost`) e guarda o login no aparelho por 30 dias.
- Nenhum dado ou senha fica neste repositório.

## Como instalar no celular
- **Android (Chrome):** abra o link do app → ⋮ → **Instalar app** (ou **Adicionar à tela inicial**).
- **iPhone (Safari):** abra o link do app → **Compartilhar** → **Adicionar à Tela de Início**.

## Arquivos
- `index.html` — carrega o painel do Apps Script e liga as chamadas à API
- `manifest.webmanifest`, `icon-*.png` — nome, cores e ícone do app
- `sw.js` — service worker (abre mesmo com internet ruim)
