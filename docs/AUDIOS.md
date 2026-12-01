# Como trocar as músicas e os sons

## O jeito mais fácil (script)
1. Coloque seus arquivos na pasta `meus_audios/` com uma palavra-chave no nome (ex.: `billie_jean.mp3`, `thriller.mp3`, `bad.mp3`, `smooth_criminal.mp3`, `remember_the_time.mp3`, `jam.mp3`, `blood.mp3`, `you_rock_my_world.mp3`, `chicago.mp3`, `blue_gangsta.mp3` ou `menu.mp3`).
2. Rode `python tools/importar_audios.py`. Ele copia tudo para o lugar certo com o nome que o jogo espera.
3. Ajuste o volume de cada música em **Configurações > Música por fase**.

## Como funciona por baixo
Os áudios que vêm no projeto são **provisórios e originais** (sintetizados por código), feitos para você
substituir pelos seus. É só colocar o arquivo novo na pasta certa **com o mesmo nome**.

O jogo aceita **`.wav`, `.ogg` ou `.mp3`**: use o nome abaixo sem se preocupar com a extensão.
Se existir mais de um arquivo com o mesmo nome (ex.: `stage_1_theme.wav` e `stage_1_theme.mp3`), o jogo usa o **mais recente**.
Não precisa mexer no código.

## Músicas (`assets/sounds/music/`) — tocam em loop
| Fase | Tema | Nome do arquivo |
|---|---|---|
| Menu | — | `menu_theme` |
| Fase 1 | Billie Jean — Motown 25 | `stage_1_theme` |
| Fase 2 | Thriller | `stage_2_theme` |
| Fase 3 | Bad — Bad Tour | `stage_3_theme` |
| Fase 4 | Smooth Criminal | `stage_4_theme` |
| Fase 5 | Remember the Time | `stage_5_theme` |
| Fase 6 | Jam | `stage_6_theme` |
| Fase 7 | Blood on the Dance Floor | `stage_7_theme` |
| Fase 8 | You Rock My World | `stage_8_theme` |
| Fase 9 | Chicago (Xscape) | `stage_9_theme` |
| Fase 10 | Blue Gangsta | `stage_10_theme` |

Exemplo: `assets/sounds/music/stage_2_theme.mp3` toca na Fase 2 e `stage_10_theme.mp3` na Fase 10.

## Efeitos (`assets/sounds/sfx/`) e ambiente (`assets/sounds/ambience/`)
Cada efeito dura só o tempo do que acontece na tela (máximo 4 s):

| Arquivo | Quando toca | Duração |
|---|---|---|
| `collect_star` / `collect_note` / `collect_golden` | pegar estrela / nota / estrela dourada | 0,9 s / 1 s / 1,5 s |
| `hit` | levar dano | 1 s |
| `button` | clicar em botão | 0,25 s |
| `moonwalk` | ativar o moonwalk | 3 s (= `MOONWALK_DURATION`) |
| `phase_change` | trocar de fase | 3,5 s |
| `victory` / `game_over` | fim de jogo | 4 s / 3,5 s |
| `crowd` | murmúrio do público (loop) | 4 s |

Se trocar o som do moonwalk por um de outra duração, ajuste `MOONWALK_DURATION` em `scripts/settings.py` para o mesmo valor.
A troca de músicas entre fases (fade out + delay) é controlada por `PHASE_MUSIC_DELAY`.

## Volume
- **CONFIGURAÇÕES → aba GERAL:** música ON/OFF, efeitos ON/OFF, volume geral, **volume dos efeitos** e volume da música do menu.
- **CONFIGURAÇÕES → aba MÚSICA POR FASE:** um volume para a música de **cada fase**. Ao mexer na barra, a
  música da fase toca para você ouvir.
- Tudo fica salvo em `user_settings.json` (para voltar ao padrão, apague esse arquivo).
- Padrões iniciais em `scripts/settings.py`: `DEFAULT_MUSIC_VOLUME` (0.80), `DEFAULT_SFX_VOLUME` (0.30, bem mais baixo que a música),
  `DEFAULT_MASTER_VOLUME`.

## Direitos autorais (importante)
- Músicas e gravações originais do artista são protegidas. Usar em **trabalho de aula, só no seu computador**, é uma coisa;
  **publicar** (GitHub público, YouTube, site, loja) exige licença. Se for publicar, use trilhas próprias ou royalty-free.
- Sempre registre o que você adicionar no `ASSETS_CREDITS.txt` (nome, autor, site/URL, licença, data).
- **Não rode `python tools/generate_assets.py` sem `--images`** depois de trocar os sons: ele recria os áudios provisórios
  e pode sobrescrever os seus. Para recriar só as imagens: `python tools/generate_assets.py --images`.
