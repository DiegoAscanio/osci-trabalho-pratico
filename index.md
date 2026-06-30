---
marp: true
theme: default
paginate: true
backgroundColor: #ffffff
---

<style>
    @media print {
        .forcar-quebra {
            break-before: page;
            page-break-before: always;
            display: block;
        }
    }
    img {
        display: block;
        margin-left: auto;
        margin-right: auto;
        width: 65%;
    }
    h1, h2, h3 {
        color: #001A41;
    }
</style>

# Trabalho Prático da Disciplina de Otimização sob Condições de Incerteza

[Diego Ascânio Santos](mailto:ascanio@cefetmg.br)

---

# Roteiro / Tarefas

1. Modelo Pipsapab de autoria de Andrade(2021)
2. Adição de incertezas na penalidade de permanência do navio ($\phi_n^s$)

---

# 1. Modelo PIPSAPAB de Andrade(2021)

---

<style scoped>
    li, p {
        font-size: 0.8em;
    }
</style>

O Modelo PIPSAPAB (Problema integrado de planejamento, sequenciamento, alocação de pátio e alocação de berço) é uma formulação matemática de programação inteira mista (MIP) que visa minimizar os custos operacionais de terminais portuários graneleiros, considerando:

- A oferta (recepção) de minérios oriunda de ferrovias e seus custos no objetivo que consistem:
  - Custos de processamento / recepção dos minérios no terminal para armazenamento em seus pátios de estoque;
  - Penalidades por negligenciar (rejeitar) a recepção de minérios da ferrovia;
    * É possível escolher tanto armazenar quanto "descartar" o minério ofertado em determinado período de tempo.
- A demanda (embarque) de minérios oriunda de navios e seus custos no objetivo que consistem:
  - Custos de processamento / escoamento dos minérios do terminal para embarque em navios;
  - Penalidades por negligenciar (rejeitar) a demanda de minérios dos navios;
    * É possível escolher tanto atender quanto "descartar" a demanda de minério de determinado navio em determinado período de tempo.
- Custos operacionais de limpeza e troca de produtos nos pátios de estoque, caso seja necessário.
- A penalidade da permanência do navio no berço de atracação, caso o navio não seja atendido em tempo hábil.

---

Disso, conseguimos caracterizar a função objetivo do modelo como:

$$
\begin{equation}
\begin{aligned}
\min \quad & \sum_{p \in P} \sum_{t \in T} \alpha_{p, t} IR_{p, t} 
+ \sum_{n \in N} \sum_{p \in P} \beta_{n, p} IV_{n, p} 
+ \sum_{s \in S} \sum_{t \in T} \sum_{p \in P} \sum_{\substack{p' \in P \\ p' \neq p}} \gamma_{s, p, p', t} Sf_{s, p, p', t} \\
& + \sum_{p \in P} \sum_{t \in T} \sum_{r \in R_x} \sigma_r c^{rx} x_{r, p, t} 
+ \sum_{p \in P} \sum_{t \in T} \sum_{r \in R_y} \sigma_r c^{ry} y_{r, p, t}
+ \sum_{n \in N} \phi_n \tau_n 
\end{aligned}
\end{equation}
$$

As restrições do modelo não serão detalhadas por não comporem a adição de elementos de incerteza, mas podem ser consultadas na dissertação de Andrade(2021).

---

# 2. Adição de incertezas na penalidade de permanência do navio ($\phi_n^s$)

---

# 2. Elementos de Incerteza
### Tomada de Decisão e Resiliência Operacional

- **Estágio Único:** O modelo é resolvido uma única vez; decisões sem ajustes futuros.
- **Navalha de Ockham:** Incerteza aplicada ao parâmetro de penalidade da permanência do navio ($\phi_n^s$).
- **Por que na Função Objetivo?** 
  - Maior resiliência a restrições operacionais físicas.
  - Evita soluções que excedam capacidades de máquinas (disrupções).
  - Penalização apenas financeira em casos desfavoráveis.

---

# Fundamento dos Experimentos

### Parâmetro de perturbação principal:
$$\phi_{n}^{s}$$
*(Penalidade associada ao tempo de permanência $\tau_n$ do navio $n$ no porto, sujeita à incerteza no cenário $s$)*

---

# 1. Otimização Robusta 
### Resiliência ao Pior Caso (Min-Max / Soyster)

**Objetivo:** Imunizar a operação contra o pior cenário possível de atrasos, sem considerar probabilidades.

**Formulação:**
$$\min \quad \text{Parte Determinística} + z$$

