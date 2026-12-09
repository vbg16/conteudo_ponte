# Roteiro técnico — Print confuso (Reel 30s)

- **Data:** 2026-12-09
- **Rede:** Instagram
- **Conta:** @sarcarnautas
- **Formato:** Reel 9:16 (1080x1920), sequência de imagens estáticas, sem narração
- **Status:** prévia montada, aguardando pedido de publicação
- **Roteiro original:** `roteiros/print-confuso-30s.md`

## Referência

- Conceito "Print confuso" de `ideias/print-confuso.md` e `roteiros/print-confuso-30s.md`.
- Exemplo de humor: cardápio de lanchonete com um item absurdo no meio dos normais (base-humor.md, regra 3 — absurdo sem contexto; regra 5 — print simples, qualidade baixa).
- Prévia local (não vai para o repositório, imagens ficam locais):
  - Imagem do print: `imagens/media-generation-print-confuso-cardapio-0-58512328-f747-4dba-9ce4-94fd5e7c0103.webp`
  - Vídeo da prévia: `imagens/previa-reel-print-confuso.mp4` (30s, 1080x1920, H.264)

## Lógica da piada

O humor é a confusão tratada como se fosse normal. Um cardápio real teria "suco de laranja" por R$ 8,00. Este tem "SUCO DE TIJOLO" por R$ 12,00 — mais caro que o de laranja — listado entre os itens normais, sem nenhum destaque. A graça não está em explicar o tijolo, e sim em falar dele com a maior seriedade do mundo, como se fosse um item qualquer do cardápio. O exagero do preço (R$ 12,00 por um suco de tijolo) é o segundo soco da piada.

## Texto exato (na tela — legível com o áudio desligado)

Não há narração. Todo o texto aparece queimado na tela, em amarelo com contorno preto (estilo meme), fonte DejaVu Sans Bold:

- Quadro 1: "Essa imagem virou meme justamente por causa da confusão que ela mostra."
- Quadro 2: "Era pra ser suco de laranja. Apareceu suco de tijolo. Como se fosse normal." / "R$ 12,00. Doze reais. Num suco de tijolo."
- Quadro 3: "É por isso que a imagem é tão engraçada." / "Já viu um assim? Comenta aqui embaixo" / "@sarcarnautas"

## Composição de cada quadro

- **Quadro 1 (0–5s):** fundo preto 1080x1920. Texto do gancho no topo. Print do cardápio inteiro centralizado abaixo do texto. O item absurdo ("SUCO DE TIJOLO R$ 12,00") já é visível, mas pequeno — o espectador procura.
- **Quadro 2 (5–20s):** fundo preto. Texto da explicação séria no topo. Recorte ampliado do cardápio mostrando só 3 linhas: "suco de laranja R$ 8,00", "SUCO DE TIJOLO R$ 12,00", "refrigerante R$ 6,00". Abaixo do recorte, o texto do preço em branco. O zoom é o que entrega a piada.
- **Quadro 3 (20–30s):** fundo preto. Print do cardápio inteiro no topo. Fechamento em amarelo, CTA em branco, "@sarcarnautas" em amarelo no fim.

## Ordem e tempo dos quadros

| Quadro | Tempo | Duração |
|---|---|---|
| 1 — Gancho, print inteiro | 0–5s | 5s |
| 2 — Zoom no absurdo + explicação séria | 5–20s | 15s |
| 3 — Print inteiro + fechamento + CTA | 20–30s | 10s |

Total: 30s. Cortes secos entre os quadros, sem fade e sem movimento de câmera.

## Acabamento desejado

- Print comprimido, com cara de foto amadora de celular (a imagem do cardápio já nasce assim: papel amassado, mesa de madeira, leve desfoque).
- Texto amarelo com contorno preto grosso, fonte cafona de propósito — o "tosco" é a estética, não um defeito.
- Sem trilha sonora obrigatória; o Reel tem que funcionar mudo. Se houver música, que seja só ambiente, sem depender dela.
- Exportação: H.264, 1080x1920, 30fps, sem áudio (ou áudio silencioso).

## Como foi montado (para reproduzir)

Ferramenta usada: **FFmpeg 8.1.2 + PIL** (a mais simples disponível; ver `~/workspace/custom-skills/REGISTRY.md`).
Quadros gerados em JPEG com PIL (`/tmp/build_reel.py`) e montados com:
`ffmpeg -f concat -i <lista> -vf "scale=1080:1920,fps=30,format=yuv420p" -c:v libx264 -t 30 <saida>.mp4`
