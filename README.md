# Editor de vídeo por código — kit de skills para o Claude Code

Conjunto de skills e agentes para editar vídeos com o [Claude Code](https://claude.com/claude-code): Reels e Shorts a partir de vídeo de celular, vídeos 100 % em animação (HTML, CSS e JavaScript capturados quadro a quadro), legendas palavra a palavra, capas e análise de vídeos de referência. Tudo roda na própria máquina, com ferramentas gratuitas.

Este repositório só reúne e organiza trabalho de terceiros, mais uma skill própria (`whisper-ffmpeg`). Cada skill continua sob a licença do seu autor; veja a tabela de créditos.

## Como usar

1. Copie a pasta `.claude` para a raiz do seu projeto (ou junte com a sua, se já existir).
2. Abra o Claude Code nessa pasta. As skills aparecem sozinhas; chame pelo nome (`/short-editing`, `/bang-motion`...) ou descreva o que quer.
3. Na primeira vez, rode `/studio-setup`: ele confere Node, FFmpeg, yt-dlp e git, cria a pasta `video-agent/` com o seu estilo (cores, fontes, logo, legendas) e baixa o whisper.cpp.

## O que vem no kit

| Skill | Para que serve |
|---|---|
| `short-editing` | Edita um vídeo de celular de ponta a ponta: corta silêncios, legendas palavra a palavra, grafismos em HTML, trilha, −14 LUFS. Motor próprio (Node + Chrome + FFmpeg) |
| `editing`, `studio-setup`, `studio-script`, `clips`, `broll`, `steal`, `publish`, `outliers`, `insta-audit`, `short-translate`, `codex-images`, `vox` | Restante do pacote de vídeo: porta de entrada, configuração, roteiros, cortes de vídeo longo, biblioteca de B-roll, cópia de estilo, publicação |
| `bang-motion` | Motion graphics em um `index.html` (HTML, CSS, GSAP), com regras contra "vídeo com cara de slide" |
| `motion-design` | Princípios de tempo, easing e coreografia para qualquer sistema de animação |
| `design-taste-frontend` | Direção de design para páginas e componentes HTML (útil para grafismos e capas) |
| `impeccable` + agentes em `.claude/agents` | Desenho, crítica e acabamento de interfaces e peças em HTML |
| `lemo-opuscar` | Filmes curtos inteiros em código, em dezenas de estilos prontos. A skill é a porta de entrada: `scripts/setup.sh` baixa a biblioteca de lemomo-ai/lemo-opuscar |
| `rea-video` | Engenharia reversa de um vídeo de referência, plano a plano (precisa do programa `rea-video` instalado à parte) |
| `whisper-ffmpeg` | Transcrição em português pelo filtro `whisper` do próprio FFmpeg (8.0 ou mais novo) |

## Ferramentas externas (instalar à parte, todas gratuitas)

| Ferramenta | Uso | Onde |
|---|---|---|
| Node.js 20+ e Google Chrome | Motor de captura e render | nodejs.org |
| FFmpeg 8+ | Corte, mixagem, desfoque, transcrição | ffmpeg.org (no Windows: `winget install Gyan.FFmpeg`) |
| whisper.cpp | Legendas palavra a palavra | github.com/ggml-org/whisper.cpp |
| yt-dlp | Baixar vídeos de referência | github.com/yt-dlp/yt-dlp |
| DeepFilterNet | Limpeza de ruído na voz | github.com/Rikorose/DeepFilterNet |
| Real-ESRGAN (ncnn-vulkan) | Ampliação de imagem e vídeo por IA | github.com/xinntao/Real-ESRGAN |
| rea-video | Programa usado pela skill de mesmo nome | github.com/JuneYaooo/rea-video |

## Lições práticas

- **Um processo pesado por vez.** Whisper, captura em 4K e Real-ESRGAN juntos esgotam 16 GB de RAM.
- **Confira sempre o começo da transcrição.** O whisper às vezes engole a primeira frase; siglas, números e termos técnicos saem errados e precisam de revisão à mão.
- **FFmpeg 9:** `-filter_complex_script` não existe mais; use `-/filter_complex arquivo.txt`.
- **Cor no Windows:** se o render sair com claros e escuros estourados, converta com `scale=in_range=pc:out_range=tv`.
- **Vídeo de iPhone em HDR:** marque a saída como BT.709 (`setparams=color_primaries=bt709:color_trc=bt709:colorspace=bt709:range=tv`), senão o resultado sai em HDR.
- **Selfie do WhatsApp** pode vir espelhada: confira textos e logos e aplique `hflip`.
- **Desfoque de rosto:** recorte em elipse com borda suave (`geq` + `gblur` + `alphamerge` + `overlay`), com posições marcadas a cada 0,5 s; confira quadro a quadro.
- **Trilha:** evite faixas com Content ID; no Pixabay a página da faixa avisa quando há registro.
- **Antes de publicar:** revise o que aparece no vídeo — segurança da atividade, rostos sem autorização, placas, documentos e marcas de terceiros.

## Créditos e licenças

| Conteúdo | Autor / origem | Licença |
|---|---|---|
| `short-editing`, `editing`, `studio-setup`, `studio-script`, `clips`, `broll`, `steal`, `publish`, `outliers`, `insta-audit`, `short-translate`, `codex-images`, `vox` | pacote video-agent-skills, Melvyn Malherbe | MIT (`.claude/skills/short-editing/LICENSE-video-agent-skills`) |
| `bang-motion` | bangtutorial/bang-motion | MIT (`LICENSE` na pasta) |
| `motion-design` | LottieFiles/motion-design-skill | MIT (`LICENSE` na pasta) |
| `design-taste-frontend` | Leonxlnx/taste-skill | MIT (`LICENSE` na pasta) |
| `impeccable` e agentes `impeccable-*` | pbakaus/impeccable | Apache-2.0 (`LICENSES/Apache-2.0.txt`) |
| `rea-video` | JuneYaooo/rea-video | Apache-2.0 (`LICENSES/Apache-2.0.txt`) |
| `lemo-opuscar` | Lemo-Opuscar by Lemomo (LemoLab), https://github.com/lemomo-ai/lemo-opuscar, sem alterações | `SKILL.md`: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) (uso não comercial, com crédito); `scripts/setup.sh`: MIT. Detalhes em `LICENSE-lemo-opuscar.txt` na pasta |
| `whisper-ffmpeg` e este README | deste repositório | MIT |

Mudanças em relação aos originais: em `short-editing` foram acrescentados os pesos 400, 500 e 700 da fonte Poppins ao motor. O restante está como nos repositórios de origem.

Ficaram de fora de propósito: as skills do Remotion (o Remotion exige licença paga para empresas a partir de certo tamanho; veja remotion.dev).

Este repositório não tem fim comercial. A `lemo-opuscar` não pode ser vendida nem incluída em produto ou serviço comercial sem licença do autor; os filmes que você fizer com ela são seus.
