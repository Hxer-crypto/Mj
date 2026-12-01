# Documentação — como modificar o jogo

## 1. Instalar e executar
```bash
pip install -r requirements.txt
python main.py
```

## 2. Como o jogo funciona (visão geral)
`main.py` → cria `Game` → o `Game` mantém **uma cena ativa** e repete a cada quadro:
**eventos → update(dt) → draw → flip → controle de FPS**.
Trocar de tela = `self.game.change_scene(OutraCena(self.game))` (com fade automático).

Durante a partida (`GameScene`):
1. `Spawner` cria obstáculos/coletáveis acima da tela.
2. Todos caem (`update`) e são removidos ao "bater no chão" (nada acumula).
3. `pygame.sprite.spritecollide` detecta: jogador × coletável (pontos) e jogador × obstáculo (perde vida).
4. Ao atingir a meta de pontos, a fase avança; na meta final → vitória. Vidas 0 → game over.

## 3. Onde mudar cada coisa (tudo em `scripts/settings.py`)
| Quero mudar... | Constante |
|---|---|
| Velocidade do personagem | `PLAYER_SPEED` |
| Velocidade de queda dos obstáculos | `OBSTACLE_SPEED` (e `speed_mult` em cada fase) |
| Quantidade de objetos | `SPAWN_RATE` (2.0 = o dobro) ou `obstacle_interval` / `collectible_interval` da fase |
| Vidas iniciais | `INITIAL_LIVES` |
| Metas das fases | `PHASE_1_SCORE` ... `PHASE_5_SCORE` |
| Pontos dos itens | `STAR_POINTS`, `NOTE_POINTS`, `GOLDEN_STAR_POINTS` |
| Chance de cada item | `COLLECTIBLE_WEIGHTS` |
| Volume inicial | `DEFAULT_MUSIC_VOLUME`, `DEFAULT_SFX_VOLUME`, `DEFAULT_MASTER_VOLUME` (o jogador ajusta em Configurações) |
| Dificuldade dentro da fase | `RAMP_SECONDS`, `RAMP_SPEED_BONUS` |
| Moonwalk (3 s, recarga 7 s) | `MOONWALK_DURATION`, `MOONWALK_COOLDOWN`, `MOONWALK_BONUS`, `MOONWALK_SCORE_MULT` |

## 4. Adicionar um novo obstáculo
1. Coloque `meu_obstaculo.png` em `assets/images/obstacles/`.
2. Em `scripts/asset_manager.py`, em `IMAGE_FILES`, adicione:
   `"meu_obstaculo": ("obstacles/meu_obstaculo.png", (80, 80)),`
3. Em `scripts/obstacle.py`, em `Obstacle.KINDS`, adicione `"meu_obstaculo": dict(hitbox=(60, 60), speed=1.0)`
   (e, se quiser um movimento diferente, um `elif self.kind == "meu_obstaculo":` no `update`).
4. Em `settings.PHASES`, inclua `"meu_obstaculo"` na lista `obstacle_types` das fases desejadas.

## 5. Adicionar ou mudar uma fase
Em `settings.PHASES`, cada fase é um dicionário: `name`, `title` (música), `subtitle`, `goal` (pontuação TOTAL),
`background`, `music`, `skin` (figurino), `speed_mult`, `obstacle_interval`, `collectible_interval`, `max_obstacles`,
`obstacle_types`, `smoke`, `bg_beams`/`bg_colors` (raios de luz) e `crowd_sway`.
Para uma 6ª fase: copie um dicionário, crie o cenário (`stage_6` em `tools/gen_backgrounds.py`), o figurino (em `OUTFITS`
de `tools/gen_player.py` e na lista `SKINS`) e a música `stage_6_theme`. HUD, letreiro e vitória se adaptam sozinhos.

## 6. Figurinos (skins) e personagem
Cada figurino é um dicionário em `OUTFITS` (`tools/gen_player.py`), baseado nas fotos de referência: penteado (`hair`), chapéu (`hat`, `band`),
cores da jaqueta, camisa, calça, sapatos, luva e detalhes (`sparkle`, `buckles`, `arm_straps`, `pants_stripe`, `harness`, `kilt`, `cuff`, `gold_shoulders`, `halo`, `pocket`...). Edite as cores e rode
`python tools/generate_assets.py --images`. Para usar arte sua, substitua `assets/images/player/player_<skin>_<anim>.png`
(tiras horizontais de frames 160×160, fundo transparente): `idle` (6), `walk_left`/`walk_right` (6), `moonwalk` (6),
`hit` (3), `victory` (4).

## 7. Trocar o fundo
Cada fundo (`menu`, `stage_1` a `stage_5`) tem 4 camadas: `bg_<nome>_back.png` (1280×720), `_lights.png` e `_crowd.png` (1400×720,
transparentes — a largura extra permite o balanço/parallax) e `_floor.png` (1280×720).
Troque os PNGs mantendo nomes/tamanhos, ou edite as funções `stage_N()` de `tools/gen_backgrounds.py` e rode
`python tools/generate_assets.py --images`.

## 8. Trocar sons e músicas
Veja **`docs/AUDIOS.md`**: basta colocar o arquivo (`.wav`, `.ogg` ou `.mp3`) com o mesmo nome na pasta certa.
Registre tudo no `ASSETS_CREDITS.txt` e use só áudio próprio ou com licença adequada.

## 9. Adicionar uma fonte
Copie um `.ttf` com licença livre (ex.: fontes OFL do Google Fonts) para `assets/fonts/` com o nome
`main.ttf` (títulos/botões) e/ou `secondary.ttf` (textos pequenos) e registre em `ASSETS_CREDITS.txt`.

## 10. Testar
`python tools/smoke_test.py` (automático) e jogue manualmente usando a checklist do `README`/`docs/KANBAN.md`.
