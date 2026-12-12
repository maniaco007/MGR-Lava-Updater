# MGR Lava Updater

Atualize o **Lava RGB Ver 1.2** (kit RGB para Famicom/NES) para o firmware de **4 paletas**, trocadas pelo controle com **Select+Cima**. O programa faz o **backup do firmware atual** antes de qualquer gravação, traz firmwares prontos e deixa você escolher as 4 paletas do seu kit.

**[English](README.en.md)** · [Manual completo](MANUAL.md) · [Paletas e recursos](docs/PALETAS.md)

## O que você precisa

- Lava RGB **Ver 1.2** instalado no console (a versão está escrita na placa: "Lava RGB Ver 1.2"; o FPGA é o Lattice LCMXO2-1200HC).
- Um **RP2040-Zero** para servir de gravador, e um cabo USB-C de dados.
- 5 fios e ferro de solda (ou garras) para os pads JTAG do Lava.
- Windows 10 ou 11.

## O que baixar

Na [página da última versão](https://github.com/maniaco007/MGR-Lava-Updater/releases/latest):

| Arquivo | Para quê |
|---|---|
| `MGR_Lava_Updater.exe` | O programa (não precisa instalar nada). Firmwares e paletas já vão dentro dele. |
| `dirtyJtag-zero.uf2` | Firmware do gravador para o **RP2040-Zero**. |
| `SHA256.txt` | Os hashes, para conferir o download. |

Neste repositório ficam também, para quem quiser os arquivos soltos:

| Pasta | O que tem |
|---|---|
| [`firmware/`](firmware/) | Firmwares de 4 paletas prontos ([lista](docs/PALETAS.md#firmwares-prontos-pasta-firmware)). |
| [`firmware/oficial_V1.12/`](firmware/oficial_V1.12/) | Firmwares oficiais V1.12 (2 paletas) do fabricante, para voltar ao original se quiser. |
| [`paletas/`](paletas/) | As 7 paletas, para usar em emuladores ou no programa. |

## Passo 1: transformar o RP2040 em gravador

1. Segure o botão **BOOT** do RP2040 e ligue o cabo USB no PC. Solte o botão: aparece uma unidade chamada **RPI-RP2**.
2. Arraste para ela o `dirtyJtag-zero.uf2`.
3. A unidade some e a placa vira o gravador **DirtyJTAG**. O Windows instala o driver sozinho (WinUSB); não precisa do Zadig.

Este dirtyJtag é uma versão nossa com o descritor que faz o Windows instalar o driver automaticamente. Se mesmo assim o programa não achar o gravador, use o [Zadig](https://zadig.akeo.ie/): Options → List All Devices → **DirtyJTAG (Interface 0)** → WinUSB → Install Driver.

## Passo 2: ligar os fios

Os pads JTAG ficam ao lado do chip U4, marcados TMS, TDI, TCK, TDO, GND e VCC.

![Ligação JTAG](docs/img/ligacao_jtag.png)

| Lava | RP2040-Zero | Cor no nosso kit |
|---|---|---|
| GND | GND | preto |
| TDI | GP0 | amarelo |
| TMS | GP1 | marrom |
| TCK | GP2 | laranja |
| TDO | GP3 | azul |
| VCC | **não ligar** | — |

![RP2040-Zero com os fios](docs/img/foto_rp2040_fios.jpg)
![Pads JTAG do Lava com os fios](docs/img/foto_lava_fios.jpg)

> **Não ligue o VCC.** O Lava é alimentado pelo console; o RP2040, pelo USB.

## A tela do programa

- **Idioma:** Português ou English (na primeira vez, o do Windows).
- **Atualização:** ao abrir, o programa confere no GitHub se há versão nova e avisa no alto; **Mais → Verificar atualizações…** confere na hora. Detalhes no [manual](MANUAL.md#10-atualizar-o-programa).
- **Tema:** Automático (segue o modo claro ou escuro do Windows), Escuro retrô, Claro ou Famicom. A escolha fica salva.
- **Paletas em cena:** a imagem à direita é repintada com a paleta da posição escolhida. **Abrir print do seu jogo** carrega uma captura de tela do seu emulador (PNG, BMP, GIF ou JPG; prints ampliados também servem).
- **Registro:** tudo o que acontece (leituras, conferência do arquivo, saída do gravador) vai para `Documentos\MGR Lava Updater\logs\`. O botão **Ver registro** abre o arquivo da sessão. Mande esse arquivo se precisar de ajuda.

## Passo 3: backup do firmware atual (obrigatório)

1. **Ligue o console** (é ele que alimenta o Lava). Pode deixar um jogo rodando.
2. Abra o `MGR_Lava_Updater.exe`.
3. Clique em **Fazer backup**. O programa procura o kit (o selo no alto mostra `LCMXO2-1200HC`), lê a flash duas vezes, só leitura, e salva em `Documentos\MGR Lava Updater\backups\flash_DATA_HORA.jed` (mais um `.bin`). Também diz qual firmware estava no kit.

**Guarde esse backup.** É com ele que você volta ao firmware de antes. Sem backup nesta sessão o botão de gravar fica bloqueado.

## Passo 4: escolher o firmware

- **Começar de um pronto:** escolha um firmware da lista e as 4 posições se preenchem.
- **Trocar posições:** mude a paleta de qualquer posição (1 a 4). **Importar paleta .pal** acrescenta paletas de emuladores. O `.jed` montado fica em `Documentos\MGR Lava Updater\gerados`.
- **Gravar um arquivo .jed:** grava um arquivo seu, por exemplo o **backup** para voltar ao firmware antigo.

## Passo 5: gravar

1. Clique em **Gravar no kit**. O programa confere o arquivo (checksums, modelo do FPGA, configuração) e recusa qualquer um que não passe.
2. Confirme. A gravação com verificação leva cerca de 1 minuto. **Não desligue o console nem tire o cabo.**
3. Quando aparecer **Gravado e conferido**, desligue e ligue o console.

Se a gravação falhar, o kit continua regravável pelo JTAG: grave de novo ou grave o backup.

## Usando

No controle 1, **Select+Cima** troca a paleta: 1 → 2 → 3 → 4 → 1. Descrição de cada paleta em [docs/PALETAS.md](docs/PALETAS.md).

## Voltar ao firmware anterior

**Gravar um arquivo .jed (ex.: backup)** → o seu `flash_….jed` da pasta `backups`. Para voltar ao firmware oficial de 2 paletas, use um arquivo de `firmware/oficial_V1.12/` (o `V1.12_FCEUX_NTSC.jed` era o do nosso kit).

O backup `.jed` regrava todo o firmware, mas não a pequena memória de configurações (UFM), que o firmware recria sozinho. O conteúdo completo dela fica no `.bin`.

## Perguntas

- **Serve no Lava RGB 2.0 ou na Ver 1.1?** Não testamos. O programa foi feito e testado na **Ver 1.2**.
- **Posso estragar o kit?** A gravação só acontece depois do backup e da conferência do arquivo. Se algo falhar no meio, o FPGA continua acessível pelo JTAG para gravar de novo.
- **E o reset pelo controle (Select+A)?** No nosso Twin Famicom o firmware 4RGB não gerou pulso de reset. Ver [docs/PALETAS.md](docs/PALETAS.md#recursos-do-firmware-4rgb).

## Créditos e licenças

- Firmware base 4RGB e firmwares V1.12: fabricante do Lava RGB ([lava-fc.top](https://www.lava-fc.top/en/LavaRGBKit)). O MGR Lava Updater só troca as tabelas de cor.
- Paleta Digital Prime: FirebrandX.
- Os textos das licenças estão na pasta [`licencas`](licencas/) do repositório.
- Gravação: [openFPGALoader](https://github.com/trabucayre/openFPGALoader) (Apache-2.0). Gravador: [pico-dirtyJtag](https://github.com/phdussud/pico-dirtyJtag) com patch WinUSB nosso.

---

Um projeto [Maniaco Game Room](https://www.maniacogameroom.com.br/)
