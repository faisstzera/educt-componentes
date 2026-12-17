# Componentes Educt — imagens e GIFs para compartilhar

**Página para clicar e visualizar (sem zip): https://faisstzera.github.io/educt-componentes/**

Capturas de componentes da biblioteca do Educt (DS + padrões de UI/UX), feitas para
mostrar aos devs como cada peça se comporta, incluindo os dois estados animados.
Abra o `index.html` para ver tudo numa página só (sem dependências).

## O que tem dentro

| Pasta | Arquivo | O que é |
|---|---|---|
| `01-botao-principal/` | `botao-principal-pressionado.gif` | GIF em loop: o botão principal sobre a base azul e vermelha sendo pressionado (afunda na base) e voltando com a mola |
| | `botao-principal-azul-vermelho.png` | O mesmo botão em repouso, base aparecendo embaixo |
| | `botao-principal-pressionado.png` | O mesmo botão pressionado, face cobrindo a base |
| `02-fila-arquivos/` | `fila-arquivos-web.png` | Padrão `fila-arquivos`, plataforma web |
| `03-lista-provas/` | `lista-provas-web.png` | Padrão `lista-provas`, plataforma web |
| `04-mapa-temas/` | `mapa-temas-web.png` | Padrão `mapa-temas`, plataforma web |
| `05-calendario/` | `calendario-troca-de-estado.gif` | GIF em loop: clicar num dia troca o dia escolhido (20 → 2 → 20) |
| | `calendario-dia-escolhido-antes.png` / `-depois.png` | Os dois estados, estáticos |

## De onde veio cada captura

- **Botão principal e calendário** — Educt DS (`ds/educt-ds`), páginas `#/botao` e
  `#/calendario`, capturados ao vivo no navegador compartilhado (repouso, clique real
  e frames durante a transição). O botão é o `.btn--aurora` (a face em tinta sobre a
  base `--mark`/`--tip`); no calendário, o dia escolhido é o círculo preto e o hoje
  fica sobre a base de duas cores, sem mudar com o clique.
- **`fila-arquivos`, `lista-provas` e `mapa-temas` (web)** — padrões da biblioteca de
  padrões do engine (`prototipos/engine/packages/biblioteca/src/padroes/`, a mesma
  biblioteca de `/biblioteca/<padrão>?plataforma=web`), fotografados com o render
  oficial do engine em escala 2× e com o respiro vazio aparado.

## Como gerar de novo

```sh
# Da raiz do repo prototipos/ (usa o navegador compartilhado se PW_CDP_URL estiver setado)
pnpm engine padroes ver fila-arquivos --plataforma web --escala 2 -o fila-arquivos-web.png
pnpm engine padroes ver lista-provas  --plataforma web --escala 2 -o lista-provas-web.png
pnpm engine padroes ver mapa-temas    --plataforma web --escala 2 -o mapa-temas-web.png
```

O botão e o calendário são capturas com clique real no DS (`#/botao`, `#/calendario`):
abrir a página, recortar o elemento e fotografar durante mousedown/clique.

## Links diretos (já hospedados no Catbox, anônimo e gratuito)

Coláveis num `<img src="…">`, numa issue ou num PR:

- Botão pressionado (GIF): https://files.catbox.moe/c8y1hx.gif
- Botão em repouso (PNG): https://files.catbox.moe/i0h9ou.png
- Botão pressionado (PNG): https://files.catbox.moe/wyflvj.png
- Fila de arquivos, web (PNG): https://files.catbox.moe/r5gjk6.png
- Lista de provas, web (PNG): https://files.catbox.moe/19amdb.png
- Mapa de temas, web (PNG): https://files.catbox.moe/7hcgbk.png
- Calendário, troca de estado (GIF): https://files.catbox.moe/wbzc49.gif
- Calendário, antes (PNG): https://files.catbox.moe/lvs4s0.png
- Calendário, depois (PNG): https://files.catbox.moe/ly8paf.png

Para uma página permanente com tudo junto (galeria), publique esta pasta inteira
numa das opções abaixo — o `index.html` já aponta para os arquivos relativos.

## Como publicar de graça (para compartilhar o link)

Escolha um caminho — todos gratuitos:

1. **GitHub (recomendado para devs)** — crie um repositório público, suba esta pasta
   com o `index.html` e ative o GitHub Pages: o link da página e o link direto de cada
   imagem/GIF ficam estáveis para colar em issue, PR e doc. Para o `.zip`, anexe-o
   numa Release do repo.
2. **Netlify Drop** — descompacte o zip e arraste a pasta (com o `index.html`) em
   `app.netlify.com/drop`: ganha um link público da galeria em segundos.
3. **Link rápido de arquivo** — para só o zip ou um GIF/PNG solto, serviços de upload
   anônimo como o Catbox (`catbox.moe`, até 200 MB) devolvem um link direto utilizável
   em `<img src="…">`. Bom para mandar no chat; para referência permanente, prefira o GitHub.

> Atenção: são telas e dados fictícios de produto. Publique só o que pode ficar público.
