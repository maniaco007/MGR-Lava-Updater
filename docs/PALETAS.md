# Paletas do MGR Lava Updater

**[English](PALETAS.en.md)** · [Manual](../MANUAL.md) · [Voltar ao README](../README.md)

O firmware **4RGB** do Lava RGB Ver 1.2 guarda **4 paletas**. No controle 1, **Select+Cima** passa para a próxima: 1 → 2 → 3 → 4 → 1.

Números medidos nos próprios arquivos `.pal` (média das 52 cores usáveis): **brilho** de 0 a 255 e **saturação** em %.

| Paleta | Brilho | Saturação | Como é |
|---|---|---|---|
| ![](img/FCEUX.png) **FCEUX** | 134 | 68 % | A paleta padrão do emulador FCEUX. Equilibrada, boa referência para comparar as outras. |
| ![](img/YUV.png) **YUV** | 134 | 66 % | Cores calculadas como um decodificador YUV de TV. Parecida com a FCEUX, com vermelhos e verdes mais suaves. |
| ![](img/CXA.png) **CXA** | 126 | 71 % | Imita o decodificador Sony CXA2025AS de TVs Sony. Azuis e vermelhos fortes, cinzas mais escuros. |
| ![](img/NTSC.png) **NTSC** | 117 | 70 % | A mais escura. Tons fechados, como um console NTSC no vídeo composto de uma TV de tubo. |
| ![](img/PAL.png) **PAL** | 136 | 67 % | Cores dos consoles PAL (Europa). Clara, com o azul puxando para o roxo. |
| ![](img/PC10.png) **PC10** | 139 | 76 % | Paleta RGB do PPU 2C03 da PlayChoice-10 (arcade). A mais clara e a mais saturada, com vermelho puro; alguns jogos ficam com cores bem "duras". |
| ![](img/4RGB_pos1.png) **Digital Prime (FirebrandX)** | 125 | 62 % | Paleta de FirebrandX feita para lembrar o console real. A menos saturada, de aspecto natural. Veio na posição 2 do 4RGB original; a identificação foi por comparação de cores (arredondada para 6 bits por canal). |

Origem: FCEUX, YUV, CXA, NTSC, PAL e PC10 foram extraídas dos firmwares oficiais V1.12 do fabricante; a Digital Prime, do firmware 4RGB.

## Firmwares prontos (pasta `firmware/`)

| Arquivo | Paleta 1 | 2 | 3 | 4 | Para quem |
|---|---|---|---|---|---|
| `MGR_Padrao_FCEUX_YUV_CXA_NTSC.jed` | FCEUX | YUV | CXA | NTSC | O que usamos no nosso kit: do equilibrado ao escuro. |
| `Original_4RGB_FCEUX_DigitalPrime_PAL_PC10.jed` | FCEUX | Digital Prime | PAL | PC10 | O 4RGB como veio do fabricante, sem mudanças. |
| `Classico_NTSC_FCEUX_CXA_PC10.jed` | NTSC | FCEUX | CXA | PC10 | Começa no visual de TV de tubo. |
| `Vivas_PC10_DigitalPrime_FCEUX_YUV.jed` | PC10 | Digital Prime | FCEUX | YUV | Começa na mais viva e alterna com as naturais. |
| `Europa_PAL_NTSC_FCEUX_CXA.jed` | PAL | NTSC | FCEUX | CXA | Para quem cresceu com console PAL. |

## Paletas que podem ser importadas

O botão **Importar paleta .pal** aceita o formato `.pal` de NES usado pelos emuladores. O programa olha o **tamanho exato** do arquivo:

| Tamanho do arquivo | O que é | O que vai para o kit |
|---|---|---|
| **192 bytes** | 64 cores, 3 bytes cada (vermelho, verde, azul, de 0 a 255), na ordem dos índices do NES: `$00` a `$3F`. É o `.pal` comum. | As 64 cores. |
| **1536 bytes** | 8 blocos de 64 cores: o primeiro é a paleta normal e os outros 7 são as combinações de **ênfase de cor** (os bits do registrador `$2001` que alguns jogos usam para escurecer ou tingir a tela). | Só o primeiro bloco (as 64 cores sem ênfase). |

**Recusados** (o programa avisa e não importa): qualquer outro tamanho. Isso inclui paletas de outros consoles, a paleta `.act` do Photoshop (768 ou 772 bytes), a `.gpl` do GIMP (texto) e a `.pal` do Windows (formato RIFF).

De onde tirar paletas: emuladores e pacotes que gravam o `.pal` de NES (por exemplo FCEUX, Mesen, Nestopia e os pacotes de paletas do FirebrandX). Se o emulador oferecer as duas opções, as duas servem.

Cuidados:

- O programa confere só o tamanho, não as cores. Um arquivo de 192 bytes que não seja paleta de NES entra e mostra cores sem sentido: confira na cena à direita antes de gravar.
- O nome que aparece na lista é o nome do arquivo (`Smooth.pal` vira **Smooth**). Um arquivo com o mesmo nome de uma paleta que já vem no programa (`FCEUX.pal`, por exemplo) **substitui** a que vem no programa: use outro nome.
- As paletas importadas ficam em `Documentos\MGR Lava Updater\paletas`. Para tirar uma da lista, apague o arquivo dessa pasta e abra o programa de novo.
- O kit guarda cada cor com os 8 bits de cada canal, como estão no arquivo: o programa não arredonda nada. Quantos desses bits o Lava usa na saída de vídeo não foi medido.
- A tabela do kit tem só 64 cores, por isso as 7 combinações de ênfase de um arquivo de 1536 bytes não são gravadas. Como o firmware do Lava mostra a ênfase nos jogos que a usam não foi medido.

## Recursos do firmware 4RGB

- 4 paletas trocadas pelo controle 1 com **Select+Cima** (testado no nosso kit em 09/12/2026).
- Só 4 posições: a memória tem espaço para 8, mas o firmware percorre só as 4 primeiras (medido).
- Base: firmware 4RGB do fabricante do Lava RGB, compilado em 20/02/2024. O MGR Lava Updater só troca as tabelas de cor e refaz os checksums; a lógica é a original.
- **Não confirmado:** se a paleta escolhida continua depois de desligar o console, e se há reset pelo controle (Select+A). No nosso Twin Famicom não houve pulso de reset.

---

Um projeto [Maniaco Game Room](https://www.maniacogameroom.com.br/)
