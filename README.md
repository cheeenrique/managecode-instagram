# Manage Code · Instagram

Fila de posts semanais do @managecode, publicados pela API oficial do Instagram às terças e quintas às 11h40 (só publica nos dias que estão na agenda) (horário de Brasília).

| Data | Post | Tema | Onde está a arte |
|---|---|---|---|
| ter 01/12/2026 | post-10 | Quanto custa uma tarefa manual? | JPG no repo · Canva DAHb4AypOS0 |
| qui 03/12/2026 | reel-portfolio-1 | Reel: portfólio "Do desktop ao celular" | posts/reel-portfolio-1/video.mp4 |
| ter 08/12/2026 | post-11 | 5 perguntas antes de contratar | JPG no repo · Canva DAHb4F14VIM |
| qui 10/12/2026 | post-extra-10dez | Quanto custa um agendamento perdido? | JPG no repo · Canva a criar |
| ter 15/12/2026 | post-12 | Checklist de fim de ano | JPG no repo · Canva DAHb4LFMf74 |
| qui 17/12/2026 | reel-portfolio-2 | Reel: portfólio "Mosaico" | posts/reel-portfolio-2/video.mp4 |
| ter 22/12/2026 | post-13 | Planejando 2027 | JPG no repo · Canva DAHb4JzTvFI |
| ter 29/12/2026 | post-14 | Sistema pronto ou sob medida? | JPG no repo · Canva DAHb4Kprzz8 |
| qui 31/12/2026 | ano-novo-2027 | Feliz Ano Novo | JPG no repo · Canva DAHb4NUV6Lg |
| ter 05/01/2027 | post-15 | 3 mitos sobre IA no WhatsApp | JPG no repo · Canva DAHb4B0Vo10 |

Os posts 01 a 09 já foram publicados (o 09 em 24/11/2026) e ficam aqui só como arquivo.

**Notas (revisão de 06/12/2026):**
- O post-06 ("Prazer, eu sou o Carlos") foi desconsiderado e não entra na fila nem na contagem.
- O Natal 2026 (24/12) sai do feed e vira story: a arte precisa ser reexportada no Canva em 1080×1920 (a atual é 1080×1350, de feed) e publicada com `publicar.py --story posts/natal-2026/story.jpg`.
- As legendas dos posts 16 (07/01/2027, ConeCare) e 17 (12/01/2027, 3 erros ao contratar um sistema) já estão em `posts/post-16/legenda.txt` e `posts/post-17/legenda.txt`, mas as datas **não** entram na `agenda.json` enquanto as artes `01.jpg`–`06.jpg` (1080×1350) não existirem no repo. O post-16 ainda precisa do número real com autorização do cliente — a legenda traz o espaço `[PREENCHER COM AUTORIZAÇÃO DO CLIENTE]`.
- O início do reel-portfolio-2 precisa ser reeditado: texto na tela nos 3 primeiros segundos ("4 empresas, 4 rotinas diferentes. 1 erro que todas evitavam: começar pela ferramenta.").
- Legendas revisadas em 06/12/2026: sem "link na bio" e sem "salve este post"; o CTA passou a ser por direct com a palavra DIAGNÓSTICO ou marcação de alguém.

As artes foram exportadas do Canva em 24/11/2026 e estão em `posts/<post>/NN.jpg`; `canva_origem` na agenda aponta o design de origem. Se editar uma arte no Canva, exporte de novo e substitua os JPGs aqui, senão a versão antiga é a que sai.

Para adicionar um post: crie `posts/post-16/` com `01.jpg`, `02.jpg`… (1080×1350) e `legenda.txt`, e acrescente a data em `agenda.json`.

```bash
IG_TOKEN=<redacted>
IG_TOKEN=<redacted>
```

O token nunca fica neste repositório.
