# Análise de Desempenho de Frota através de Dados de Telemetria

Projeto em Python (Pandas e NumPy) que usa dados de telemetria para listar os 10% de veículos com pior eficiência de aceleração (27 de 266 veículos analisados, em uma base de 384) e estimar, em um cenário simulado, a economia de combustível se esses veículos operassem como os demais. Para cada veículo crítico, o projeto também gera um relatório de diagnóstico de inspeção (CSV e Excel), com prioridade, motivo e ação sugerida, redigido por IA e validado pelo código.

Resultado: os 27 veículos críticos consomem em média ~50% mais combustível em aceleração, concentram 39% do consumo em excesso da frota, e levá-los ao consumo médio dos demais representa uma economia projetada de ~R$ 270 mil por ano (cenário simulado). No relatório de diagnóstico, 6 veículos ficam com prioridade alta, 9 com média e 12 com baixa.

### 💡 O Problema de Negócio

Veículos de uma frota podem consumir mais combustível que a média sem que isso apareça em nenhum relatório. Os dados de telemetria registram o comportamento de todos os veículos e permitem comparar um veículo com os demais para decidir quais inspecionar primeiro, em vez de inspecionar a frota inteira. O relatório de diagnóstico transforma essa lista em um documento que a equipe de manutenção pode abrir e usar para priorizar as inspeções.

### 🧠 Hipóteses que guiaram esse projeto

* **Existem veículos que se destacam dos demais em eficiência de aceleração?**
* **✅ Confirmada.** Dos 266 veículos analisados, os 27 piores (10%) têm eficiência média de 0,10, contra 0,18 dos demais: cerca de 1,8x pior. (Eficiência = aceleração em km/h por segundo, dividida pelo fluxo de ar admitido em g/s.)

**Esses veículos consomem mais combustível?**
* **✅ Confirmada.** Em regime de aceleração, consomem em média 49,9% mais combustível que os demais e concentram 39% do consumo em excesso (acima da média dos demais) de toda a frota.

**A causa é baixa admissão de ar?**
* **❌ Refutada.** A hipótese inicial era que o problema estivesse em uma baixa taxa de admissão de ar. Os dados mostram o contrário: os veículos críticos admitem mais ar (e, portanto, queimam mais combustível) para ganhar menos velocidade. A métrica identifica quais veículos são ineficientes, mas não diz por quê. Descobrir a causa exige inspeção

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
| Prioridade no relatório de diagnóstico (alta/média/baixa) | 6 veículos / 9 veículos / 12 veículos |

### 📋 Relatório de diagnóstico de inspeção

Uma segunda etapa lê a lista de veículos críticos (veiculos_criticos.csv) e gera, para cada um, um diagnóstico com prioridade, motivo e ação sugerida. O resultado é salvo em CSV e Excel, com data e hora no nome, para comparar versões entre execuções.

**Divisão de responsabilidades:**

* **Pandas e regras do código:** calculam todos os números, definem a prioridade e escolhem a ação sugerida. Nenhum número passa pela IA.
* **IA (Gemini, modelo gemini-3.5-flash-lite):** redige apenas o motivo, descrevendo o sintoma com os números fornecidos. Não afirma causa nem recomenda ação no motivo.
* **Validação e fallback:** cada texto passa por verificações antes de ser aceito. Se for reprovado nas 3 tentativas, ou se a IA falhar, entra um diagnóstico por regras fixas. Sempre sai um resultado.

**Prioridade:** definida pelo consumo do veículo em relação à média dos demais veículos (a média saudável).

| Prioridade | Consumo vs Média Saudável | Ação sugerida (padrão) |
|---|---|---|
| alta | 75% acima ou mais | Realizar inspeção geral imediata. |
| média | de 40% a menos de 75% acima | Realizar inspeção geral na próxima revisão programada. |
| baixa | menos de 40% acima, ou abaixo da média | Apenas acompanhar o consumo e reavaliar na próxima análise. |

Os limites de 75% e 40% são escolhas do projeto (LIMITE_ALTA e LIMITE_MEDIA em fallback.py). A ação é sempre a padrão da prioridade, aplicada pelo código: a IA não decide a ação, o que mantém o relatório uniforme.

**Validações do texto da IA.** O motivo é reprovado, e a IA tenta de novo, se:

