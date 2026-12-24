🇧🇷 Português · [🇺🇸 English](README.en.md)

# Brisa Cobrinha

<p align="center"><img src="docs/tela.png" width="80%" alt="Captura de tela no tablet"></p>

**O jogo da cobrinha, feito para o dedo.** Coma, cresça e não bata em si mesma: a velocidade sobe com o tamanho e o
recorde fica guardado.

Escrito em C com cairo e Xlib para o tablet do **[Brisa OS](https://github.com/Brisa-OS/brisa-os)** (1 núcleo a 1 GHz,
512 MB de RAM, tela 800×480). Substituiu o nSnake num terminal, que ficava injogável no tablet: aqui a cada passo só
as células que mudam (cabeça, pescoço, rabo, comida) são desenhadas. Está na loja do Brisa, na categoria **Jogos**.

## Como se joga

- **Direcional grande** ao lado do campo (≥ 76 px, com área de toque maior que o desenho): a cobra vira **já no
  toque**, sem esperar soltar, e guarda até 2 viradas na fila para curvas rápidas.
- **Deslizar o dedo** no campo também vira a cobra.
- Nada fica por cima do jogo: os controles moram na própria janela.
- **⚙ Ajustes:** lado do direcional (direita ou esquerda), tamanho e espaçamento dos botões.
- Teclado (opcional): setas, `P`/espaço pausa, `Enter` recomeça, `Esc` sai.
- O recorde fica em `~/.estacao/cobrinha.recorde`.

## Conteúdo

- `src/cobrinha.c`: o jogo inteiro (um arquivo);
- `idiomas/en.txt`: catálogo de tradução para o inglês;
- `Config.in` e `cobrinha.mk`: pacote do Buildroot (BR2_EXTERNAL do `brisa-os`).

## Compilar

Dentro do `brisa-os`, pelo `scripts/03-build-linux.sh`. Fora dele, num Linux com X11 e cairo, com os cabeçalhos do
[brisa-base](https://github.com/Brisa-OS/brisa-base) (`estacao.h`, `idioma.h`):

```bash
gcc -std=gnu99 -O2 -I<caminho do brisa-base> src/cobrinha.c $(pkg-config --cflags --libs cairo cairo-xlib x11) -lm -o cobrinha
```

## Hardware

O Brisa OS foi feito e testado em **um aparelho específico**. Em outro hardware precisa de adaptação (DTS, U-Boot,
drivers e calibração do touch são deste tablet), mas a interface, a loja e os apps independem dele: veja
[quais tablets têm mais chance](https://github.com/Brisa-OS/brisa-os/blob/main/docs/15-compatibilidade.md) e
[como portar](https://github.com/Brisa-OS/brisa-os/blob/main/docs/16-portar-para-outra-placa.md).

| Item | Peça |
|---|---|
| Tablet | **Ainol Novo 7 Rainbow** (7"), placa-mãe genérica **SC3076N_V02** (revisão V02, 2012; usada por várias marcas) |
| SoC | **Allwinner A13** (sun5i): 1 núcleo **ARM Cortex-A8** a 1 GHz, GPU **Mali-400 MP1** (Mesa/lima) |
| PMIC | X-Powers **AXP209** |
| RAM | **512 MB** DDR3 (2× SK Hynix H5TQ2G83EFR, barramento de 16 bits) |
| Armazenamento | NAND **Hynix H27UBG8T2BTR** de 4 GB (MLC, usada em modo SLC = ~2 GB) + microSD |
| Tela | LCD RGB de 7", **800×480**, backlight de LEDs |
| Touch | capacitivo, sensor LT70020A1 com controlador **Silead GSL1680** (I2C) |
| Wi-Fi | **Realtek RTL8188EUS** (USB, 802.11n; trocado pelo autor, driver `rtl8xxxu`). Original: MediaTek MT7601U |
| Bateria | 3,7 V, 2300 mAh |
| Botões | Liga, Volume −/+, Home (LRADC) |
| Conectores | micro-USB OTG (também usado no modo FEL para gravação), microSD, carregador DC, fone |

Detalhes, fotos da placa e o diário da engenharia reversa: [`docs/01-hardware.md`](https://github.com/Brisa-OS/brisa-os/blob/main/docs/01-hardware.md).

## Autores

Criado em parceria por **Alan Grossi** e **Claude** (Anthropic), em 2026: o Alan define o produto, monta e testa o
hardware e aprova cada versão; o Claude, pelo Claude Code, escreve o código, os scripts de build e a documentação.
Os commits levam os dois nomes.

## Licença

GPL-3.0 ou posterior.
