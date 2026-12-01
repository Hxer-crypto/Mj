# 🎤 Michael Jackson: Moonwalk Challenge

Jogo 2D de arcade musical feito do zero em **Python + Pygame**. Você controla um artista de palco
(personagem cartunesco original) que coleta estrelas e notas musicais, desvia de equipamentos de palco e
atravessa **10 fases cada vez mais difíceis**, cada uma com **figurino e cenário próprios**:

| Fase | Tema | Cenário | Figurino (baseado nas fotos de referência) |
|---|---|---|---|
| 1 | Billie Jean | palco Motown 25 | cabelo cacheado, jaqueta preta de lantejoulas, camisa prateada, luva branca brilhante, meia branca |
| 2 | Bad | Bad Tour | jaqueta preta com tiras e fivelas, camiseta branca, cinto marrom, calça com listra branca, meias brancas |
| 3 | Remember the Time | Egito antigo | cabelo longo, blusa dourada, peitoral dourado, saia plissada com painel colorido, botas, bracelete turquesa |
| 4 | You Rock My World | clube anos 40 / ao vivo | chapéu marrom de faixa listrada, terno marrom, camisa coral, lenço no bolso |
| 5 | Chicago (Xscape) | Chicago noturno com chuva | jaqueta preta com brilho "galáxia", ombros e painéis dourados, anel dourado na cabeça |
| 6 | Jam | palco de turnê | figurino Jam |
| 7 | Blood on the Dance Floor | palco vermelho | figurino Blood |
| 8 | You Rock My World | clube anos 40 | figurino YRMW |
| 9 | Chicago | Chicago noturno com chuva | figurino Chicago |
| 10 | Gangsta (Xscape) | palco final | figurino Gangsta |

Na troca de fase a música anterior **termina**, toca um som de transição (3,5 s) e, quando o letreiro "FASE X!" some,
entra a música da nova fase.

## Como instalar
```bash
# 1) (opcional) ambiente virtual
python -m venv .venv
.venv\Scripts\activate          # Windows   (Linux/Mac: source .venv/bin/activate)

# 2) dependências
pip install -r requirements.txt
```

## Como executar
```bash
python main.py
```
Os assets (imagens e sons) já vêm prontos na pasta `assets/`. Se algum sumir, recrie tudo com:
```bash
python tools/generate_assets.py
```

## Controles
| Tecla | Ação |
|---|---|
| ← → (ou A / D) | Mover |
| ESPAÇO | Moonwalk (bônus + pontos em dobro por 3 s; recarrega em 7 s) |
| ESC (ou P) | Pausar |
| ↑ ↓ ENTER / mouse | Navegar nos menus |
| TAB | Trocar de aba em Configurações |
| F11 | Tela cheia (a janela também pode ser redimensionada) |

## Configurações de áudio
Em **CONFIGURAÇÕES** há duas abas: **GERAL** (música/efeitos on-off, volume geral, **volume dos efeitos**, música do menu)
e **MÚSICA POR FASE** (um volume para a música de cada fase, com prévia). Os efeitos começam bem mais baixos que a música.
Para colocar as suas músicas: ponha os arquivos em `meus_audios/` e rode `python tools/importar_audios.py` (veja `docs/AUDIOS.md`).

## Regras
- Estrela **+10**, Nota musical **+20**, Estrela dourada **+50**, +1 ponto por segundo sobrevivido.
- Obstáculos (caixa de som, microfone, refletor) tiram **1 vida** (você começa com 3) e dão ~1,6 s de invencibilidade.
- As metas e a dificuldade aumentam ao longo das 10 fases; vencer a fase 10 conclui o jogo.
- A dificuldade sobe a cada fase (velocidade, quantidade de obstáculos e frequência) e também dentro de cada fase.
- O recorde é salvo em `highscore.json`.

## Estrutura do projeto
```
moonwalk-challenge/
├── main.py                  # só inicia o jogo
├── requirements.txt / README.md / .gitignore / ASSETS_CREDITS.txt
├── assets/                  # images/ (player, obstacles, collectibles, backgrounds, ui, effects)
│                            # sounds/ (music, sfx, ambience)   fonts/
├── scripts/
│   ├── settings.py          # TODAS as configurações (velocidade, metas, volume, fases...)
│   ├── game.py              # Game: janela, loop, transições (fade), recorde
│   ├── scenes.py            # Menu, ComoJogar, Config, Jogo, Pausa, GameOver, Vitória
│   ├── player.py            # personagem + Animation (spritesheet) + moonwalk
│   ├── obstacle.py          # speaker, microphone, stage_light
│   ├── collectible.py       # star, music note, golden star
│   ├── spawner.py           # criação justa de obstáculos e coletáveis
│   ├── background.py        # cenário em camadas (parallax) + raios de luz
│   ├── particles.py         # partículas, fumaça, textos flutuantes
│   ├── hud.py, button.py    # interface e botões (normal/hover/pressionado)
│   ├── asset_manager.py     # carrega tudo UMA vez; avisa se faltar arquivo
│   ├── audio_manager.py     # música, efeitos, volume, on/off, pausa
│   └── utils.py             # funções auxiliares e recorde
├── tools/
│   ├── generate_assets.py   # recria sprites, fundos e sons (gen_player.py = figurinos, gen_backgrounds.py = cenários)
│   └── smoke_test.py        # teste automático de todo o jogo
└── docs/                    # DOCUMENTACAO.md, AUDIOS.md, ASSETS.md, KANBAN.md, GITHUB.md, screenshots/
```

## Testes
```bash
python tools/smoke_test.py
```
Roda o jogo sem janela, percorre menu → configurações → as 10 fases → pausa → game over → vitória → reinício
e um robô jogando sozinho. Também salva capturas em `docs/screenshots/`.

## Créditos dos assets e licenças
**Todos os assets são originais**, gerados por código (`tools/`): sprites, fundos, sons e músicas.
Nenhum recurso externo foi usado por padrão (detalhes em `ASSETS_CREDITS.txt`). Se você trocar os áudios, registre-os lá. O código pode ser usado
livremente para fins de estudo.

## Autor / Versão
Autor: *(coloque seu nome e turma)* — Versão **1.0.0**