* tiver códigos ou sequências de escape;
* não tiver acentuação;
* contiver número negativo;
* trouxer recomendação dentro do motivo;
* disser "acima" quando o consumo está abaixo da média (ou o contrário);
* citar termos proibidos (por exemplo ar admitido, sensor, injeção ou motor);
* trocar o id do veículo ou a prioridade informada.

**Colunas do relatório:**

| Coluna | Descrição |
|---|---|
| ranking | Posição entre os críticos, ordenada pela eficiência de aceleração |
| veiculo | Identificador do veículo |
| prioridade | alta, media ou baixa |
| motivo | Descrição do sintoma com os números principais |
| acao_sugerida | Ação padrão da prioridade |
| origem | ia ou fallback |
| eficiencia_vs_media_saudavel_pct | Eficiência de aceleração em % da média saudável |
| consumo_vs_media_saudavel_pct | Diferença do consumo em relação à média saudável (negativo = abaixo da média) |
| consumo_L_por_hora | Consumo médio estimado em litros por hora |
| amostras | Quantidade de leituras válidas do veículo |

**Ranking e prioridade medem coisas diferentes.** O ranking segue a eficiência de aceleração, que é o critério que define os críticos. A prioridade segue o consumo. Por isso um veículo pode estar no topo do ranking com prioridade baixa (como o veículo 555, 5º do ranking). Quatro dos 27 críticos (235, 357, 407 e 276) consomem menos que a média dos demais: a eficiência os incluiu na lista, mas o consumo os coloca em prioridade baixa, e o texto deles diz "abaixo da média".

### 🔬 Sensibilidade das escolhas metodológicas

| Cenário | Analisados | Críticos | Fator | Economia anual (consumo) |
|---|---|---|---|
| Eficiência normalizada por tempo | 298 | 30 | 2,0x | R$ 349.326,90 |
| + mínimo de 30 leituras por veículo | 281 | 29 | 1,8x | R$ 285.995,89 |
| + intervalo máximo de 10 s entre leituras | 266 | 27 | 1,8x | R$ 270.448,72 |

O fator de desperdício e a conclusão qualitativa se mantêm nos três cenários. A estimativa financeira varia numa faixa de R$ 270 mil a R$ 350 mil por ano pelo critério de consumo. Dos 27 críticos finais, 22 já estavam na lista do cenário anterior. Os limites de 30 leituras e 10 s são escolhas de julgamento, e a versão final adota a mais conservadora.

## 🛠️ Tecnologias e Metodologia

**Linguagem:** Python
**Bibliotecas:** Pandas (tratamento e agregação) e NumPy (estatística), openpyxl (relatório em Excel), Pydantic (validação do formato do diagnóstico), python-dotenv (chave de API) e google-genai (API do Gemini).

**Processos:**
1. **Data Cleaning:** ordenação por veículo, viagem e tempo; remoção de intervalos nulos, de intervalos acima de 10 s e de veículos com menos de 30 leituras válidas.
2. **Feature Engineering:** variação de velocidade e de tempo entre leituras consecutivas do mesmo veículo e da mesma viagem; aceleração em km/h por segundo; eficiência de aceleração por grama de ar admitido.
3. **Comparação de Eficiência e Consumo (Críticos vs. Demais):** comparação entre o ganho de velocidade e o fluxo de ar admitido (MAF) para identificar veículos com menor eficiência de aceleração e maior consumo estimado, sem assumir causalidade direta sem inspeção.
4. **Cálculo de ROI:** projeção financeira baseada na manutenção da frota crítica, pelo critério de consumo (principal) e pelo de eficiência (teto).
5. **Relatório de diagnóstico:** prioridade e ação definidas por regras no código, motivo redigido pela IA com validação e fallback por regras, e exportação em CSV e Excel.


## 🗺️ RoadMap do Projeto

