<div align="center">

# Indução Eletromagnética — Leis de Faraday e de Lenz

**Simulador Didático Interativo · 3º ano do Ensino Médio · FCT/UNESP – Presidente Prudente**

![HTML5 100% Offline](https://img.shields.io/badge/HTML5-100%25_Offline-0F294A?style=for-the-badge)
![v2.0](https://img.shields.io/badge/Vers%C3%A3o-v2.0-1E3A5F?style=for-the-badge)
![BNCC EM13CNT107](https://img.shields.io/badge/BNCC-EM13CNT107-B45309?style=for-the-badge)
[![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-Acessar_Simulador-2563EB?style=for-the-badge)](https://mkdv13.github.io/inducao-faraday/)

[Mapa de Recursos](#mapa-de-recursos) · [Guia do Professor](#guia-do-professor) · [Atalhos de Teclado](#atalhos-de-teclado) · [Fundamentação Física](#fundamentacao-fisica) · [Estrutura do Repositório](#estrutura-do-repositorio) · [Créditos](#creditos)

</div>

> [!IMPORTANT]
> **Arquivo único `index.html`, 100% offline, calibrado para projetor 16:9 e pronto para celular.**  
> O simulador é totalmente autocontido em HTML5, CSS3 e Canvas 2D HiDPI puros — sem dependências externas, CDNs, fontes externas ou etapa de *build*. Basta abrir `index.html` com duplo clique em qualquer navegador moderno ou acessar diretamente pelo [GitHub Pages](https://mkdv13.github.io/inducao-faraday/).  
> A interface é calibrada para **projetores 16:9** (`1280×720`, `1366×768` e `1080p`) com área principal dividida em **62% palco / 38% osciloscópio**, compactação responsiva dedicada (`960–1519 px`) e botão **Tela Cheia** (Fullscreen API). Conta com alternância instantânea entre os temas **Sala Clara** (`#F8FAFC`/`#FFFFFF`, alto contraste) e **Escuro** (`#0B1220`/`#111C2E`, tecla **`T`**), com sincronização dos canvas e preferência salva em `localStorage`. Para uso via **QR Code no celular**, possui layouts responsivos para retrato (`< 960 px`) e paisagem (`max-height: 520 px`), arraste por toque no ímã sem travar a rolagem fora dele e inspeção por toque no osciloscópio.

<a id="mapa-de-recursos"></a>
## Mapa de Recursos

| Recurso | Controles / Elementos Visuais | Função Didática |
| :--- | :--- | :--- |
| **Barra Superior e Leituras Algébricas** | Leituras em tempo real (sem tremor de dígitos) de $\Phi_B = B \cdot A \cdot \cos(\phi)$ (`mWb`), $\varepsilon = -N \cdot (\Delta\Phi_B / \Delta t)$ (`mV`) e $I = \varepsilon / R$ (`mA`) com indicador redundante de polaridade em `#currentDot` (`•` cinza para corrente nula, `◀` vermelho para $I < 0$ e `▶` azul para $I > 0$, com `aria-label`). Botões **Desafios POE** (`0/5`), **Tema (`T`)**, **Atalhos e Convenções (`?`)**, **Resetar (`R`)** e **Tela Cheia**. | Mantém o vínculo direto entre as expressões matemáticas e o fenômeno visível no palco, reforçando a polaridade por forma, cor e texto acessível. |
| **Palco 2.5D, Colisão 2D e Circuito Externo** | Bobina de cobre em camadas (traseira → ímã → frontal), toggles **Linhas de Campo (`B`)**, **Corrente (`I`)**, **Lei de Lenz (`L`)** e **Travar Eixo (`X`)**. No modo destravado (2D), permite arraste livre até `y = +4,6 cm` (acima das espiras, $|y_m| > R_c$) com **colisão 2D** contra os fios da bobina (`0,24 cm` de folga) e o barramento inferior. Circuito externo com **Galvanômetro** analógico de zero central (`±15 mA`, amortecido de 2ª ordem, saturação visual em `±16,2 mA` e selo **`SAT`**), **LEDs em antiparalelo** (`LED (−)` vermelho para $I < 0$, `LED (+)` azul para $I > 0$) com curva logarítmica **`log1p`** (`2,0 mA` a `140,0 mA`), **Resistor (`R`)** com **brilho térmico** proporcional a $I^2 R$ (`12 μW` a `5500 μW`, curva `log1p` com inércia térmica) e **chave aberta** desenhada quando **`R = ∞ (Aberto)`** (`10 / 25 / 50 / ∞ Ω`, ciclando com **`D`**). | Dá profundidade espacial realista à passagem do ímã pelo núcleo oco, impede travessias geométricas irreais pelos fios e conecta a bobina a instrumentos reais de corrente, polaridade, dissipação Joule e circuito aberto. |
| **Osciloscópio Sincronizado e Traço Fantasma (`M`)** | Dois gráficos empilhados 1:1 (janela deslizante de `8,0 s`): superior $\Phi_B(t)$ e inferior selecionável entre **`ε(t)`**, **`I(t)`** e **`P(t)`** (unipolar em `μW`). Escala **`Auto / Fixa`** com degraus didáticos e selo **`SAT`** em saturação. Leituras acumuladas de **`|ΔΦ_B|`** (`mWb`) e carga **`q = ∫ |I| dt`** (`mC`, com *tooltip* detalhando `∫ I dt` líquida e o valor teórico `N·|ΔΦ_B|/R`). **Crosshair sincronizado** por mouse, caneta ou toque. **Traço Fantasma (`M`)** (*Fixar Ref. / Limpar Ref.*) tracejado, alinhado em **`t = 0`** nos modos Pulso Didático e Freio e incluído na autoescala 1:1. Botões **Pausar (`Espaço`)** e **Limpar (`C`)**. | Permite comparar em tempo real fluxo, fem, corrente e potência, além de sobrepor experimentos (ex.: `N = 4` vs. `N = 8`, ou `R = ∞` vs. `R = 10 Ω`) na mesma escala e origem temporal. |
| **Balanço Energético** | Pílula recolhível (`E: ... μJ/mJ`) com popover em tempo real comparando potências instantâneas (**$P_{\text{mec}} = |F \cdot v|$**, incluindo torque $\tau\omega$ no giro de polos, vs. **$P_{\text{el}} = I^2 R$**; ou $P_{\text{grav}} = m g_{\text{eff}} v$ no Freio) e energias acumuladas (**$W_{\text{ext}} = E_{\text{Joule}}$** nos modos normais e **$W_{\text{grav}} - \Delta K = E_{\text{Joule}}$** com `W_grav` e `ΔK` no Freio), mais erro relativo percentual. | Torna visível a conservação de energia na indução eletromagnética, ligando o trabalho mecânico realizado sobre o ímã (ou a perda de energia gravitacional) ao calor dissipado no resistor. |
| **Modos de Demonstração, Espiras (`N`) e Inversão (`F`)** | **Manual** (mouse, toque ou setas do teclado), **Lento** ($T = 5{,}8\text{ s}$), **Rápido** ($T = 2{,}5\text{ s}$) e **Pulso Didático (`P`)** (ciclo de `4,15 s`: repouso em `-11,5 cm` → entrada quíntica → **pausa de `1,20 s` no centro** com $\Phi_B$ máximo e $\varepsilon = 0$ → saída quíntica até `+11,5 cm`). Controle deslizante de **Espiras (`N = 1..8`)** com atalhos **`1`**, **`2`**, **`4`** (padrão) e **`8`**. Botão **Inverter (`N ↔ S`)** (tecla **`F`**) com giro suave de `180°` em `0,58 s`. | Permite demonstrar de forma controlada o efeito da velocidade, do número de espiras, da diferença entre *ter fluxo* e *variar fluxo* e da indução por variação angular ($\cos\theta$). |
| **Freio Magnético de Lenz (RK4)** | Modo **Freio** com queda horizontal guiada de `-11,5 cm` a `+11,5 cm`, integrada por **Runge-Kutta de 4ª ordem (RK4) com sub-stepping adaptativo** (mínimo de `8` sub-passos por frame). Pílula de telemetria em tempo real (`t`, `v` e botão **`↻ Soltar`**). Permite comparar queda livre (**`R = ∞`**, `~2,77 s`, $E_{\text{Joule}} = 0$) com frenagem intensa em circuito fechado (**`N = 8, R = 10 Ω`**, `~6,6 s`). | Materializa dinamicamente a Lei de Lenz como força de amortecimento proporcional à velocidade, sem depender de explicações apenas qualitativas. |
| **Camada Lei de Lenz (`L`)** | Inicialmente desativada. Quando ligada em circuito fechado, exibe **polos induzidos (`N`/`S`)** nas faces da bobina, vetor dourado **$\vec{B}_{\text{ind}}$**, vetor de **força 2D `(Fx, Fy)`** em `mN` (com decomposição tracejada quando há componente vertical e rótulo **`REPULSÃO`** / **`ATRAÇÃO`**) e *badge* explicativo dinâmico (incluindo o diagnóstico específico para `R = ∞`). | Revela causa e efeito da oposição à variação do fluxo após os estudantes observarem os sinais básicos no galvanômetro, nos LEDs e no osciloscópio. |
| **Desafios POE (5 missões)** | Gaveta retrátil *Prever → Observar → Explicar* com 5 missões: **1. Fluxo Alto, Tensão Zero**, **2. Sinal da Lei de Lenz**, **3. Fator N e Resistência R**, **4. Circuito Aberto (`R = ∞`) e Carga `q`** e **5. Freio Magnético de Lenz**. Modo **Demonstrar (Professor)** (configura parâmetros e traço fantasma pré-calculado automaticamente), modo **Fazer Missão (Aluno)** (HUD compacto, dicas, validação física em tempo real e seção *Explicar*), progresso salvo em `localStorage` (`faraday_poe_progress_v1`) e botão **Zerar**. | Estrutura aulas investigativas em sala ou atividades autônomas pelo celular, dando feedback imediato sobre critérios físicos reais observados no simulador. |
| **Tema, Modal `?` e Acessibilidade** | Alternância **Sala Clara / Escuro (`T`)**, **Modal de Atalhos e Convenções (`?`)**, contorno de foco visível por teclado (`:focus-visible`), estados ARIA (`aria-pressed`, `aria-expanded`, `aria-live`), respeito a `prefers-reduced-motion` (reduz transições CSS e congela o avanço da fase das setas de corrente) e indicador redundante em `#currentDot`. | Garante legibilidade tanto em projetores de sala iluminada quanto em ambientes escuros, além de navegação acessível por teclado e leitores de tela. |

<a id="guia-do-professor"></a>
<details>
<summary><strong>Guia do Professor — Roteiro Prático de 15–20 min no Projetor (v2.0)</strong></summary>

1. **Pulso Didático (`P`): fluxo máximo vs. variação de fluxo (2–3 min)**  
   Abra em **Tela Cheia** com os valores padrão (`N = 4`, `R = 25 Ω`, canal **`ε(t)`**, **Lei de Lenz** desligada). Pressione **`P`** para disparar o **Pulso Didático**. Congele com **`Espaço`** durante a pausa de `1,20 s` no centro da bobina e percorra o gráfico com o *crosshair*: $\Phi_B$ atinge o máximo constante, enquanto $\varepsilon = 0$, $I = 0$ e ambos os LEDs permanecem apagados.

2. **Traço Fantasma (`M`): comparação direta de `N` e `R` alinhada em `t = 0` (3–4 min)**  
   Ao final do pulso (`N = 4`, `R = 25 Ω`), pressione **`M`** (*Fixar Ref.*). Troque para **`8`** espiras e pressione **`P`** novamente: a referência tracejada fica alinhada em **`t = 0`** na mesma escala automática, evidenciando o aumento quase proporcional de $\varepsilon(t)$. Em seguida, mantenha uma referência com `R = 25 Ω`, alterne `R` entre `10 Ω` e `50 Ω` (ou com a tecla **`D`**) e alterne o canal inferior entre **`ε(t)`** e **`I(t)`** para provar que `R` altera a corrente, mas não a fem induzida.

3. **Conservação de carga `q` e independência da velocidade (2–3 min)**  
   Chame atenção para a subbarra do osciloscópio com **`|ΔΦ_B|`** (`mWb`) e **`q`** (`mC`). Passe o mouse sobre o bloco de métricas para mostrar no *tooltip* a carga líquida (`∫ I dt`), a carga total (`∫ |I| dt`) e o valor teórico `N·|ΔΦ_B|/R`. Compare um pulso ou movimento **Lento** com um **Rápido** para mostrar que a velocidade muda o pico de $\varepsilon$ e $I$, mas não a carga transferida para uma mesma variação de fluxo $\Delta\Phi_B$.

4. **Circuito Aberto (`R = ∞`, tecla `D`) e Lei de Lenz (`L`) (3–4 min)**  
   Ative a camada **Lei de Lenz** com **`L`** e pressione **`D`** até **`∞ Aberto`**: o resistor é substituído por uma chave aberta no circuito. Dispare **`P`** (ou posicione no centro e gire polos com **`F`**) para evidenciar que $\varepsilon(t) \neq 0$ continua sendo gerada normalmente, enquanto $I = 0$, $F_{\text{Lenz}} = 0$, $q = 0$, $P_{\text{el}} = 0$ e os LEDs ficam apagados. Retorne para `25 Ω` para contrastar os polos induzidos (`N`/`S`), o vetor dourado $\vec{B}_{\text{ind}}$ e as etiquetas **`REPULSÃO`** / **`ATRAÇÃO`**.

5. **Freio Magnético de Lenz + Balanço Energético (4–5 min)**  
   Selecione **`∞ Aberto`** e clique em **Freio** para mostrar a queda livre (`~2,77 s`, $E_{\text{Joule}} = 0$). Pressione **`M`** para fixar o traço fantasma da queda livre. Ajuste **`N = 8`** e **`R = 10 Ω`**, mantenha **`L`** ativo, abra a pílula de **Balanço Energético** no canto do palco e troque o canal inferior para **`P(t)`**. Clique em **Freio** novamente para comparar a travessia freada (`~6,6 s`), o brilho térmico do resistor e o fechamento numérico de $W_{\text{grav}} - \Delta K = E_{\text{Joule}}$.

6. **Fechamento com Desafios POE e QR Code (1–2 min)**  
   Mostre a gaveta **Desafios POE** (cada uma das 5 missões conta com o botão **Demonstrar (Professor)** para revisão rápida em sala). Ao final, projete um QR Code apontando para o [GitHub Pages](https://mkdv13.github.io/inducao-faraday/) para que os estudantes concluam as missões no modo **Fazer Missão (Aluno)** diretamente no celular.

> [!TIP]
> Para uma extensão 2D, destrave o eixo com **`X`** e arraste o ímã acima das espiras ($|y_m| > R_c$): o simulador respeita a colisão contra os fios de cobre, mostra a inversão de sinal de $\Phi_B$ pelas linhas de retorno e exibe o vetor de força 2D `(Fx, Fy)` com decomposição tracejada. Se a sala estiver escura, pressione **`T`** para ativar o tema **Escuro**.

> [!NOTE]
> Todos os botões da interface removem o foco automaticamente (`blur()`) após o clique, garantindo que **`Espaço`** sempre pause ou retome a simulação no projetor sem acionar acidentalmente o último controle clicado. Pressione **`?`** a qualquer momento para exibir o modal rápido de atalhos e convenções.

</details>

<a id="atalhos-de-teclado"></a>
<details>
<summary><strong>Atalhos de Teclado</strong></summary>

Espelho exato do listener `keydown` implementado em `index.html`:

| Tecla | Código (`e.code` / `e.key`) | Ação no Simulador |
| :---: | :---: | :--- |
| `Espaço` | `Space` | Pausa ou retoma a simulação e congela/descongela o osciloscópio |
| `F` | `KeyF` | Inverte os polos do ímã (`N ↔ S`) com giro suave de `180°` (`0,58 s`) |
| `L` | `KeyL` | Ativa ou desativa a camada pedagógica **Lei de Lenz** |
| `P` | `KeyP` | Dispara o **Pulso Didático** (reposiciona em `-11,5 cm` e executa o ciclo de `4,15 s`) |
| `M` | `KeyM` | Fixa ou limpa o **Traço Fantasma (Referência)** no osciloscópio |
| `R` | `KeyR` | Reseta a simulação (`N = 4`, `R = 25 Ω`, modo `Manual`, canal `ε(t)`, escala `Auto`, posição inicial e osciloscópio limpo) |
| `T` | `KeyT` | Alterna o tema **Sala Clara / Escuro** (preferência salva em `localStorage`) |
| `?` | `e.key === '?'` | Abre ou fecha o modal de **Atalhos de Teclado e Convenções Físicas** |
| `Esc` | `Escape` | Fecha o modal `?`, a gaveta de **Desafios POE** ou o popover de **Balanço Energético** |
| `1` | `Digit1` / `Numpad1` | Define o número de espiras para `N = 1` |
| `2` | `Digit2` / `Numpad2` | Define o número de espiras para `N = 2` |
| `4` | `Digit4` / `Numpad4` | Define o número de espiras para `N = 4` |
| `8` | `Digit8` / `Numpad8` | Define o número de espiras para `N = 8` |
| `←` / `→` | `ArrowLeft` / `ArrowRight` | Move o ímã no eixo horizontal em `0,8 cm` (com `Shift`: `2,4 cm`; troca para `Manual` e retoma se pausado) |
| `↑` / `↓` | `ArrowUp` / `ArrowDown` | Move o ímã verticalmente em `0,8 cm` (com `Shift`: `2,4 cm`) quando o eixo está destravado (2D) |
| `C` | `KeyC` | Limpa o histórico do osciloscópio, referência, métricas e energias acumuladas |
| `B` | `KeyB` | Alterna as **Linhas de Campo** magnético |
| `I` | `KeyI` | Alterna as setas de **Corrente convencional (I)** |
| `X` | `KeyX` | Alterna **Travar Eixo** (1D horizontal ↔ 2D livre com colisão) |
| `D` | `KeyD` | Cicla a resistência elétrica `R` (`10 Ω → 25 Ω → 50 Ω → ∞ Aberto`) |

> [!NOTE]
> Combinações com `Ctrl`, `Alt` ou `Meta/Cmd` são ignoradas para preservar os atalhos nativos do navegador. Eventos dentro de campos editáveis (`input`, `select`, `textarea`, `contentEditable`) são ignorados (exceto `Esc`). Repetições contínuas (`e.repeat`) são bloqueadas nos comandos discretos e permitidas apenas nas setas direcionais para deslocamento contínuo. Espiras intermediárias (`3`, `5`, `6`, `7`), modo **Freio**, canais `ε(t) / I(t) / P(t)`, escala `Auto / Fixa`, **Desafios POE** e **Tela Cheia** são acionados diretamente pelos controles da interface.

</details>

<a id="fundamentacao-fisica"></a>
<details>
<summary><strong>Fundamentação Física, Equações e Limites do Modelo</strong></summary>

### Fluxo Magnético Médio por Espira e Linhas de Retorno

O ímã em barra é modelado como um solenoide finito de comprimento efetivo $2a$ ($a = 3{,}5\text{ cm}$), centrado em $(x_m, y_m)$ e com orientação angular contínua $\theta$:

$$x_N = x_m + a \cos(\theta), \qquad x_S = x_m - a \cos(\theta)$$

Para cada espira $k \in \{0, \dots, N - 1\}$ de raio efetivo $R_c = 2{,}7\text{ cm}$ e passo axial $\Delta x_e = 0{,}62\text{ cm}$, o fluxo por espira usa um fator transversal contínuo $f_{\text{trans}}(y_m)$ que modela as linhas de retorno externas:

$$u = \frac{y_m}{R_c}, \qquad f_{\text{trans}}(y_m) = \frac{1 - u^2}{(1 + u^2)^{5/2}}, \qquad \frac{df_{\text{trans}}}{dy_m} = \frac{u(3u^2 - 7)}{R_c (1 + u^2)^{7/2}}$$

- No eixo ($u = 0$): $f_{\text{trans}} = +1$ e $df_{\text{trans}}/dy_m = 0$.
- Sobre o raio da bobina ($|y_m| = R_c$, $u = \pm 1$): $f_{\text{trans}} = 0$.
- Acima das espiras ($|y_m| > R_c$): $f_{\text{trans}} < 0$ (inversão de sinal pelas linhas de retorno, decaindo como $-u^{-3}$).

$$\Phi_{\text{espira}}(x_k) = \Phi_0 \left[ \frac{x_k - x_S}{\sqrt{(x_k - x_S)^2 + R_c^2}} - \frac{x_k - x_N}{\sqrt{(x_k - x_N)^2 + R_c^2}} \right] f_{\text{trans}}(y_m)$$

$$\Phi_B = \frac{1}{N} \sum_{k=0}^{N-1} \Phi_{\text{espira}}(x_k)$$

A constante $\Phi_0 = 6{,}45\text{ mWb}$ calibra o fluxo em $\Phi_B \approx 10{,}0\text{ mWb}$ no centro ($x_m = 0$, $y_m = 0$, $\theta = 0$) com $N = 4$.

### Derivada Analítica, Lei de Faraday–Lenz e Força 2D

As derivadas parciais ($\partial\Phi_B/\partial x_m$, $\partial\Phi_B/\partial y_m$, $\partial\Phi_B/\partial\theta$) são calculadas analiticamente em `computeFluxAndDerivatives()`, alimentando a regra da cadeia sem atraso de filtro:

$$\frac{d\Phi_B}{dt} = \frac{\partial \Phi_B}{\partial x_m} v_x + \frac{\partial \Phi_B}{\partial y_m} v_y + \frac{\partial \Phi_B}{\partial \theta} \omega$$

- **Lei de Faraday–Lenz:** $\varepsilon = -N \cdot \dfrac{d\Phi_B}{dt}$ (`mV`, com `1 mWb/s = 1 mV`).
- **Lei de Ohm:** $I = \varepsilon / R$ (`mA`), ou $I = 0$ em circuito aberto ($R = \infty$).
- **Carga transferida:** $q = \int I\,dt = -\dfrac{N\,\Delta\Phi_B}{R}$ e carga absoluta acumulada $\int |I|\,dt = \dfrac{N\,|\Delta\Phi_B|}{R}$ (`mC`).
- **Força magnética 2D (`mN`):** com o fator de conversão `0,1` (`1 mA · 1 mWb/cm = 0,1 mN`):

$$F_x = 0{,}1 \cdot N \cdot I \cdot \frac{\partial \Phi_B}{\partial x_m}, \qquad F_y = 0{,}1 \cdot N \cdot I \cdot \frac{\partial \Phi_B}{\partial y_m}$$

Em circuito aberto ($R = \infty$), $\Phi_B$ e $\varepsilon$ permanecem normais, mas $I = 0$, $F_x = F_y = 0$, $P_{\text{el}} = 0$ e $q = 0$.

### Equação de Movimento RK4 do Freio Magnético

No modo **Freio**, o ímã percorre $x \in [-11{,}5;\ +11{,}5]\text{ cm}$ sobre o eixo horizontal ($y = 0$) sob aceleração efetiva $g_{\text{eff}} = 6{,}0\text{ cm/s}^2$ e massa efetiva $m_{\text{eff}} = 45{,}0\text{ g}$, integrado por **Runge-Kutta de 4ª ordem (RK4)** com *sub-stepping* adaptativo (`subSteps = max(8, ceil(dt · γ · 10))`) e fração final exata ao cruzar $x_f = +11{,}5\text{ cm}$:

$$\frac{dx}{dt} = v, \qquad \frac{dv}{dt} = g_{\text{eff}} - \gamma(x)\,v$$

$$\gamma(x) = \frac{100 \cdot 0{,}1 \cdot N^2}{m_{\text{eff}}\,R} \left(\frac{\partial \Phi_B}{\partial x}\right)^2 = \frac{10\,N^2}{m_{\text{eff}}\,R} \left(\frac{\partial \Phi_B}{\partial x}\right)^2$$

Em circuito aberto ($R = \infty$), $\gamma(x) = 0$ e o ímã realiza queda livre acelerada (`~2,77 s`). Com $N = 8$ e $R = 10\ \Omega$, a dissipação elétrica produz frenagem intensa (`~6,6 s`).

### Balanço Energético

- **Potência elétrica dissipada (`μW`):** $P_{\text{el}} = I^2 R$ (`1 mV · 1 mA = 1 μW`).
- **Potência mecânica total (`μW`):** $P_{\text{mec}} = \left|10\,(F_x v_x + F_y v_y) + \tau\omega\right|$, onde $\tau = N\,I\,(\partial\Phi_B/\partial\theta)$ contabiliza o torque ao inverter os polos (`F`).
- **Energias acumuladas nos modos normais (`μJ`):** integração trapezoidal de $W_{\text{ext}} = \int P_{\text{mec}}\,dt$ e $E_{\text{Joule}} = \int P_{\text{el}}\,dt$, verificando $W_{\text{ext}} = E_{\text{Joule}}$.
- **Energias no modo Freio (`μJ`):** $W_{\text{grav}} = 0{,}1\,m_{\text{eff}}\,g_{\text{eff}}\,(x - x_0)$ e $\Delta K = 0{,}05\,m_{\text{eff}}\,v^2$, verificando $W_{\text{grav}} - \Delta K = E_{\text{Joule}}$.

### Unidades Coerentes e Parâmetros do Código

| Grandeza / Parâmetro | Constante (`PHYS`) | Valor / Escala | Unidade |
| :--- | :---: | :---: | :---: |
| Raio da bobina / meia-distância polar / passo | `coilRadius` / `poleHalfDist` / `turnSpacing` | `2,7` / `3,5` / `0,62` | `cm` |
| Faixa horizontal / início / topo 2D | `worldXMin..Max` / `startX` / `maxDragY` | `-18,5..15,5` / `-11,5` / `+4,6` | `cm` |
| Folga geométrica de colisão 2D | `wireClearanceCm` | `0,24` | `cm` |
| Constante de fluxo | `phi0` | `6,45` | `mWb` |
| Janela do osciloscópio | `scopeWindow` | `8,0` | `s` |
| Degraus de escala — $\Phi_B(t)$ | `phiScaleSteps` (`scopePhiMax` fixa) | `2, 5, 12, 20` (`±12,0`) | `mWb` |
| Degraus de escala — $\varepsilon(t)$ | `emfScaleSteps` (`scopeEmfMax` padrão) | `100, 250, 500, 1000, 2000` (`±500`) | `mV` |
| Degraus de escala — $I(t)$ | `curScaleSteps` | `1, 2, 5, 10, 20, 40` | `mA` |
| Degraus de escala — $P(t)$ (unipolar) | `powerScaleSteps` | `50, 100, 250, 500, 1000, 2500, 5000, 10000, 20000` | `μW` |
| Resistências selecionáveis | `R` | `10` / `25` / `50` / `∞ (Aberto)` | `Ω` |
| Fundo de escala do galvanômetro | `galvFullScale` | `±15,0` (selo `SAT` se $|I| > 15$) | `mA` |
| Curva `log1p` dos LEDs | `ledLogKnee` / `ledLogRef` | `2,0` / `140,0` | `mA` |
| Brilho térmico do resistor | `resHeatMinUW` / `resHeatKneeUW` / `resHeatRefUW` | `12,0` / `120,0` / `5500,0` | `μW` |
| Parâmetros do Freio RK4 | `brakeGravityEff` / `brakeMassEffG` / `brakeSubSteps` | `6,0 cm/s²` / `45,0 g` / `8` (mín.) | — |
| Limiares visuais | `emfThreshold` / `curThreshold` / `forceThreshold` | `4,5 mV` / `0,14 mA` / `0,25 mN` | — |

### Convenções de Sinal e Polaridade

- **Orientação inicial ($\theta = 0$, `polaritySign = +1`):** polo **Sul (`S`, azul)** à esquerda e polo **Norte (`N`, vermelho)** à direita. Com o ímã centrado na bobina, $\Phi_B > 0$ (para `+x`).
- **Corrente negativa ($I < 0$):** `#currentDot` exibe `◀` vermelho, acende **`LED (−)` vermelho**, deflete o galvanômetro para **`−`**, orienta $\vec{B}_{\text{ind}}$ para **`−x`** (esquerda), formando **Face Norte** à esquerda e **Face Sul** à direita.
- **Corrente positiva ($I > 0$):** `#currentDot` exibe `▶` azul, acende **`LED (+)` azul**, deflete o galvanômetro para **`+`**, orienta $\vec{B}_{\text{ind}}$ para **`+x`** (direita), formando **Face Sul** à esquerda e **Face Norte** à direita.

### Hipóteses Simplificadoras e Limites do Modelo

- **Circuito puramente resistivo:** a autoindutância $L$ da bobina e as resistências internas do galvanômetro e dos fios não são modeladas ($I = \varepsilon / R$ instantâneo).
- **Cinemática prescrita vs. dinâmica RK4:** nos modos `Manual`, `Lento`, `Rápido` e `Pulso Didático`, o movimento do ímã é prescrito e a força 2D `(Fx, Fy)` é apenas exibida pela camada Lei de Lenz. Já no modo **Freio**, a frenagem magnética de Lenz atua dinamicamente em 1D via integrador RK4.
- **Campo analítico efetivo e linhas estáticas do ímã:** o fluxo usa a expressão de solenoide finito com atenuação transversal $f_{\text{trans}}(y_m)$; as linhas de campo desenhadas representam apenas o ímã isolado (calculadas com `a = 3,5 cm`), sem superposição vetorial dinâmica de $\vec{B}_{\text{ind}}$.
- **Suavização de arraste e resposta dos instrumentos:** há suavização exponencial apenas na posição e velocidade do arraste manual ($\tau_{\text{pos}} = 26\text{ ms}$, $\tau_{\text{vel}} = 18\text{ ms}$), sem filtrar $d\Phi_B/dt$. O ponteiro do galvanômetro segue um oscilador amortecido de 2ª ordem com saturação visual em `±16,2 mA` (selo `SAT` acima de `±15 mA`). Os LEDs em antiparalelo não modelam tensão direta de limiar de diodo real e usam curva logarítmica `log1p`, assim como o brilho térmico ilustrativo do resistor.

> [!NOTE]
> O sistema de unidades adotado no código é dimensionalmente coerente (SI escalonado): **`1 mWb/s = 1 mV`**, **`1 mV / 1 Ω = 1 mA`**, **`1 mA·s = 1 mC`**, **`1 mV·mA = 1 μW`** e **`1 μW·s = 1 μJ`**. Isso dispensa fatores ocultos entre a física interna, os painéis numéricos e o osciloscópio.

</details>

<a id="estrutura-do-repositorio"></a>
## Estrutura do Repositório

```text
inducao-faraday/
├── index.html   # Simulador v2.0 completo (HTML5, CSS3, Canvas 2D HiDPI e motor físico) — 100% offline
└── README.md    # Documentação didática, mapa de recursos, guia de aula, atalhos e fundamentação física
```

- **Uso offline em sala de aula:** baixe `index.html` e abra diretamente no navegador (Chrome, Edge, Firefox ou Safari).
- **Acesso online e QR Code no celular:** disponível via GitHub Pages em [https://mkdv13.github.io/inducao-faraday/](https://mkdv13.github.io/inducao-faraday/).

<a id="creditos"></a>
## Créditos

- **Contexto Educacional:** Simulador didático desenvolvido para o **3º ano do Ensino Médio**, no âmbito da **FCT/UNESP — Câmpus de Presidente Prudente**.
- **Repositório:** Mantido por [MKDV13](https://github.com/MKDV13/inducao-faraday).
