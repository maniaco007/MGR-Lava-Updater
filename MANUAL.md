# Manual do MGR Lava Updater

**[English](MANUAL.en.md)** · [Voltar ao README](README.md) · [Paletas](docs/PALETAS.md)

Este manual cobre tudo, do zero: transformar o RP2040 em gravador, ligar os fios no Lava RGB e usar o programa para fazer o backup, escolher as paletas e gravar.

## 1. Antes de começar

### Material

| Item | Observação |
|---|---|
| Lava RGB **Ver 1.2** já instalado no console | A versão está escrita na placa ("Lava RGB Ver 1.2"); o FPGA é o Lattice LCMXO2-1200HC. Outras versões não foram testadas. |
| **RP2040-Zero** | Vira o gravador JTAG. O Raspberry Pi Pico também tem RP2040, mas o firmware dele ainda não foi testado e não é publicado. |
| Cabo USB-C **de dados** | Cabo só de carga não funciona: o PC não vê a placa. |
| 5 fios finos | Uns 15 cm cada. Fio de wire-wrap ou de cabo de rede (28–30 AWG) é o ideal. Se possível, cores diferentes. |
| Ferro de solda de ponta fina, estanho e fluxo | Os pads JTAG do Lava são pequenos. |
| Multímetro (opcional) | Para conferir os fios antes de ligar. |
| PC com Windows 10 ou 11 | |

### Cuidados

- **Solde com o console desligado e fora da tomada.** Ele só é ligado depois, para o backup e a gravação.
- **O pad VCC do Lava nunca é ligado.** O Lava é alimentado pelo console e o RP2040 pelo USB. Ligar o VCC junta as duas fontes.
- Faça o backup antes de gravar qualquer coisa. O programa não deixa gravar sem ele.

## 2. Transformar o RP2040 em gravador