**Criação de métricas de desempenho e amostragem global da base de dados:**
* **Modelagem dos dados:** variação de velocidade e de tempo entre leituras consecutivas do mesmo veículo e viagem (base ordenada por `VehId`, `Trip` e `Timestamp`), e eficiência de aceleração (km/h por segundo ganhos por g/s de ar admitido). Filtros: aceleração real (variação de velocidade > 0), motor em carga (MAF > 2 g/s), intervalo entre leituras maior que 0 e de até 10 s, e mínimo de 30 leituras válidas por veículo.
* **Consumo estimado:** conversão do ar admitido em litros de combustível (razão ar-combustível e densidade), comparação do consumo médio dos críticos com o dos demais e cálculo da parcela do excesso concentrada nos críticos.
* **Análise individual por veículo:** média da eficiência de cada veículo e definição do limiar dos 10% piores (quantil 10%), listando os IDs críticos.
* **Impacto financeiro:** custo por hora de aceleração e projeção mensal e anual, pelos dois critérios (consumo e eficiência).
* **Relatório de diagnóstico (CSV e XLSX):** prioridade por faixas de consumo, ação padrão por prioridade, motivo redigido por IA com validações e fallback, e arquivos datados para comparar versões.

## 🔧 Correção metodológica

A primeira versão calculava a variação de velocidade com diff() direto na base, que estava embaralhada. Isso comparava leituras de veículos e viagens diferentes e criava acelerações que não existiram. A versão atual ordena por veículo, viagem e tempo e calcula a variação apenas dentro de cada viagem, além de normalizar pelo intervalo entre leituras, que não é regular (mediana de 10 s). Os números deste README refletem a versão corrigida, e o relatório de diagnóstico parte da lista de críticos já corrigida.

**Correção no relatório de diagnóstico.** A IA chegou a escrever "4% acima" para um veículo que consumia menos que a média, porque o prompt usava "acima" fixo mesmo com valor negativo. O prompt agora informa o consumo como percentual positivo com "acima" ou "abaixo" conforme o sinal real, e o código valida a direção no texto como segunda camada.

## ⚠️ Limitações

* **É uma triagem, não uma conclusão sobre a causa.** O diagnóstico do relatório descreve o sintoma e a prioridade. Eficiência baixa pode refletir tipo de veículo, carga ou rota, e não necessariamente defeito. A causa exige inspeção.
* **A economia é um cenário simulado.** Assume que os veículos críticos chegariam ao desempenho médio dos demais, e parte das premissas (30% do tempo em aceleração, jornada, preço do combustível) é fixa e igual para todos os veículos.
* **O consumo é estimado, não medido.** Vem do ar admitido (MAF) com mistura ideal, não de um medidor de combustível.
* **A razão ar-combustível de 14,7 vale para gasolina.** Para outros combustíveis ou motores híbridos, a conversão para consumo muda.
* **Amostragem irregular e escolhas de corte.** Os limites de 30 leituras e 10 s são escolhas de julgamento. Os 118 veículos fora da análise (384 − 266) ficaram de fora por não terem leituras de aceleração válidas suficientes.
* **Prioridade baseada só no consumo.** Os limites de 75% e 40% são escolhas do projeto, sem calibração com dados reais de manutenção, e a prioridade não pondera o número de amostras: veículos com poucas leituras (a partir de 35) têm menos confiança estatística.
* **O texto da IA varia entre execuções.** Os números, a prioridade e a ação não variam. O motivo é redigido livremente dentro das regras de validação.

---


▶️ Como executar
bash
pip install -r requiremnt.txt

1. Análise: gera a lista de veículos críticos (veiculos_criticos.csv) e o impacto financeiro.

bash
|---|
python telemetria_frota.py 
vehicle_data.csv

O arquivo telemetria_frota.py concentra as premissas no bloco de configuração do início, e o resultado completo aparece no terminal.

2. Relatório de diagnóstico: crie um arquivo .env na raiz com a chave do Google AI Studio (GEMINI_API_KEY=sua_chave) e execute:

bash
|---|
python main.py           (com IA (Gemini), com fallback automático)
python main.py --sem-ia  (só com as regras, sem chamar o Gemini)

Os relatórios ficam em saidas/, com o nome diagnosticos_inspecao_AAAA-MM-DD_HHMMSS (CSV e XLSX). Feche o Excel antes de rodar, porque um arquivo aberto pode impedir a gravação. A chave fica no .env, que não deve ser enviado ao Git.

Arquivos do relatório: main.py (fluxo e exportação), ia_diagnostico.py (prompt, chamada ao Gemini e validações), fallback.py (prioridade, ações padrão e diagnóstico por regras) e schemas.py (formato do diagnóstico).

---
**Analista:** [Bernardo Samôr](https://github.com/bernardosamor)
