# Onde há? — PWA inicial

## Conteúdo
- `index.html`: interface inicial do consumidor, com dados demonstrativos.
- `manifest.webmanifest`: configuração da aplicação instalável.
- `sw.js`: cache básico dos ficheiros da aplicação.
- `icons/`: ícones da aplicação.

## Publicar usando apenas Android
1. Descompacta este ZIP no teu Android.
2. Abre o repositório `onde-ha` no GitHub.
3. Escolhe Add file > Upload files.
4. Envia os ficheiros e a pasta `icons` para a raiz do repositório.
5. Faz Commit changes.
6. Vai a Settings > Pages.
7. Escolhe Deploy from a branch, branch `main`, pasta `/ (root)`, e guarda.
8. Quando o GitHub Pages publicar, abre o endereço HTTPS no Chrome Android.
9. No menu ⋮, escolhe Instalar aplicação ou Adicionar ao ecrã principal.

## Limitações
Os produtos, lojas, preços e stocks são fictícios. A reserva é demonstrativa. A integração real com Supabase, autenticação, lojas e inventário será desenvolvida nas próximas fases. O PWA deve ser publicado em HTTPS para permitir instalação e service worker.
