# Botões Falantes

Controlador MIDI de três botões do [Bongarbit](https://www.instagram.com/bongarbit/), tocado sob o braço como um tambor falante. Precisa de um computador para soar.

![Os Botões Falantes entre os galhos de uma árvore](docs/fotos/botoes-falantes-na-arvore.jpg)
*Os Botões Falantes entre os galhos de uma árvore do Centro de Arte e Cultura Grupo Bongar - Guitinho da Xambá, em Olinda (foto de João Tragtenberg, 20/08/2024)*

![Ninho Brown e Netinho](docs/fotos/ninho-brown-e-netinho-praca-do-arsenal.jpg)
*Ninho Brown Xambá e Netinho da Xambá com o Agbaixo e os Botões Falantes, na Praça do Arsenal, no Recife (foto de Miguel Mendes, 28/01/2024)*

## Como funciona

- **Bater:** os piezos medem a força do toque, que vira a intensidade da nota (velocity de 60 a 127).
- **Apertar o corpo com o braço:** um sensor mede a distância entre as ripas e funciona como um sensor de pressão lateral, semelhante
  à tensão das cordas de um tambor falante. O aperto muda a altura do som (pitch bend).
- **Virar a página:** um botão com LED troca os três sons.

| Página | Botão 1 | Botão 2 | Botão 3 | LED |
|---|---|---|---|---|
| 1 | 60 | 61 | 62 | apagado |
| 2 | 63 | 64 | 65 | piscando rápido |
| 3 | 66 | 67 | 68 | aceso |

As mensagens saem no canal MIDI 10.

## Como construir a estrutura

O **[passo a passo ilustrado](docs/montagem/README.md)** tem sete etapas, com a lista de peças, parafusos e medidas. As medidas
de corte e furação estão nas pranchas:

| Coluna montada | Peças |
|---|---|
| ![Prancha 1](docs/desenhos/prancha-1-coluna-montada.png) | ![Prancha 2](docs/desenhos/prancha-2-pecas.png) |

## Eletrônica

A placa oficial é a **placa de ilha**, soldada à mão. O layout abre no [DIY Layout Creator](https://github.com/bancika/diy-layout-creator):
[arquivo .diy](Circuito/placa-de-ilha/botoes-falantes_v0_3.diy) · [PDF](Circuito/placa-de-ilha/botoes-falantes_v0_3.pdf)

![Layout da placa de ilha](Circuito/placa-de-ilha/botoes-falantes_v0_3.png)

| Pino do Pro Micro | Ligação |
|---|---|
| D2, D3, D4 | botões 1, 2 e 3, para o GND (pull-up interno) |
| A0 | três piezos em paralelo, com resistor de 1 MΩ e diodo 1N4148 |
| A3 | saída analógica do módulo TCRT5000 |
| D15 | botão vira-página, para o GND (pull-up interno) |
| A1 | LED do vira-página, com resistor de 220 Ω |
| TX | saída MIDI DIN, com dois resistores de 220 Ω (está na placa; este firmware só usa a USB) |

![Circuito](docs/desenhos/circuito.png)

A estrutura prevê dois suportes de sensor. O circuito e este firmware leem um só, no pino A3.

### Materiais da eletrônica

Arduino Pro Micro (ATmega32U4, 5 V, 16 MHz), 3 botões Sanwa de 24 mm, 1 botão R16-503 com LED, 3 piezos de 27 mm, módulo TCRT5000, placa de
ilha, diodo 1N4148, resistor de 1 MΩ e 3 resistores de 220 Ω. As peças da estrutura estão no passo a passo.

## Como gravar o firmware no Arduino

1. Instale o **Arduino IDE 1.8.x** (versão legado): <https://www.arduino.cc/en/software>.
2. Copie as pastas de `Arduino/libraries/` para a pasta `libraries` do Arduino.
3. Em `File > Preferences`, no campo *Additional Board Manager URLs*, ponha:
   `https://raw.githubusercontent.com/sparkfun/Arduino_Boards/main/IDE_Board_Manager/package_sparkfun_index.json`
4. Em `Tools > Board > Boards Manager`, instale **SparkFun AVR Boards**.
5. Escolha a placa **Arduino Pro Micro** e o processador **ATmega32U4 (5V, 16MHz)**.
6. Conecte o Arduino pela USB, escolha a porta em `Tools > Port` e abra `Arduino/botoesFalantes/botoesFalantes.ino`.
7. Clique em **Upload**.

Para testar cada parte sozinha, use `testeBotao`, `testePiezo` e `testeSensor`, na pasta `Arduino`.

### Ajustes

| Constante | O que muda |
|---|---|
| `sensibilidadePiezo` | quanto menor, mais fácil chegar à intensidade máxima |
| `velocityMinimo` | intensidade do toque mais fraco |
| `760, 100` no `map` do sensor | leituras com o corpo solto e apertado; confira com `testeSensor` |

## Som

A sessão do Ableton Live, de autoria de Miguel Mendes, está com os samples em [`Ableton Live/Botoes Falantes Project.zip`](Ableton%20Live/Botoes%20Falantes%20Project.zip): as três páginas de sons, nas notas 60 a 68.

1. Baixe o zip e descompacte. Não tire o arquivo `.als` da pasta, para o Live achar os samples.
2. Abra `Botoes Falantes.als` no **Ableton Live 12 Suite**. A sessão foi salva na versão 12.2.7 e usa o Sampler e o LFO do Max for Live.
3. A faixa recebe MIDI de qualquer entrada e canal.

Sem o Ableton, use qualquer programa que receba MIDI, no canal 10. O
[Bongarbit Sampler](https://github.com/bongarbit-org/bongarbit-sampler), em desenvolvimento, busca dispensar o computador.

## Quem fez

| O quê | Quem |
|---|---|
| Ideia, três botões e troca de página | Jota |
| Gesto do tambor falante | reconhecido por Ninho Brown Xambá no protótipo de papelão de Joãozinho Xambá |
| Mudar a altura pelo aperto | Jota sugeriu um potenciômetro; João Tragtenberg, o sensor de distância |
| Cano de PVC flexível | ideia de Tarta de Melo |
| Som e sessão do Ableton Live | Miguel Mendes |
| Trilhas da placa | soldadas pelo grupo da oficina |
| Eletrônica e programação | João Tragtenberg |

![Protótipos de papelão](docs/fotos/prototipos-de-papelao.jpg)
*Protótipos de papelão do Agbaixo e dos Botões Falantes (23/09/2023)*

![Agbaixo e Botões Falantes na Feira das Mulheres Pretas](docs/fotos/feira-das-mulheres-pretas.jpg)
*O Agbaixo e os Botões Falantes no encerramento da oficina, na Feira das Mulheres Pretas (14/10/2023)*

## Licença

Licença própria do Bongarbit, em [LICENSE](LICENSE). O instrumento nasceu dos conhecimentos do Quilombo Urbano da Xambá.
Quer usar ou se inspirar nele? Fale com a gente. Se ele te trouxer ganho financeiro, contribua com uma parte para o
Centro de Arte e Cultura Grupo Bongar - Guitinho da Xambá, em Olinda/PE.
