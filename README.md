<div align="center">

# Indução Eletromagnética — Leis de Faraday e de Lenz

**Simulador Didático Interativo · 3º ano do Ensino Médio · FCT/UNESP – Presidente Prudente**

![HTML5 100% Offline](https://img.shields.io/badge/HTML5-100%25_Offline-0F294A?style=for-the-badge)
![FCT/UNESP Presidente Prudente](https://img.shields.io/badge/FCT%2FUNESP-Presidente_Prudente-1E3A5F?style=for-the-badge)
![BNCC](https://img.shields.io/badge/BNCC-EM13CNT107-B45309?style=for-the-badge)
[![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-Acessar_Simulador-2563EB?style=for-the-badge)](https://mkdv13.github.io/inducao-faraday/)

[Mapa de Recursos](#mapa-de-recursos) · [Guia do Professor](#guia-do-professor) · [Atalhos de Teclado](#atalhos-de-teclado) · [Fundamentação Física](#fundamentacao-fisica) · [Estrutura do Repositório](#estrutura-do-repositorio) · [Créditos](#creditos)

</div>

> [!IMPORTANT]
> **Arquivo único `index.html`, 100% offline e calibrado para projetor 16:9.**  
> O simulador é totalmente autocontido em HTML5, CSS3 e Canvas 2D HiDPI puros — sem dependências externas, CDNs, fontes externas ou etapa de *build*. Basta baixar e abrir `index.html` com duplo clique em qualquer navegador moderno (ou acessar diretamente pelo [GitHub Pages](https://mkdv13.github.io/inducao-faraday/)).  
> Sua identidade visual editorial científica de alto contraste (fundo claro `#F8FAFC`/`#FFFFFF`, institucional `#0F294A`, cobre/dourado `#B45309`/`#D49A2A`, polos Norte `#C83E37` e Sul `#2563EB`) foi projetada para **projetores 16:9** em sala de aula, com área principal dividida em **62% palco / 38% osciloscópio**, botão **Tela Cheia** (Fullscreen API) e suporte a mouse e toque.

## Mapa de Recursos

| Recurso | Controles / Elementos Visuais | Função Didática |
| :--- | :--- | :--- |
| **Barra Superior e Leituras Algébricas** | Indicadores em tempo real de $\Phi_B = B \cdot A \cdot \cos(\phi)$ (`mWb`), $\varepsilon = -N \cdot (\Delta\Phi_B / \Delta t)$ (`mV`) e $I = \varepsilon / R$ (`mA`) com ponto de polaridade (vermelho para $I < 0$, azul para $I > 0$); botões **Resetar** (`R`) e **Tela Cheia**. | Mantém a relação direta entre as expressões matemáticas e o fenômeno físico visível no palco, com formatação numérica estável sem tremor de dígitos. |
| **Palco Interativo 2.5D** | Bobina em cobre renderizada em camadas (metade traseira → ímã em barra atravessando o núcleo oco → metade frontal), eixo guia horizontal, toggles **Linhas de Campo**, **Corrente (I)** (setas animadas de corrente convencional na bobina e no circuito) e **Travar Eixo** (arraste 1D horizontal ou livre 2D até `±3,4 cm`). Circuito externo com **Galvanômetro** analógico de zero central (`±15 mA`, ponteiro amortecido de 2ª ordem), **Resistor** (`R`) e **LEDs em antiparalelo** (`LED (−)` vermelho para $I < 0$ e `LED (+)` azul para $I > 0$, brilho proporcional a $|I|$). | Dá profundidade espacial realista à passagem do ímã pelo interior das espiras e conecta a bobina a elementos reais de leitura de corrente e polaridade. |
| **Osciloscópio Sincronizado** | Dois gráficos empilhados com alinhamento vertical 1:1 (janela deslizante de `8,0 s`, grade vertical a cada `1,0 s`): **Fluxo Magnético $\Phi_B(t)$** (`±12 mWb`, azul-marinho) e **fem Induzida $\varepsilon(t)$** (`±440 mV`, curva dourada com preenchimento vermelho para $\varepsilon < 0$ e azul para $\varepsilon > 0$). Botões **Pausar/Retomar (`Espaço`)** (`Ao vivo` / `Congelado`), **Limpar** e **cursor vertical sincronizado (*crosshair*)** ao passar o mouse sobre os gráficos. | Permite inspecionar simultaneamente o valor de $\Phi_B(t)$ e sua derivada temporal $\varepsilon(t)$, evidenciando picos, inversões de sinal e trechos de derivada nula. |
| **Camada Lei de Lenz (`L`)** | Inicialmente desativada. Quando ligada, sobrepõe **polos induzidos (`N` / `S`)** nas faces da bobina com halo luminoso proporcional a $|\varepsilon|$, o vetor dourado **$\vec{B}_{\text{ind}}$**, a seta de força magnética axial (**`REPULSÃO`** ou **`ATRAÇÃO`**) sobre o ímã e o **badge dinâmico** descrevendo causa e efeito em tempo real. | Revela passo a passo o mecanismo de oposição à variação do fluxo magnético depois que os estudantes observam os fenômenos básicos. |
| **Modos de Demonstração** | **Manual** (arraste livre com mouse/toque; tocar no ímã em modo automático troca imediatamente para `Manual`), **Lento** (oscilação senoidal contínua, $T = 5{,}8\text{ s}$), **Rápido** (oscilação senoidal mais veloz, $T = 2{,}5\text{ s}$) e **Pulso Didático (`P`)** (ciclo de `4,15 s`: repouso em `-11,5 cm` → entrada suave quíntica até `0,0 cm` → **pausa de `1,20 s` no centro** com $\Phi_B$ máximo e $\varepsilon = 0$ → saída suave até `+11,5 cm` → retorno automático ao modo `Manual`). | Facilita comparações controladas de velocidade e destaca, no Pulso Didático, a diferença conceitual entre *ter fluxo* e *variar fluxo*. |
| **Variação de Espiras (`N`)** | Controle deslizante contínuo de `1` a `8` espiras e botões de atalho **`1`**, **`2`**, **`4` (padrão)** e **`8`**. | Atualiza imediatamente a geometria 2.5D da bobina e o fator $N$ na Lei de Faraday, recalculando o estado sem gerar picos artificiais durante a troca. |
| **Resistência Elétrica (`R`)** | Seletor em três níveis: **Baixa (`10 Ω`)**, **Média (`25 Ω`, padrão)** e **Alta (`50 Ω`)**. | Permite demonstrar a Lei de Ohm ($I = \varepsilon / R$): mudar $R$ altera a corrente (galvanômetro, brilho dos LEDs e velocidade das setas), mas não altera $\varepsilon(t)$. |
| **Inversão de Polos (`N ↔ S`)** | Botão **Inverter (N ↔ S)** (tecla **`F`**) que executa uma rotação contínua de `180°` em `0,58 s` (com atualização das etiquetas `S`/`N` do botão). | Mostra que há indução mesmo com o ímã parado no centro da bobina, desde que o fluxo varie pela orientação angular ($\cos\theta$). |

<a id="guia-do-professor"></a>
<details>
<summary><strong>Guia do Professor — Roteiro Prático de 10–15 min no Projetor</strong></summary>

1. **Fluxo máximo vs. variação de fluxo (2–3 min)**  
   Abra em **Tela Cheia** com os parâmetros padrão (`N = 4`, `R = 25 Ω`, **Lei de Lenz** desligada). Pressione **`P`** para disparar o **Pulso Didático**. Observe com a turma o trecho em que o ímã permanece parado por `1,20 s` no centro da bobina: pause com **`Espaço`** e deslize o mouse sobre o osciloscópio para mostrar que $\Phi_B$ atinge o máximo constante enquanto $\varepsilon = 0$ e $I = 0$.

2. **Taxa de variação ($\Delta\Phi_B/\Delta t$) e número de espiras ($N$) (3 min)**  
   Ative o modo **Lento** ($T = 5{,}8\text{ s}$) e depois o modo **Rápido** ($T = 2{,}5\text{ s}$), comparando a inclinação de $\Phi_B(t)$ e a amplitude de $\varepsilon(t)$. Em seguida, mantenha um modo periódico ativo e pressione **`1`**, **`2`**, **`4`** e **`8`** para evidenciar a proporcionalidade direta entre $\varepsilon$ e $N$.

3. **Separando fem ($\varepsilon$) de corrente ($I$) (2–3 min)**  
   Com o modo **Lento** ou **Rápido** em execução, alterne a resistência entre **`10 Ω`**, **`25 Ω`** e **`50 Ω`**. Chame atenção para o fato de a curva $\varepsilon(t)$ no osciloscópio não mudar, enquanto a leitura de $I$, a deflexão do galvanômetro, o brilho dos LEDs e a velocidade das setas de corrente mudam conforme $I = \varepsilon / R$.

4. **Indução por variação angular (2 min)**  
   Volte ao modo **Manual**, posicione o ímã parado no centro da bobina e pressione **`F`** (*Inverter Polos*). A rotação de `180°` em `0,58 s` produz um pulso nítido em $\varepsilon(t)$ apenas pela variação de $\cos\theta$, criando a ponte conceitual para geradores e alternadores.

5. **Construção da Lei de Lenz (3–4 min)**  
   Ative a camada **Lei de Lenz** com **`L`**. Dispare novamente **`P`** (ou arraste o ímã devagar no modo **Manual**) e pause com **`Espaço`** durante a aproximação e depois durante o afastamento. Peça aos alunos para relacionar o *badge* pedagógico, os polos induzidos (`N`/`S`) nas faces da bobina, o vetor dourado **$\vec{B}_{\text{ind}}$**, a cor do LED aceso e a indicação de **`REPULSÃO`** ou **`ATRAÇÃO`**.

> [!TIP]
> Combine **`Espaço`** com o *crosshair* do osciloscópio para analisar exatamente o instante de cada pico e cada cruzamento por zero. Em uma extensão rápida, desmarque **Travar Eixo** para arrastar o ímã verticalmente (até `±3,4 cm`) e mostrar como o desalinhamento axial reduz o fluxo magnético enlaçado pela bobina.

> [!NOTE]
> Todos os botões da interface removem o foco automaticamente (`blur()`) após o clique. Isso garante que a barra de **`Espaço`** sempre pause ou retome a simulação no projetor, sem acionar acidentalmente o último controle clicado.

</details>

<a id="atalhos-de-teclado"></a>
<details>
<summary><strong>Atalhos de Teclado</strong></summary>

Mapeamento exato do listener `keydown` implementado em `index.html`:

| Tecla | Código (`e.code`) | Ação no Simulador |
| :---: | :---: | :--- |
| `Espaço` | `Space` | Pausa ou retoma a simulação e congela/descongela o osciloscópio |
| `F` | `KeyF` | Inverte os polos do ímã (`N ↔ S`) com giro suave de 180° (`0,58 s`) |
| `L` | `KeyL` | Ativa ou desativa a camada pedagógica **Lei de Lenz** |
| `P` | `KeyP` | Dispara o modo **Pulso Didático** (reposiciona à esquerda e inicia o ciclo de `4,15 s`) |
| `R` | `KeyR` | Reseta a simulação (`N = 4`, `R = 25 Ω`, modo `Manual`, posição inicial e osciloscópio limpo) |
| `1` | `Digit1` / `Numpad1` | Define o número de espiras para `N = 1` |
| `2` | `Digit2` / `Numpad2` | Define o número de espiras para `N = 2` |
| `4` | `Digit4` / `Numpad4` | Define o número de espiras para `N = 4` |
| `8` | `Digit8` / `Numpad8` | Define o número de espiras para `N = 8` |

> [!NOTE]
> Combinações com `Ctrl`, `Alt` ou `Meta/Cmd` são ignoradas para preservar os atalhos nativos do navegador, e repetições contínuas de tecla (`e.repeat`) são bloqueadas. Valores intermediários de espiras (`3`, `5`, `6` e `7`) são ajustados pelo controle deslizante da barra inferior, e a alternância de tela cheia é feita exclusivamente pelo botão **Tela Cheia** na barra superior.

</details>

<a id="fundamentacao-fisica"></a>
<details>
<summary><strong>Fundamentação Física, Equações e Limites do Modelo</strong></summary>

### Equações do Modelo

O simulador representa o ímã em barra como um solenoide finito de comprimento efetivo $2a$ ($a = 3{,}5\text{ cm}$), centrado em $(x_m, y_m)$ e com orientação angular contínua $\theta$:

$$x_N = x_m + a \cos(\theta), \qquad x_S = x_m - a \cos(\theta)$$

Para cada espira $k \in \{0, \dots, N - 1\}$ de raio efetivo $R_c = 2{,}7\text{ cm}$ e passo axial $\Delta x_e = 0{,}62\text{ cm}$, o fluxo magnético por espira é calculado pela expressão analítica com atenuação transversal $f_{\text{trans}}(y_m)$:

$$\Phi_{\text{espira}}(x_k) = \Phi_0 \left[ \frac{x_k - x_S}{\sqrt{(x_k - x_S)^2 + R_c^2}} - \frac{x_k - x_N}{\sqrt{(x_k - x_N)^2 + R_c^2}} \right] \cdot f_{\text{trans}}(y_m)$$

$$f_{\text{trans}}(y_m) = \left[ 1 + \left(\frac{y_m}{R_c}\right)^2 \right]^{-3/2}, \qquad \Phi_B = \frac{1}{N} \sum_{k=0}^{N-1} \Phi_{\text{espira}}(x_k)$$

A constante de calibração $\Phi_0 = 6{,}45\text{ mWb}$ produz $\Phi_B \approx 10{,}0\text{ mWb}$ com o ímã centrado ($x_m = 0$, $y_m = 0$, $\theta = 0$) e $N = 4$. A partir da taxa temporal suavizada $\Delta\Phi_B / \Delta t$, o código aplica:

- **Lei de Faraday–Lenz:** $\varepsilon = -N \cdot (\Delta\Phi_B / \Delta t)$
- **Lei de Ohm:** $I = \varepsilon / R$
- **Força axial qualitativa de Lenz:** $F_x = N \cdot I \cdot (\Delta\Phi_B / \Delta x)$, com gradiente espacial estimado por diferença finita centrada ($h = 0{,}05\text{ cm}$).

### Unidades Coerentes e Parâmetros do Código

| Grandeza / Parâmetro | Símbolo / Constante | Valor ou Escala | Unidade |
| :--- | :---: | :---: | :---: |
| Comprimento axial e coordenadas | `coilRadius` / `poleHalfDist` / `turnSpacing` | `2,7` / `3,5` / `0,62` | `cm` |
| Faixa horizontal e limite vertical | `worldXMin..Max` / `startX` / `maxDragY` | `-18,5..15,5` / `-11,5` / `±3,4` | `cm` |
| Constante de fluxo | `phi0` | `6,45` | `mWb` |
| Tempo e janela do osciloscópio | `scopeWindow` | `8,0` | `s` |
| Escala fixa de fluxo no osciloscópio | `scopePhiMax` | `±12,0` | `mWb` |
| Escala fixa de fem no osciloscópio | `scopeEmfMax` | `±440,0` | `mV` |
| Resistências selecionáveis | `R` | `10` / `25` / `50` | `Ω` |
| Fundo de escala do galvanômetro | `galvFullScale` | `±15,0` | `mA` |
| Limiares visuais de fem e corrente | `emfThreshold` / `curThreshold` | `4,5` / `0,14` | `mV` / `mA` |

### Convenções de Sinal e Polaridade

- **Orientação inicial ($\theta = 0$, `polaritySign = +1`):** polo **Sul (`S`, azul)** à esquerda e polo **Norte (`N`, vermelho)** à direita. Com o ímã no centro da bobina, $\Phi_B > 0$ é máximo.
- **Corrente negativa ($I < 0$):** acende o **`LED (−)` vermelho**, deflete o galvanômetro para **`−`**, orienta o campo induzido $\vec{B}_{\text{ind}}$ para **`−x`** (esquerda), formando **Face Norte** à esquerda e **Face Sul** à direita da bobina.
- **Corrente positiva ($I > 0$):** acende o **`LED (+)` azul**, deflete o galvanômetro para **`+`**, orienta o campo induzido $\vec{B}_{\text{ind}}$ para **`+x`** (direita), formando **Face Sul** à esquerda e **Face Norte** à direita da bobina.

### Hipóteses Simplificadoras e Limites do Modelo

- **Circuito puramente resistivo:** a autoindutância $L$ da bobina e a resistência interna do galvanômetro/fios não são modeladas ($I = \varepsilon / R$ instantâneo).
- **Cinemática prescrita (sem frenagem magnética real):** a força axial $F_x$ é exibida apenas como indicador qualitativo do sentido de **`REPULSÃO`** / **`ATRAÇÃO`**, sem desacelerar o ímã durante o arraste ou os modos automáticos.
- **Campo analítico efetivo e linhas estáticas do ímã:** o fluxo usa a expressão axial de solenoide finito multiplicada por atenuação transversal $f_{\text{trans}}(y_m)$; as linhas de campo desenhadas representam apenas o ímã isolado (calculadas com posição de polos internos $a = 3{,}25\text{ cm}$), sem superposição vetorial dinâmica de $\vec{B}_{\text{ind}}$.
- **Filtragem numérica e resposta dos instrumentos:** há filtros exponenciais anti-ruído no arraste manual ($\tau = 26\text{ ms}$) e em $\Delta\Phi_B / \Delta t$ ($\tau = 40\text{ ms}$); o ponteiro do galvanômetro segue um oscilador amortecido de 2ª ordem com saturação visual em `±16,2 mA`; os LEDs antiparalelos não modelam tensão direta de condução (*threshold* de diodo real) e têm brilho saturado a partir de `8,0 mA`.

> [!NOTE]
> O sistema de unidades adotado no código é dimensionalmente coerente: **$1\text{ mWb/s} = 1\text{ mV}$** e **$1\text{ mV} / 1\text{ Ω} = 1\text{ mA}$**, o que dispensa fatores de escala ocultos entre os cálculos físicos, a barra superior e o osciloscópio. As simplificações acima priorizam clareza conceitual e fluidez em 60 FPS no ensino médio.

</details>

<a id="estrutura-do-repositorio"></a>
## Estrutura do Repositório

```text
inducao-faraday/
├── index.html   # Simulador completo (HTML5, CSS3, Canvas 2D HiDPI e modelo físico) — 100% offline
└── README.md    # Documentação didática, guia de aula, atalhos e fundamentação física
```

- **Uso offline em sala de aula:** baixe `index.html` e abra diretamente no navegador (Chrome, Edge, Firefox ou Safari).
- **Acesso online:** disponível via GitHub Pages em [https://mkdv13.github.io/inducao-faraday/](https://mkdv13.github.io/inducao-faraday/).

<a id="creditos"></a>
## Créditos

- **Contexto Educacional:** Simulador didático desenvolvido para o **3º ano do Ensino Médio**, no âmbito da **FCT/UNESP — Câmpus de Presidente Prudente**.
- **Repositório:** Mantido por [MKDV13](https://github.com/MKDV13/inducao-faraday).