O gravador usa o firmware **DirtyJTAG**. Baixe o `dirtyJtag-zero.uf2` na [página da última versão](https://github.com/maniaco007/MGR-Lava-Updater/releases/latest):

| Placa | Arquivo | Botão para entrar no modo de gravação |
|---|---|---|
| RP2040-Zero | `dirtyJtag-zero.uf2` | **BOOT** |

![RP2040-Zero: botão BOOT, pinos GP0 a GP3 e GND](docs/img/foto_rp2040_boot.jpg)

1. Com a placa **desligada do PC**, segure o botão **BOOT**.
2. Sem soltar o botão, ligue o cabo USB no PC. Solte o botão.
3. Aparece no Windows uma unidade de disco chamada **RPI-RP2**.
4. Arraste o `dirtyJtag-zero.uf2` para essa unidade.
5. A unidade some sozinha em alguns segundos: a placa reiniciou como gravador **DirtyJTAG**.

**Conferir:** no Gerenciador de Dispositivos do Windows aparece um dispositivo **DirtyJTAG**. Este DirtyJTAG é uma versão nossa que faz o Windows instalar o driver (WinUSB) sozinho, sem o Zadig.

**Se o programa não achar o gravador:** instale o driver à mão com o [Zadig](https://zadig.akeo.ie/): **Options → List All Devices → DirtyJTAG (Interface 0) → WinUSB → Install Driver**.

A gravação do `.uf2` só é feita uma vez. Depois disso, é só ligar a placa no USB.

## 3. Montagem: ligar o RP2040 no Lava

### Onde ficam os pads

No Lava RGB Ver 1.2 os pads JTAG ficam numa fileira ao lado do chip **U4**, marcados na placa: **TMS, TDI, TCK, TDO, GND, VCC**. O FPGA é o chip grande U7 (Lattice) ao lado.

![Pads JTAG do Lava antes da solda; o VCC não é ligado](docs/img/foto_lava_pads.jpg)

Depois da solda:

![Pads JTAG do Lava com os fios](docs/img/foto_lava_fios.jpg)

### Tabela de ligação

| Pad do Lava | RP2040-Zero | Cor no nosso kit |
|---|---|---|
| GND | GND | preto |
| TDI | GP0 | amarelo |
| TMS | GP1 | marrom |
| TCK | GP2 | laranja |
| TDO | GP3 | azul |
| VCC | **não ligar** | — |

![Ligação JTAG](docs/img/ligacao_jtag.png)

No RP2040-Zero, os pinos 0 a 3 ficam na fileira ao lado do conector USB-C, e o GND fica do outro lado, junto do 5V e do 3V3:

![RP2040-Zero com os fios](docs/img/foto_rp2040_fios.jpg)

### Passo a passo

1. Abra o console e localize o Lava e a fileira de pads JTAG.
2. Corte os 5 fios e descasque uns 2 mm de cada ponta. Estanhe as pontas.
3. Ponha um pouco de fluxo nos pads e solde um fio em cada pad: **TMS, TDI, TCK, TDO e GND**. Deixe o **VCC livre**.
4. Solde a outra ponta de cada fio no RP2040, seguindo a tabela.
5. Confira com o multímetro (opcional): continuidade de cada pad até o pino certo, e nenhum curto entre pads vizinhos.
6. Passe os fios por onde não sejam esmagados ao fechar o console, ou deixe o console aberto durante a atualização.

Dica: se pretende atualizar de novo no futuro, solde um conector pequeno no meio dos fios e deixe a parte do Lava dentro do console.

## 4. Abrir o programa

1. Baixe o `MGR_Lava_Updater.exe` na [página da última versão](https://github.com/maniaco007/MGR-Lava-Updater/releases/latest) e guarde numa pasta sua (Documentos, Área de Trabalho).
2. Abra o `MGR_Lava_Updater.exe`. Não precisa instalar nada.
3. Na primeira vez, o Windows pode mostrar **"O Windows protegeu o computador"**: o programa não tem assinatura digital paga. Clique em **Mais informações → Executar assim mesmo**.

O programa usa a pasta `Documentos\MGR Lava Updater`:

| Pasta | O que tem |
|---|---|
| `backups` | Os backups do firmware lido do kit (`flash_DATA_HORA.jed` e `.bin`). |
| `gerados` | Os `.jed` montados com as suas paletas, antes de gravar. |
| `paletas` | As paletas que você importou. |
| `logs` | Um registro por sessão, com tudo o que aconteceu. |
| `config.json` | Idioma, tema e a opção de verificar atualizações. |

## 5. A tela

![Tela do programa](docs/img/app_tela.png)

**No alto:**
- **Selo do kit:** "Kit não verificado" até a primeira leitura; depois "Kit conectado · LCMXO2-1200HC" ou "Kit não encontrado".
- **Aviso de nova versão:** aparece quando há atualização (veja a seção 10). Clique nele para ver as novidades.
- **Idioma:** Português ou English. A tela muda na hora e as suas escolhas continuam. Na primeira vez, o programa usa o idioma do Windows.
- **Tema:** Automático (segue o modo claro ou escuro do Windows), Escuro retrô, Claro ou Famicom.
- **Como ligar:** o diagrama e as fotos dos fios.
- **Mais:** Verificar atualizações, Verificar ao abrir o programa, Manual, Abrir pasta de trabalho, Ver registro desta sessão, Sobre.

**Passos:** 1 Backup, 2 Paletas, 3 Gravar. Cada um ganha um ✓ quando fica pronto. À direita, o botão **Fazer backup** e a linha que diz qual backup foi feito e qual firmware estava no kit.

**Paletas do seu kit:** as 4 posições, com a paleta de cada uma e as 64 cores dela. Clique numa posição para vê-la na cena.

**Cena:** um print de jogo repintado com a paleta da posição escolhida, para comparar antes de gravar. **Abrir print do seu jogo** troca a imagem (veja a seção 7).

**Rodapé:** **Gravar no kit**, a mensagem do que está acontecendo, a barra de progresso, **Abrir pasta** e **Ver registro**.

## 6. Backup do firmware atual

1. Ligue o RP2040 no USB do PC.
2. **Ligue o console.** É ele que alimenta o Lava. Pode deixar um jogo rodando.
3. Clique em **Fazer backup**.
4. O programa procura o kit, lê a flash do FPGA **duas vezes**, só leitura, e compara as duas leituras. Leva cerca de 30 segundos.
5. No fim, a linha ao lado do botão mostra o nome do backup e o firmware que estava no kit (por exemplo, `era MGR_Padrao_FCEUX_YUV_CXA_NTSC`). Se o firmware não for nenhum conhecido, aparece "firmware desconhecido": **guarde muito bem esse backup**, é a única cópia dele.

O backup é salvo em `Documentos\MGR Lava Updater\backups`:
- `flash_DATA_HORA.jed`: o firmware inteiro, no formato que o programa grava de volta.
- `flash_DATA_HORA.bin`: a cópia bruta da flash, incluindo a pequena memória de configurações (UFM).

Sem backup feito na sessão, o botão de gravar não grava. Faça um backup novo cada vez que abrir o programa para gravar.

## 7. Escolher as paletas

### Partir de um pronto

Em **Começar de um pronto**, escolha um dos firmwares prontos: as 4 posições se preenchem. A lista e a descrição de cada um estão em [docs/PALETAS.md](docs/PALETAS.md#firmwares-prontos-pasta-firmware).

### Montar o seu

Mude a paleta de qualquer posição (1 a 4). A posição 1 é a que aparece ao ligar; **Select+Cima** passa para a 2, a 3, a 4 e volta para a 1. A mesma paleta pode ir em mais de uma posição.

As 7 paletas que vêm no programa, com brilho, saturação e para que serve cada uma, estão em [docs/PALETAS.md](docs/PALETAS.md).

### Importar uma paleta

**Importar paleta .pal** acrescenta paletas de emuladores à lista. O programa aceita o `.pal` de NES de **192 bytes** (64 cores) ou de **1536 bytes** (64 cores com as combinações de ênfase; só as 64 primeiras vão para o kit) e recusa qualquer outro tamanho. Os detalhes, o que é recusado e os cuidados estão em [docs/PALETAS.md](docs/PALETAS.md#paletas-que-podem-ser-importadas).

### Ver as paletas num jogo seu

**Abrir print do seu jogo** carrega uma captura de tela do emulador (PNG, BMP, GIF ou JPG). Prints ampliados pelo emulador também servem: o programa volta a imagem ao tamanho do NES. Ele descobre qual cor do NES é cada pixel e repinta a imagem com a paleta da posição escolhida. Fica melhor com um print sem filtros (sem scanlines, sem suavização).

## 8. Gravar

1. Clique em **Gravar no kit**.
2. O programa monta o `.jed` com as 4 paletas (salvo em `gerados`) e **confere o arquivo**: checksums, modelo do FPGA e a configuração. Um arquivo que não passa é recusado e nada é gravado.
3. A confirmação mostra as 4 paletas e o nome do backup. Confirme.
4. A barra de progresso mostra as etapas: **Procurando o kit → Apagando a flash → Gravando → Conferindo**. Leva cerca de 1 minuto. **Não desligue o console nem tire o cabo.**
5. Quando aparecer **Gravado e conferido**, desligue o console e ligue de novo.

No controle 1, **Select+Cima** troca a paleta: 1 → 2 → 3 → 4 → 1.

Se a gravação falhar, o kit continua acessível pelo JTAG: grave de novo ou grave o backup.

## 9. Voltar ao firmware anterior

- **Ao firmware de antes:** clique em **Gravar um arquivo .jed (ex.: backup)** e escolha o seu `flash_….jed` da pasta `backups`. Como em toda gravação, é preciso ter feito um backup nesta sessão.
- **Ao firmware oficial de 2 paletas:** baixe um arquivo da pasta [`firmware/oficial_V1.12`](firmware/oficial_V1.12/) do repositório e grave com o mesmo botão.

O `.jed` do backup regrava o firmware inteiro, mas não a pequena memória de configurações (UFM). O firmware a recria sozinho; o conteúdo original dela fica guardado no `.bin`.

## 10. Atualizar o programa

Ao abrir, o programa confere no GitHub se saiu uma versão nova. Se saiu, aparece o aviso **⚠ Nova versão** no alto. Para conferir quando quiser: **Mais → Verificar atualizações…**. Para desligar a conferência automática: desmarque **Mais → Verificar ao abrir o programa**.

1. Clique no aviso para ver as novidades da versão.
2. **Baixar e atualizar** baixa o `.exe` novo e confere o **SHA-256** publicado na release. Arquivo que não confere é descartado.
3. Confirme. O programa fecha, troca o arquivo e abre de novo sozinho. O `.exe` anterior fica ao lado como `MGR_Lava_Updater.exe.anterior`; para voltar a ele, apague o novo e tire o `.anterior` do nome.

Os seus backups, paletas e configurações ficam em `Documentos` e não são tocados pela atualização. Se o programa estiver numa pasta sem permissão de escrita (como `Arquivos de Programas`), ele avisa: baixe o `.exe` pela página da release e guarde numa pasta sua.

## 11. Registro (log)

Cada vez que o programa abre, ele cria um arquivo em `Documentos\MGR Lava Updater\logs` com data e hora. Tudo vai para lá: a leitura do kit, os registros do FPGA, a conferência do arquivo, cada linha do gravador e os erros. **Ver registro** (no rodapé ou em **Mais**) abre o arquivo da sessão. Se precisar de ajuda, mande esse arquivo.

## 12. Problemas e soluções

| O que aparece | O que fazer |
|---|---|
| **Kit não encontrado** | Confira se o console está ligado, se o cabo USB é de dados, os 5 fios (principalmente o GND) e se nenhum fio está no pad errado. |
| O programa não acha o gravador, ou o RP2040 não aparece no Windows | Grave o `.uf2` de novo (seção 2). Se continuar, instale o driver pelo Zadig. Teste outro cabo USB. |
| **Duas leituras seguidas deram diferente** | Mau contato num fio. Refaça as soldas e tente de novo. Nada foi salvo. |
| **A flash veio toda em zero** | O FPGA não respondeu direito à leitura. Confira os fios; nada foi salvo. |
| **Arquivo recusado** | O `.jed` não passou na conferência (outro modelo de FPGA, arquivo corrompido ou de outro aparelho). Nada foi gravado. |
| **A gravação falhou** | Não desligue o console. Grave de novo; se não der, grave o backup. Mande o registro se repetir. |
| **Paleta inválida** ao importar | O arquivo não tem 192 nem 1536 bytes: não é um `.pal` de NES ([detalhes](docs/PALETAS.md#paletas-que-podem-ser-importadas)). |
| Select+Cima não troca a paleta | Use o **controle 1**. Confira se a gravação terminou com "Gravado e conferido" e se o console foi desligado e ligado depois. |
| "O Windows protegeu o computador" | **Mais informações → Executar assim mesmo** (seção 4). |
| Não foi possível verificar as atualizações | Sem internet ou o GitHub limitou as consultas. O programa funciona normalmente; tente mais tarde. |

---

Um projeto [Maniaco Game Room](https://www.maniacogameroom.com.br/)
