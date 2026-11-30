# STENOGRAMA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · **Português** · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Transcrição de áudio longa, diretamente no navegador. Um único ficheiro HTML, sem conta, sem servidor, sem marca d'água. O teu ficheiro de áudio não sai do dispositivo; apenas o modelo Whisper é descarregado uma única vez.

Feito com Claude para Alexio, no espírito «sem fronteiras» / trade-free.

**A aplicação online (após ativar o GitHub Pages):** https://chiuta.github.io/stenograma/

## O que faz

- Transcreve ficheiros de áudio longos com **Whisper local** (WebGPU quando o navegador o tem, caso contrário processador/WASM).
- **MP3 e WAV são lidos por blocos**, pelo que a duração não é limitada pela memória. Os outros formatos (M4A, OGG/Opus, MP4, FLAC) são descodificados por inteiro (recomendado até cerca de 90 minutos).
- Corta cada fatia numa **pausa**, para não partir palavras. O progresso é guardado no navegador: podes parar e **retomar** o mesmo ficheiro.
- Editor na página: clica num tempo para ouvir o local, corrige o texto diretamente.
- Elimina as frases-fantasma típicas do Whisper («Obrigado por assistir») e os ciclos de repetições (opcional).
- Exportação: **.txt** (com ou sem marcas de tempo), **.srt**, **.vtt**, **.docx**, cópia para a área de transferência.
- Interface em **romeno, inglês, francês, alemão, espanhol, italiano e húngaro**; o idioma falado segue o idioma da interface, mas pode ser alterado.
- **PWA**: instala-se e funciona offline (a aplicação e a biblioteca; o modelo fica na cache do navegador após o primeiro descarregamento).

## Modelos

| Modelo | Tamanho | Notas |
| --- | --- | --- |
| tiny | ~40 MB | rápido, qualidade fraca |
| base | ~80 MB | equilibrado |
| small | ~250 MB | recomendado |
| large-v3-turbo | ~0,8 GB | o melhor; apenas com WebGPU |

No processador (WASM) a transcrição pode demorar várias vezes a duração do áudio; com WebGPU costuma ser mais rápida do que o tempo real.

## Instalação

- **Simples:** abre `index.html` com duplo clique (no Chrome/Edge). Funciona também assim; a PWA, porém, exige HTTPS.
- **PWA / GitHub Pages:** Settings › Pages › Deploy from a branch › `main` / `(root)`.
- **Local com servidor:** `node tests/serve.js` e abre o endereço apresentado.

## Limites

- O Safari não descodifica Opus (o formato das mensagens de voz do WhatsApp `.opus`/`.ogg`); converte para MP3 ou WAV.
- Os ficheiros que não são MP3/WAV são descodificados por inteiro em memória; acima de 600 MB a aplicação pede a conversão.
- Enquanto trabalha, mantém o separador aberto e o ecrã ligado (a aplicação pede um «wake lock» onde o navegador o oferece).
- As palavras raras, os nomes próprios e as siglas corrigem-se à mão; o Whisper erra.

## Dependências externas e verificação

Carregadas a partir do jsDelivr, apenas na primeira utilização da transcrição: `@huggingface/transformers@3.7.6` (transformers.js, Apache-2.0), com o runtime ONNX. A aplicação verifica a impressão digital **SHA-384** da biblioteca antes da importação; se não coincidir, para. Os modelos Whisper (OpenAI, MIT; conversões ONNX do Hugging Face) são descarregados do Hugging Face. A política CSP da página restringe os scripts à página, ao jsDelivr e a `blob:`.

## Estado

Testado automaticamente (`npm test`, em CI no Ubuntu 26.04 com o Node.js mais recente): a indexação de MP3 (MPEG-1/2, ID3, rejeição de ruído), a leitura de WAV em vários formatos, a escolha dos pontos de corte, a limpeza dos segmentos, as exportações (incluindo um .docx válido), as chaves e os marcadores de todos os idiomas e, num Chromium real: PWA + offline, mudança de idioma, transcrição por fatias e exportações.

**Não testado:** o Whisper real (os modelos não puderam ser descarregados no ambiente de desenvolvimento; os testes usam um motor simulado), os nomes exatos dos modelos ONNX e as opções WebGPU, Safari/iOS, a velocidade em dispositivos reais. Se algo não funcionar, usa o botão «Copiar detalhes para suporte».

## Desenvolvimento

```
npm install
CHROME_PATH=/usr/bin/google-chrome npm test   # CHROME_PATH e opțional dacă ai rulat `npx playwright install chromium`
```

A aplicação está inteiramente em `index.html`; `sw.js` e `manifest.webmanifest` servem apenas para a PWA.

## Licença

MIT — ver `LICENSE`.
