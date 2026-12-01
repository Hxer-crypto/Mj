# Lista de assets (especificações)

Todos gerados por `tools/generate_assets.py` (criação própria, sem direitos de terceiros).

## Imagens
| Arquivo | Formato | Frames | Tamanho |
|---|---|---|---|
| player/player_`<skin>`_idle.png | PNG transparente | 6 | 160×160 por frame (tira 960×160) |
| player/player_`<skin>`_walk_right.png / walk_left.png | PNG transparente | 6 | 160×160 por frame |
| player/player_`<skin>`_moonwalk.png | PNG transparente | 6 | 160×160 por frame |
| player/player_`<skin>`_hit.png | PNG transparente | 3 | 160×160 por frame |
| player/player_`<skin>`_victory.png | PNG transparente | 4 | 160×160 por frame |
| player/player_`<skin>`_spritesheet.png | PNG transparente | 5 linhas × 6 col. | 960×800 (referência) |

`<skin>` = `billie_jean` (fase 1), `bad` (2), `remember` (3), `yrmw` (4), `chicago` (5).
| collectibles/star.png, note.png, golden_star.png | PNG transparente | 1 (animado por código) | 64×64 |
| paparazzi, tabloid, fireworks | Pixel art procedural | 1 | Drawn by game code |
| ui/heart.png, heart_empty.png, icon_hit.png | PNG transparente | 1 | 44×44 / 48×48 |
| effects/glow.png (aditivo), smoke.png | PNG | 1 | 128×128 |
| backgrounds/bg_{menu,stage_1..stage_5}_{back,lights,crowd,floor}.png | PNG | camadas | 1280×720 (lights/crowd 1400×720) |
| backgrounds/bg_front.png | PNG transparente | vinheta | 1280×720 |

## Sons (todos WAV mono 22,05 kHz, sintetizados — licença: criação própria)
| Arquivo | Tipo | Duração | Função |
|---|---|---|---|
| sfx/collect_star.wav | SFX | 0,9 s | coleta da estrela |
| sfx/collect_note.wav | SFX | 1 s | coleta da nota |
| sfx/collect_golden.wav | SFX | 1,5 s | coleta da estrela dourada |
| sfx/hit.wav | SFX | 1 s | dano |
| sfx/button.wav | SFX | 0,25 s | clique/botão |
| sfx/phase_change.wav | SFX | 3,5 s | troca de fase |
| sfx/victory.wav | SFX | 4 s | vitória |
| sfx/game_over.wav | SFX | 3,5 s | game over |
| sfx/moonwalk.wav | SFX | 3 s | ativação do moonwalk |
| ambience/crowd.wav | Ambiente (loop) | 4 s | murmúrio do público |
| music/menu_theme.wav | Música (loop) | ~21 s | menu |
| music/stage_1_theme … stage_10_theme | Música (loop) | fases 1 a 10 (veja `docs/AUDIOS.md`) |

## Prompts (opcional) — para trocar a arte por ilustrações geradas por IA
Estilo comum: *"cartoon 2D flat illustration, bold dark outlines, stage-show theme, transparent background, consistent style"*.
- **player (por fase)**: "cartoon pop stage performer, natural cartoon proportions (not muscular), facing right, full body, {figurino},
  {idle | walking | moonwalk with one heel raised | hit reaction with X eyes | victory with both arms up}, 160x160 per frame, {N} frames in a horizontal strip".
  Figurinos: Fase 1 black sequined jacket, black fedora, single white glove, white socks · Fase 2 all black with silver buckles and straps, black boots ·
  Fase 3 ancient Egyptian pharaoh look, white linen, gold collar, striped headdress · Fase 4 elegant black suit, white shirt, red tie, fedora with gold band ·
  Fase 5 1930s grey pinstripe suit, red tie, brimmed hat.
- **collectibles / obstáculos**: veja os tamanhos na tabela acima.
- **fundos** (1280×720, sem personagens no centro): Motown 25 (palco escuro com letreiro de lâmpadas), Bad Tour (torres de aço, luzes vermelhas),
  Egito (templo, colunas, pirâmides ao pôr do sol), clube anos 40 (cortina vermelha, art déco), Chicago noturno (skyline, chuva, trem elevado).
