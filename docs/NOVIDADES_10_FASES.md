# Michael Jackson Moonwalk Challenge - 10 fases

## As 10 fases (cada uma com figurino, cenário de show e música própria)
| Fase | Música (arquivo no jogo) | Figurino (inspirado nas suas fotos) |
|---|---|---|
| 1 Billie Jean | stage_1_theme | jaqueta preta de lantejoulas, luva branca |
| 2 Thriller | stage_2_theme | jaqueta vermelha com listras pretas em V, calça vermelha |
| 3 Bad | stage_3_theme | couro preto com fivelas, calça com listra vermelha |
| 4 Smooth Criminal | stage_4_theme | terno creme, chapéu branco, gravata, braçadeira azul (poder: inclinação) |
| 5 Remember the Time | stage_5_theme | blusa dourada, saia egípcia, bracelete turquesa |
| 6 Jam | stage_6_theme | jaqueta militar preta com ombros dourados e uma manga branca |
| 7 Blood on the Dance Floor | stage_7_theme | terno e calça de couro vinho |
| 8 You Rock My World | stage_8_theme | terno marrom, chapéu, camisa coral |
| 9 Chicago | stage_9_theme | terno prateado de cristais, ombreiras com espinhos |
| 10 Blue Gangsta | stage_10_theme | terno dourado de brocado |

O boneco é o desenho simples de círculos e linhas (feito por mim) com as roupas das fotos: as fotos foram usadas só
como referência de roupa e cor (não são usadas no jogo).

## Músicas
Cada fase toca a SUA música. Coloque os arquivos em `meus_audios/` e rode `python tools/importar_audios.py`.
Ele reconhece o nome da música ou "fase 1" ... "fase 10". Enquanto uma fase não tiver arquivo, toca uma música
provisória (`music_fallback` em `PHASES`). O volume de cada uma fica em CONFIGURAÇÕES.

## Personagem
* Tamanho no jogo: `PIC_SIZE_BOOST` em `scripts/settings.py` (1.5 = 50% maior que o original).
* Roupas: dicionário `OUTFITS` em `tools/gen_player.py` (cores e acessórios). Para regenerar os desenhos:
  `python tools/generate_assets.py --images` (precisa do pygame).
* Animações: parado (nunca congela), andar, moonwalk, dano, vitória e inclinação (Smooth Criminal).

## Poder especial
Todas as fases usam o moonwalk, menos a 4 (Smooth Criminal): inclina 45°, não toma dano e atrai os itens de pontos
(ímã); depois de voltar fica protegido por 0,5 s. Ajustes em `settings.py` (`LEAN_*`). O som de cada poder tem
duração própria (`MOONWALK_SOUND_TIME`, `LEAN_SOUND_TIME`, `PHASE_CHANGE_SOUND_TIME`).

## Cenários
Os 10 cenários são shows (plateia com braços levantados, luzes e fumaça), sem texto. `python tools/gen_concert_backgrounds.py`
recria todos (cores e época de cada um na tabela `STAGES`).

## Rodar
* PC: dois cliques em `JOGAR.bat` ou `python main.py` na pasta do jogo.
