# Análise de Desempenho de Frota através de Dados de Telemetria

Projeto em Python (Pandas e NumPy) que usa dados de telemetria para listar os 10% de veículos com pior eficiência de aceleração (27 de 266 veículos analisados, em uma base de 384) e estimar, em um cenário simulado, a economia de combustível se esses veículos operassem como os demais.

**Resultado:** os 27 veículos críticos consomem em média ~50% mais combustível em aceleração, concentram 39% do consumo em excesso da frota, e levá-los ao consumo médio dos demais representa uma economia projetada de ~R$ 270 mil por ano (cenário simulado).

### 💡 O Problema de Negócio

Veículos de uma frota podem consumir mais combustível que a média sem que isso apareça em nenhum relatório. Os dados de telemetria registram o comportamento de todos os veículos e permitem comparar um veículo com os demais para decidir quais inspecionar primeiro, em vez de inspecionar a frota inteira.

### 🧠 Hipóteses que guiaram esse projeto

* **Existem veículos que se destacam dos demais em eficiência de aceleração?**
* **✅ Confirmada.** Dos 266 veículos analisados, os 27 piores (10%) têm eficiência média de 0,10, contra 0,18 dos demais: cerca de 1,8x pior. (Eficiência = aceleração em km/h por segundo, dividida pelo fluxo de ar admitido em g/s.)

**Esses veículos consomem mais combustível?**
* **✅ Confirmada.** Em regime de aceleração, consomem em média 49,9% mais combustível que os demais e concentram 39% do consumo em excesso (acima da média dos demais) de toda a frota.

**A causa é baixa admissão de ar?**
* **❌ Refutada.** A hipótese inicial era que o problema estivesse em uma baixa taxa de admissão de ar. Os dados mostram o contrário: os veículos críticos admitem mais ar (e, portanto, queimam mais combustível) para ganhar menos velocidade. A métrica identifica quais veículos são ineficientes, mas não diz por quê. Descobrir a causa exige inspeção.

## 📈 Impacto financeiro (cenário simulado)

Se os 27 veículos críticos passassem a operar como os demais:

| Critério | Economia anual | Economia mensal |
|---|---|---|
| **Consumo (principal):** diferença de consumo estimado entre veículos saudáveis e críticos (+49,9%) | R$ 270.448,72 | ≈ R$ 22,5 mil |
| **Eficiência (teto do cenário):** razão de eficiência média entre saudáveis e críticos (1,8x) | R$ 367.585,21 | ≈ R$ 30,6 mil |

O critério de consumo é o principal porque está diretamente ligado ao combustível. O critério de eficiência é o limite superior do cenário.

**Premissas:** 22 dias úteis por mês, 8 horas por dia, 30% do tempo em aceleração (52,8 h/mês por veículo), gasolina a R$ 5,89 por litro, razão ar-combustível de 14,7 e densidade de 740 g/L. Essas premissas são suposições do projeto, não vêm dos dados de telemetria.

**Como o número é calculado:**
1. Consumo estimado a partir do ar admitido: MAF (g/s) ÷ 14,7 ÷ 740 g/L = litros por segundo.
2. Custo por hora de aceleração de um veículo crítico: litros/s × 3.600 × R$ 5,89.
3. Economia por hora: custo por hora × (1 − 1/razão), onde a razão é ≈ 1,50 (consumo) ou ≈ 1,8 (eficiência).
4. Escala: economia por hora × 27 veículos × 52,8 h/mês × 12 meses, sem arredondamento intermediário.

## 💡 Insights Principais

| Indicador | Valor |
|---|---|
| Veículos na base | 384 |
| Veículos avaliados | 266 |
| Veículos críticos | 27 |
| Eficiência média: demais vs críticos | 0,18 vs 0,10 (~1,8x) |
| Consumo dos críticos vs demais | +49,9% |
| Parcela do consumo em excesso nos críticos | 39% |
| Economia anual projetada (critério de consumo) | R$ 270.448,72 |
| Economia anual projetada (critério de eficiência, teto) | R$ 367.585,21 |

## 🔬 Sensibilidade das escolhas metodológicas

| Cenário | Analisados | Críticos | Fator | Economia anual (consumo) |
|---|---|---|---|---|
| Eficiência normalizada por tempo | 298 | 30 | 2,0x | R$ 349.326,90 |
| + mínimo de 30 leituras por veículo | 281 | 29 | 1,8x | R$ 285.995,89 |
| + intervalo máximo de 10 s entre leituras | 266 | 27 | 1,8x | R$ 270.448,72 |