**Restrições de Cenário:**
$$z \ge \sum_{n \in N} \phi_{n}^{s} \tau_{n} \quad \forall s \in S$$

---

# 2. Otimização Robusta
### Restrições de Cardinalidade (Bertsimas-Sim)

**Objetivo:** Imunizar a operação contra a ocorrência de $|\Gamma_0|$ atrasos.

**Função Objetivo:**
$$\min \quad \text{CustosBase}(\mathbf{x}) + \sum_{n \in N} \phi_n \tau_n + \left( \Gamma_0 z_0 + \sum_{n \in J_0} p_n \right)$$

**Proteção Robusta:**
$$z_0 + p_n \ge d_n y_n \quad \forall n \in J_0$$
$$\tau_n \le y_n, \, -\tau_n \le y_n \quad \forall n \in J_0$$

---

# 3. O Experimento Empírico
### O Colapso do Valor Esperado (EV)

**Objetivo:** Provar que em estágio único e incerteza apenas na F.O., o Modelo de Valor Esperado colapsa para a solução Nominal.

- **Formulação Nominal:** $\min \text{Parte Det.} + \sum_{n \in N} \bar{\phi}_{n} \tau_{n}$ (Média $\bar{\phi} = 10$)
- **Formulação Estocástica:** $\min \text{Parte Det.} + \sum_{s \in S} P_s \left( \sum_{n \in N} \phi_{n}^{s} \tau_{n} \right)$

**Resultado:** O EV tende assintóticamente ao modelo nominal à medida em que o número de cenários aumenta.

---

<style scoped>
    li, p {
        font-size: 0.8em;
        line-height: 1em;
    }
</style>

# 4. Modelo Estocástico (CVaR)
### Aversão ao Risco (Rockafellar e Uryasev)

**Objetivo:** Encontrar soluções que sejam resilientes à $\alpha\%$ dos piores cenários, controlando o nível de aversão ao risco e minimizando o risco $\eta$ caso os cenários sejam desfavoráveis.

**Formulação:**
$$\min \quad \text{Parte Determinística} + \eta + \frac{1}{1 - \alpha} \sum_{s \in S} P_s y_s$$

**Restrições de Risco:**
$$y_s \ge \left( \sum_{n \in N} \phi_{n}^{s} \tau_{n} \right) - \eta \quad \forall s \in S$$
$$y_s \ge 0, \quad \eta \in \mathbb{R}$$

---

# Reprodução Metodológica

1. **Modelagem Julia/JuMP:** Parametrização para ativação dinâmica de restrições.
2. **Multiple Dispatch:** Isolamento das 5 políticas (Nominal, Soyster, EV, CVaR, B-Sim).
3. **Middleware Python:** Injeção de incertezas e criação de 40+ instâncias.
4. **Execução em Lote:** Bash + CLI Julia para resolução (Gurobi/HiGHS) e exportação JSON.
5. **Análise Visual:** Script Python com RegEx para cálculo de $\Delta\text{FO} = \text{FO}_{\text{caso}} - \text{FO}_{\text{nominal}}$.

---

# Resultados dos Experimentos

![](https://i.imgur.com/Av6FolM.png)

---

# Análise dos Resultados

- **Bertsimas-Sim:** Crescimento logarítmico do $\Delta\text{FO}$ conforme aumenta a cardinalidade de proteção.
- **CVaR:** Crescimento acelerado do custo conforme aumenta o conservadorismo (aversão ao risco).
- **Expected Value (EV):** Convergência assintótica para zero. A média do caos estabiliza no valor Nominal com o aumento da amostragem ($N=9.999$).
- **Soyster (Minimax):** Comportamento agressivo e caótico. Caça o pior cenário da amostra, escalando o custo sem tendência matemática simples de regressão.

---

# Conclusões da Etapa

- A incerteza na Função Objetivo provou ser uma estratégia de **imunidade financeira** sem causar **disrupção física** na operação das máquinas.
- O modelo em Julia demonstrou robustez técnica para alternar entre abordagens clássicas e modernas de incerteza de forma transparente.

---

# Referências Bibliográficas

- ANDRADE, João Luiz Marques de. **Modelos e algoritmos para um problema integrado de planejamento, sequenciamento, alocação de pátio e alocação de berço em terminais portuários graneleiros**. 2021. 71 f. Dissertação (Mestrado em Modelagem Matemática e Computacional) – Centro Federal de Educação Tecnológica de Minas Gerais, Belo Horizonte, 2021.
