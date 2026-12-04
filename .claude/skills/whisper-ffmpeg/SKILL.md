---
name: whisper-ffmpeg
description: Transcreve áudio ou vídeo em português direto pelo FFmpeg (filtro whisper, disponível desde o FFmpeg 8.0), gerando SRT, texto ou JSON, sem programa extra. Use quando pedirem transcrição, legenda (SRT), "o que foi falado" num vídeo bruto, ou para conferir uma narração contra o roteiro. Para legendas palavra a palavra de Reels, continuar com a skill short-editing (whisper-cli com DTW).
---

# Whisper pelo FFmpeg

O FFmpeg desta máquina (9.1, `Gyan.FFmpeg` completo) já traz o filtro `whisper` (whisper.cpp embutido). Conferir: `ffmpeg -hide_banner -filters | Select-String whisper`.

- Modelo: `%LOCALAPPDATA%\whisper-cpp\ggml-large-v3-turbo-q5_0.bin` (o mesmo da short-editing).
- Num shell aberto antes da instalação do FFmpeg, recarregar o PATH:
  `$env:Path = [Environment]::GetEnvironmentVariable('Path','Machine') + ';' + [Environment]::GetEnvironmentVariable('Path','User')`

## Comando

O valor de `model` e de `destination` passa pelo analisador de filtros: `C:\...` quebra por causa dos dois-pontos e das barras. **Usar caminhos relativos**: copiar o modelo para a pasta de trabalho (ou rodar de dentro de uma pasta que o contenha) e gravar a saída ali.

```powershell
Copy-Item "$env:LOCALAPPDATA\whisper-cpp\ggml-large-v3-turbo-q5_0.bin" .\m.bin
ffmpeg -hide_banner -loglevel error -y -i "entrada.mp4" -vn `
  -af "aresample=16000,pan=mono|c0=c0,whisper=model=m.bin:language=pt:queue=20:destination=saida.srt:format=srt" `
  -f null -
Remove-Item .\m.bin
```

- `format`: `srt`, `text` ou `json`.
- `queue`: segundos de áudio por bloco. 20 dá frases inteiras; valores pequenos (3, o padrão) cortam frases no meio e erram mais.
- `max_len=N`: limita os caracteres de cada trecho (legendas curtas).
- `language=pt` sempre; no automático ele pode errar o idioma em trechos com ruído.
- `destination` não sobrescreve: apagar o arquivo antigo antes de rodar de novo.
- Áudio de WhatsApp com buraco no início: pôr `aresample=async=1:first_pts=0` antes.
- Velocidade medida (30/11/2026): 20 s de áudio em 23 s, com a carga do modelo incluída.

## Limites

- Os tempos são por trecho, não por palavra. Legenda palavra a palavra: `whisper-cli` da short-editing (`-ml 1 -sow -oj`, com `-nfa --dtw` para tempos firmes).
- Revisar o texto à mão: siglas, números, nomes próprios e termos técnicos saem errados (ex.: "CEAGESP" saiu "CEA GESP").
- Não rodar junto com render ou captura: os dois ficam lentos.