O fator de desperdício e a conclusão qualitativa se mantêm nos três cenários. A estimativa financeira varia numa faixa de R$ 270 mil a R$ 350 mil por ano pelo critério de consumo. Dos 27 críticos finais, 22 já estavam na lista do cenário anterior. Os limites de 30 leituras e 10 s são escolhas de julgamento, e a versão final adota a mais conservadora.

## 🛠️ Tecnologias e Metodologia

**Linguagem:** Python
**Bibliotecas:** Pandas (tratamento e agregação) e NumPy (estatística).

**Processos:**
1. **Data Cleaning:** ordenação por veículo, viagem e tempo; remoção de intervalos nulos, de intervalos acima de 10 s e de veículos com menos de 30 leituras válidas.
2. **Feature Engineering:** variação de velocidade e de tempo entre leituras consecutivas do mesmo veículo e da mesma viagem; aceleração em km/h por segundo; eficiência de aceleração por grama de ar admitido.
3. **Comparação de Eficiência e Consumo (Críticos vs. Demais):** comparação entre o ganho de velocidade e o fluxo de ar admitido (MAF) para identificar veículos com menor eficiência de aceleração e maior consumo estimado, sem assumir causalidade direta sem inspeção.
4. **Cálculo de ROI:** projeção financeira baseada na manutenção da frota crítica, pelo critério de consumo (principal) e pelo de eficiência (teto).

## 🗺️ RoadMap do Projeto

**Criação de métricas de desempenho e amostragem global da base de dados:**
- **Modelagem dos dados:** variação de velocidade e de tempo entre leituras consecutivas do mesmo veículo e viagem (base ordenada por `VehId`, `Trip` e `Timestamp`), e eficiência de aceleração (km/h por segundo ganhos por g/s de ar admitido). Filtros: aceleração real (variação de velocidade > 0), motor em carga (MAF > 2 g/s), intervalo entre leituras maior que 0 e de até 10 s, e mínimo de 30 leituras válidas por veículo.
- **Consumo estimado:** conversão do ar admitido em litros de combustível (razão ar-combustível e densidade), comparação do consumo médio dos críticos com o dos demais e cálculo da parcela do excesso concentrada nos críticos.
- **Análise individual por veículo:** média da eficiência de cada veículo e definição do limiar dos 10% piores (quantil 10%), listando os IDs críticos.
- **Impacto financeiro:** custo por hora de aceleração e projeção mensal e anual, pelos dois critérios (consumo e eficiência).

## 🔧 Correção metodológica

A primeira versão calculava a variação de velocidade com `diff()` direto na base, que estava embaralhada. Isso comparava leituras de veículos e viagens diferentes e criava acelerações que não existiram. A versão atual ordena por veículo, viagem e tempo e calcula a variação apenas dentro de cada viagem, além de normalizar pelo intervalo entre leituras, que não é regular (mediana de 10 s). Os números deste README refletem a versão corrigida.

## ⚠️ Limitações

- **É uma triagem, não um diagnóstico.** Eficiência baixa pode refletir tipo de veículo, carga ou rota, e não necessariamente defeito.
- **A economia é um cenário simulado.** Assume que os veículos críticos chegariam ao desempenho médio dos demais, e parte das premissas (30% do tempo em aceleração, jornada, preço do combustível) é fixa e igual para todos os veículos.
- **O consumo é estimado, não medido.** Vem do ar admitido (MAF) com mistura ideal, não de um medidor de combustível.
- **A razão ar-combustível de 14,7 vale para gasolina.** Para outros combustíveis ou motores híbridos, a conversão para consumo muda.
- **Amostragem irregular e escolhas de corte.** Os limites de 30 leituras e 10 s são escolhas de julgamento. Os 118 veículos fora da análise (384 − 266) ficaram de fora por não terem leituras de aceleração válidas suficientes.

---


▶️ Como executar
bash
pip install pandas numpy
python telemetria_frota.py vehicle_data.csv

O arquivo telemetria_frota.py concentra as premissas no bloco de configuração do início, e o resultado completo aparece no terminal.

📖 Documentação detalhada

Passo a passo técnico e lógica estatística no artigo do Medium:

👉 Leia o artigo no Medium

Analista: Bernardo Samôr


## 📖 Documentação Detalhada
Para entender o passo a passo técnico e a lógica estatística aplicada neste estudo, confira meu artigo completo no Medium:

👉 [**Leia o artigo no Medium**](https://medium.com/@bernardosamor18/elevando-faturamento-de-empresa-de-transporte-com-otimiza%C3%A7%C3%A3o-de-frota-a-partir-de-dados-de-ab3f7f4cf473)

---
**Analista:** [Bernardo Samôr](https://github.com/bernardosamor)
