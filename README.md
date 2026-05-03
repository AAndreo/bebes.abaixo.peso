
# Bebês abaixo do peso | Machine Learning auxiliando na diminuição da incidência

<img width="100%" src="img/capa.jpg">

## Contexto
O governo está com uma ação para diminuir a incidência de bebês abaixo do peso (desnutrição). O objetivo é indicar quais são as grávidas que tem probabilidade de passar esse dilema com seus bebês. 

Mas eles ainda não sabem como automatizar isso, visto que:
1.	Não sabem como chegar nessa probabilidade, e
2.	Não sabem definir a partir de qual probabilidade recomendar ir ao médico

## O desafio é:
 - Fazer todos os possíveis modelos para esse caso e escolher o melhor.
 - Do melhor modelo devemos apresentar possíveis sugestões de corte na probabilidade.

## Nossos dados
Eles disponibilizarão enfermeiras que farão a coleta de dados com as mulheres grávidas e na sequência já querem oferecer para a enfermeira a recomendação de avisar a mulher grávida se ele deve procurar um centro médico ou não.

* [Dicionário de dados](md/dicionario_dados.md)

## Análise exploratória de dados
* [Análise Univariada](bebes_abaixo_peso/eda_univariada.ipynb)
* [Análise Bivariada](bebes_abaixo_peso/eda_bivariada.ipynb)

#### Conclusões sobre o nível de associação entre as variáveis independentes numéricas e ABAIXOPESO (target)
- Os boxplots têm muita sobreposição entre classes.

Educação da mãe (MEDUC)
 - menor escolaridade -> maior risco
 - maior escolaridade -> menor risco

Educação do pai (PEDUC)
- correlação com educação da mãe (PEDUC - MEDUC:  0.707419)

Cigarros e Alcool por dia (ALCOOLDIA e CIGARROSDIA)
- Grande concentração em 0
- Pode funcionar melhor usando categorias FUMA_cat e BEBE_cat

Idade da mãe (MIDADE)
- maior risco em mães muito jovens
- menor risco em idade intermediária
- leve aumento depois
- Isso sugere relação não linear

Idade do pai (PIDADE)
- correlação com idade da mãe (PIDADE - MIDADE:  0.755824)

Variáveis de histórico reprodutivo
- NUMGRAVTOTAL - correlação com FILHOSVIVOS: 0.822668 
    - Como NUMGRAVTOTAL = 1 + NASCMORTO + ABORTOS + FILHOSVIVOS
        - Podemos manter NASCMORTO + ABORTOS + FILHOSVIVOS

- Distribuição extremamente assimétrica - maioria dos casos 0 ou 1
    - FILHOSVIVOS
    - ABORTOS
    - ANOSNASCVIDA
    - ANOSMORTEFETAL
- NASCMORTO - maioria dos casos 0

#### Resultados do nível de associação entre as variáveis independentes categóricas e ABAIXOPESO (target).
- Existe associação entre as variáveis ESTCIVIL_cat e ABAIXOPESO.
- Existe associação entre as variáveis BEBE_cat e ABAIXOPESO.
- Existe associação entre as variáveis FUMA_cat e ABAIXOPESO.
- Existe associação entre as variáveis DOENCAPULMONAR_cat e ABAIXOPESO.
- Existe associação entre as variáveis HYDRAMNIOS_cat e ABAIXOPESO.
- Existe associação entre as variáveis HIPERCRO_cat e ABAIXOPESO.
- Existe associação entre as variáveis HIPER_cat e ABAIXOPESO.
- Existe associação entre as variáveis ECLAMPSIA_cat e ABAIXOPESO.
- Existe associação entre as variáveis COLOUTINCO_cat e ABAIXOPESO.
- Existe associação entre as variáveis REMEDIOINFANTIL_cat e ABAIXOPESO.
- Existe associação entre as variáveis PREMATURO_cat e ABAIXOPESO.
- Existe associação entre as variáveis DOENCARENAL_cat e ABAIXOPESO.
- Existe associação entre as variáveis SANGRAUTERINO_cat e ABAIXOPESO.
- Existe associação entre as variáveis ULTRA_cat e ABAIXOPESO.
- Existe associação entre as variáveis ULTNASC_cat e ABAIXOPESO.
- Não existe associação entre as variáveis ANEMIA_cat e ABAIXOPESO.
- Não existe associação entre as variáveis DOENCACARDIACA_cat e ABAIXOPESO.
- Não existe associação entre as variáveis DIABETES_cat e ABAIXOPESO.
- Não existe associação entre as variáveis HERPES_cat e ABAIXOPESO.
- Não existe associação entre as variáveis HEMOGLOB_cat e ABAIXOPESO.
- Não existe associação entre as variáveis RHSENSIVEL_cat e ABAIXOPESO.
- Não existe associação entre as variáveis AMNIO_cat e ABAIXOPESO.

#### Observações sobre a relação linear entre as variáveis independentes numéricas e a variável y (target)
- Variáveis não lineares - transformar em binadas
    - PIDADE
    - MIDADE
    - ANOSNASCVIDA
    - ANOSMORTEFETAL
    - PRENATAL
    - NASCMORTO
- Variáveis lineares - manter continuas
    - MEDUC
    - PEDUC
    - ABORTOS
    - FILHOSVIVOS
    - NUMGRAVTOTAL
- Variáveis fracas
    - CIGARROSDIA - Descartar - Irei utilizar FUMA_cat | 1-sim, 0-Não
    - ALCOOLDIA - Descartar - Irei utilizar BEBE_cat | 1-sim, 0-Não

#### Observações sobre as variáveis que possuem valores ausentes.
- Variáveis com alta taxa
    - ANOSMORTEFETAL : 76.94% 
    - ANOSNASCVIDA : 45.94%
    - PEDUC : 21% 
    - PIDADE : 21%
- As variáveis PRENATAL, MEDUC, ALCOOLDIA, CIGARROSDIA, NUMGRAVTOTAL, FUMA, ABORTOS, BEBE, NASCMORTO, FILHOSVIVOS também possuem valores ausentes, porém com percentuais bem baixos, variando entre 0.03% a 0.95%.

#### Estratégias gerais para tratamento das variáveis com valores ausentes
- Todas as mulheres na base de dados estão grávidas -> NUMGRAVTOTAL default = 1.
- Variáveis float_to_categóricas: se `X is NaN` → `X = "missing"` (cria uma nova categoria para a variável).
    - ['ESTCIVIL',
 'BEBE',
 'FUMA',
 'ANEMIA',
 'DOENCACARDIACA',
 'DOENCAPULMONAR',
 'DIABETES',
 'HERPES',
 'HYDRAMNIOS',
 'HEMOGLOB',
 'HIPERCRO',
 'HIPER',
 'ECLAMPSIA',
 'COLOUTINCO',
 'REMEDIOINFANTIL',
 'PREMATURO',
 'DOENCARENAL',
 'RHSENSIVEL',
 'SANGRAUTERINO',
 'AMNIO',
 'ULTRA',
 'ULTNASC']

- Variáveis numéricas: Criar uma coluna flag de missing → `X_is_missing` = 1 se está nula (NaN), 0 se não está.
    - útil porque às vezes o fato de estar ausente é informativo.
    - Assim o modelo consegue distinguir: “valor real” e “valor imputado”.
    - FILHOSVIVOS: Nessa variável até 75% dos casos FILHOSVIVOS = 1 ➡ imputar mediana.
    - ABORTOS: Nessa variável até 50% dos casos ABORTOS = 0 ➡ imputar mediana.
    - NASCMORTO: Nessa variável até 75% dos casos NASCMORTO = 0 ➡ imputar mediana.
    - MEDUC: Nessa variável até 50% dos casos MEDUC = 12 ➡ imputar mediana.
    - PRENATAL: Nessa variável até 50% dos casos PRENATAL = 2 ➡ imputar mediana.  
    - PIDADE: ➡ imputar mediana.
    - PEDUC: ➡ imputar mediana.


- Variáveis com maiores taxas de valores ausentes
    - Transformar em variáveis categóricas    
    - ANOSNASCVIDA: 
        - Verifiquei que dos 7838 casos de ANOSNASCVIDA = NaN, 6138 (78%) casos são de mulheres na sua primeira gravidez (1 + NASCMORTO + ABORTOS + FILHOSVIVOS) <= 1
        - Verifiquei que dos 7838 casos de ANOSNASCVIDA = NaN, 1611 (20%) casos são de mulheres com mais de uma gravidez (1 + NASCMORTO + ABORTOS + FILHOSVIVOS) > 1, mas sem filhos vivos ou nascidos vivos que morreram (NASCMORTO + FILHOSVIVOS == 0)   
        - criar a variável categórica tempo_ultnascvida
        - se (1 + NASCMORTO + ABORTOS + FILHOSVIVOS) <= 1 -> tempo_ultnascvida = "nao_se_aplica" -> primeira gravidez.
        - se (1 + NASCMORTO + ABORTOS + FILHOSVIVOS) > 1 E (NASCMORTO + FILHOSVIVOS) = 0 -> tempo_ultnascvida = "nao_se_aplica" -> mais de uma gravidez e sem filhos vivos ou nascidos vivos que morreram.
        - se (NASCMORTO + FILHOSVIVOS) > 0 e ANOSNASCVIDA <= 2 -> tempo_ultnascvida = "recente".
        - se (NASCMORTO + FILHOSVIVOS) > 0 e ANOSNASCVIDA <= 4 -> tempo_ultnascvida = "intervalo_curto".
        - se (NASCMORTO + FILHOSVIVOS) > 0 e ANOSNASCVIDA <= 7 -> tempo_ultnascvida = "medio".
        - se (NASCMORTO + FILHOSVIVOS) > 0 e ANOSNASCVIDA > 7 -> tempo_ultnascvida = "longo".
        - se (NASCMORTO + FILHOSVIVOS) > 0 e ANOSNASCVIDA = NaN -> tempo_ultnascvida = "desconhecido".
    - ANOSMORTEFETAL: Verifiquei que dos 13127 casos de ANOSMORTEFETAL = NaN, 6138 (47%) casos são de mulheres na sua primeira gravidez (1 + NASCMORTO + ABORTOS + FILHOSVIVOS) <= 1.
        - criar a variável categórica tempo_ult_morte_fetal
        - se (1 + NASCMORTO + ABORTOS + FILHOSVIVOS) <= 1 -> tempo_ult_morte_fetal = "nao_se_aplica" -> primeira gravidez.
        - se ANOSMORTEFETAL <= 2 -> tempo_ult_morte_fetal = "recente".
        - se ANOSMORTEFETAL <= 4 -> tempo_ult_morte_fetal = "intervalo_curto".
        - se ANOSMORTEFETAL <= 7 -> tempo_ult_morte_fetal = "medio".
        - se ANOSMORTEFETAL > 7 -> tempo_ult_morte_fetal = "longo".
        - se ANOSMORTEFETAL = NaN -> tempo_ult_morte_fetal = "desconhecido".  

## Qual é a história que os dados nos contaram?
* [Odds Ratio](bebes_abaixo_peso/odds_ratio.ipynb)
#### Com a interpretação das Odds Ratios, chegamos a essas conclusões:
- OR ABORTOS - 1.106813
    - Para cada aumento de uma unidade no número de abortos, a chance do bebe nascer abaixo do peso aumentam em 10,68%, mantendo constantes as demais variáveis.
- OR BEBE_cat_1 - 2.078960
    - A chance de uma mulher grávida ter um bebe abaixo do peso quando ela bebe, é 108% maior do qua a chance dela ter o bebe abaixo do peso, quando ela não bebe.
- OR COLOUTINCO_cat_1 - 6.443168    
    - A chance de uma mulher grávida ter um bebe abaixo do peso quando ela apresenta quadro de colo do utero incompetente, é 544% maior do que a chance dela ter o bebe abaixo do peso, quando ela não apresenta o quadro de colo do utero incompetente.
- OR DOENCAPULMONAR_cat_1 - 1.397387
    - A chance de uma mulher grávida ter um bebe abaixo do peso quando ela apresenta quadro de doença pulmonar, é 39% maior do que a chance dela ter o bebe abaixo do peso, quando ela não apresenta o quadro de doença pulmonar.   
- OR DOENCARENAL_cat_1 - 1.945939    
    - A chance de uma mulher grávida ter um bebe abaixo do peso quando ela apresenta quadro de doença renal, é 94% maior do que a chance dela ter o bebe abaixo do peso, quando ela não apresenta o quadro de doença renal.    
- OR - ECLAMPSIA_cat_1 - 14.982999
    - A chance de uma mulher grávida ter um bebe abaixo do peso quando ela apresenta o quadro de eclâmpsia, é 1398% maior do que a chance dela ter o bebe abaixo do peso quando ela não apresenta o quadro de eclâmpsia.
- OR ESTCIVIL_cat_2 - 1.623882
    - A chance de uma mulher grávida ter um bebe abaixo do peso quando ela não é casada, é 62,39% maior do qua a chance dela ter o bebe abaixo do peso, quando ela é casada. 
- OR FILHOSVIVOS - 1.098144
    - Para cada aumento de uma unidade no número de filhos vivos, a chance do bebe nascer abaixo do peso aumentam em 9,81%, mantendo constantes as demais variáveis.
- OR FUMA_cat_1 - 1.922199
    - A chance de uma mulher grávida ter um bebe abaixo do peso quando ela fuma, é 92% maior do que a chance dela ter o bebe abaixo do peso, quando ela não fuma.
- OR HIPERCRO_cat_1 - 2.348912     
    - A chance de uma mulher grávida ter um bebe abaixo do peso quando ela apresenta o quadro de hipertensão crônica, é 134% maior do qua a chance dela ter o bebe abaixo do peso, quando ela não apresenta o quadro de hipertensão crônica. 
- OR HIPER_cat_1 - 3.995347
    - A chance de uma mulher grávida ter um bebe abaixo do peso quando ela apresenta quadro de hipertensão, é 299% maior do que a chance dela ter o bebe abaixo do peso, quando ela não apresenta o quadro de hipertensão.
- OR HYDRAMNIOS_cat_1 - 4.225767
    - A chance de uma mulher grávida ter um bebe abaixo do peso quando ela apresenta quadro de hydramnios, é 322% maior do que a chance dela ter o bebe abaixo do peso, quando ela não apresenta o quadro de hydramnios.
- OR MEDUC - 0.977845
    - Para cada aumento de uma unidade no número de anos completos de estudo da mulher grávida, a chance do bebe nascer abaixo do peso diminue em 2,21%, mantendo constantes as demais variáveis.
- OR MIDADE_cat_29_32 x MIDADE_cat_0_20 (casela) - 0.902906
    - A chance de uma mulher grávida ter um bebe abaixo do peso quando sua idade esta na faixa entre 29 a 32 anos, é 9,7% menor do que a chance dela ter o bebe abaixo do peso, quando sua idade é até 20 anos.
- OR NASCMORTO - 1.557750    
    - Para cada aumento de uma unidade no número de nascidos vivos anteriores que agora estão mortos da mulher grávida, a chance do bebe nascer abaixo do peso aumenta em 55,77%, mantendo constantes as demais variáveis.
- OR PEDUC - 0.967865    
    - Para cada aumento de uma unidade no número de anos completos de estudo do pai, a chance do bebe nascer abaixo do peso diminue em 3,21%, mantendo constantes as demais variáveis.
- OR PIDADE_cat_24_27 x PIDADE_cat_0_23 (casela) - 0.858298
    - A chance de uma mulher grávida ter um bebe abaixo do peso quando a idade do pai esta na faixa entre 24 a 27 anos, é 14,17% menor do que a chance dela ter o bebe abaixo do peso, quando a idade do pai é até 23 anos.
- OR PIDADE_cat_28_31 x PIDADE_cat_0_23 (casela) - 1.130851
    - A chance de uma mulher grávida ter um bebe abaixo do peso quando a idade do pai esta na faixa entre 28 a 31 anos, é 13% maior do que a chance dela ter o bebe abaixo do peso, quando a idade do pai é até 23 anos.
- OR PREMATURO_cat_1 - 4.776992
    - A chance de uma mulher grávida ter um bebe abaixo do peso quando ela já teve algum bebe prematuro, é 377% maior do que a chance dela ter o bebe abaixo do peso, quando ela não teve algum bebe prematuro.
- OR PRENATAL_cat_2_meses x PRENATAL_cat_1_mes (casela) - 0.803888
    - A chance de uma mulher grávida ter um bebe abaixo do peso quando os meses de cuidados com pré-natal desde que a gravidez começou é de 2 meses, é 19,61% menor do que a chance dela ter o bebe abaixo do peso, quando os meses de cuidados com pré-natal desde que a gravidez começou é de 1 mes.
- OR PRENATAL_cat_3_meses x PRENATAL_cat_1_mes (casela) - 0.713949
    - A chance de uma mulher grávida ter um bebe abaixo do peso quando os meses de cuidados com pré-natal desde que a gravidez começou é de 3 meses, é 28,6% menor do que a chance dela ter o bebe abaixo do peso, quando os meses de cuidados com pré-natal desde que a gravidez começou é de 1 mes.    
- OR PRENATAL_cat_mais_3_meses x PRENATAL_cat_1_mes (casela) - 0.717135
    - A chance de uma mulher grávida ter um bebe abaixo do peso quando os meses de cuidados com pré-natal desde que a gravidez começou é de mais de 3 meses, é 28,28% menor do que a chance dela ter o bebe abaixo do peso, quando os meses de cuidados com pré-natal desde que a gravidez começou é de 1 mes.      
- OR REMEDIOINFANTIL_cat_1 - 0.178372
    - A chance de uma mulher grávida ter um bebe abaixo do peso quando ela fez uso do remédio (Infanti 400+mg), é 82% menor do que a chance dela ter o bebe abaixo do peso, quando ela não fez uso do remédio (Infanti 400+mg).
- OR SANGRAUTERINO_cat_1 - 5.866882
    - A chance de uma mulher grávida ter um bebe abaixo do peso quando ela teve sangramento uterino, é 486% maior do que a chance dela ter o bebe abaixo do peso, quando ela não teve sangramento uterino.
- OR ULTRA_cat_1 - 0.842762    
    - A chance de uma mulher grávida ter um bebe abaixo do peso quando ela fez ultra-som, é 15,72% menor do que a chance dela ter o bebe abaixo do peso, quando ela não fez ultra-som.
- OR tempo_ultnascvida_longo x tempo_ultnascvida_curto_intervalo (casela) - 1.524394
    - A chance de uma mulher grávida ter um bebe abaixo do peso quando o número de anos desde o nascimento com vida é um intervalo longo, é 52,43% maior do que a chance dela ter o bebe abaixo do peso, quando o número de anos desde o nascimento com vida é um intervalo curto. 
- OR tempo_ultnascvida_nao_se_aplica x tempo_ultnascvida_curto_intervalo (casela) - 1.836803
    - A chance de uma mulher grávida ter um bebe abaixo do peso quando o número de anos desde o nascimento com vida é um intervalo "não se aplica", é 83,68% maior do que a chance dela ter o bebe abaixo do peso, quando o número de anos desde o nascimento com vida é um intervalo curto. 
- OR tempo_ultnascvida_recente x tempo_ultnascvida_curto_intervalo (casela) - 1.145234
    - A chance de uma mulher grávida ter um bebe abaixo do peso quando o número de anos desde o nascimento com vida é um intervalo recente, é 14,52% maior do que a chance dela ter o bebe abaixo do peso, quando o número de anos desde o nascimento com vida é um intervalo curto.     

#### Como interpretar um Odds Ratio
- OR = 1 → não altera o risco
- OR > 1 → aumenta o risco
- OR < 1 → reduz o risco

#### Principais fatores de risco

Esses são os que mais chamam atenção:

* Muito fortes (OR > 4)
    - ECLAMPSIA_cat_1 → 14.98 : Altíssimo risco (quase 15x maior)
    - COLOUTINCO_cat_1 → 6.44
    - SANGRAUTERINO_cat_1 → 5.86
    - PREMATURO_cat_1 → 4.78
    - HYDRAMNIOS_cat_1 → 4.22
    - HIPER_cat_1 → 3.99

    * Interpretação: Essas variáveis são fortes marcadores clínicos de risco e deveriam pesar muito em qualquer decisão de encaminhamento.

* Fatores de risco moderado (OR ~1.5 a 3)
    - BEBE_cat_1 → 2.08
    - FUMA_cat_1 → 1.92
    - DOENCARENAL_cat_1 → 1.95
    - ESTCIVIL_cat_2 → 1.62
    - NASCMORTO → 1.56
    - DOENCAPULMONAR_cat_1 → 1.39
    - tempo_ultnascvida_nao_se_aplica → 1.83
    - HIPERCRO_cat_1 → 2.34

    * Aqui temos fatores importantes, mas não críticos isoladamente.

* Fatores com impacto leve
    - FILHOSVIVOS → 1.098
    - ABORTOS → 1.106
    - PIDADE_cat_28_31 → 1.13
    - tempo_ultnascvida_recente → 1.14

    - Pequeno aumento de risco, mais úteis no conjunto do modelo do que isoladamente.

* Fatores protetores (OR < 1), mais relevantes:
    - REMEDIOINFANTIL_cat_1 → 0.18
    - PRENATAL_cat_3_meses → 0.71
    - PRENATAL_cat_mais_3_meses → 0.71
    - PRENATAL_cat_2_meses → 0.80

    * Interpretação: Pré-natal reduz significativamente o risco    

## Modelos de Machine Learning

* [Machine Learning](bebes_abaixo_peso/ml.ipynb)

Em nosso projeto utilizamos modelos:
* Lineares: LogisticLasso, LogisticRidge e LogisticElasticNet
* Arvores de Decisão: DecisionTree, RandomForest e XGBoost

#### Desempenho no conjunto de teste para todos os modelos:
    - Modelo: DecisionTree | Acurácia: 0.6382 | AUC: 0.6961
    - Modelo: RandomForest | Acurácia: 0.6609 | AUC: 0.7203
    - Modelo: XGBoost | Acurácia: 0.6615 | AUC: 0.7202
    - Modelo: LogisticLasso | Acurácia: 0.6611 | AUC: 0.7169
    - Modelo: LogisticRidge | Acurácia: 0.6615 | AUC: 0.7168
    
![alt text](image.png)    

Através dos resultados acima obtidos, selecionamos o modelo `XGBoost` para o projeto.

<img width="100%" src="img/xgboost.png">

#### Curva ROC

A ROC (Receiver Operating Characteristic) mostra a capacidade do modelo de separar os dois grupos:

- gestantes de risco
- gestantes sem risco

No nosso caso:

- AUC ≈ 0.72

Isso significa:

Se escolhermos aleatoriamente uma gestante com risco e uma sem risco, o modelo atribui probabilidade maior para a gestante de risco em 72% das vezes.

A curva ROC mostra que o modelo consegue diferenciar gestantes de risco de gestantes sem risco com uma capacidade de aproximadamente 72%.

Para dados sociais e epidemiológicos isso é considerado um bom nível de discriminação.

* Acurácia no teste: 0.6615
* AUC no teste: 0.7202
* Precision no teste: 0.6785
* Recall no teste: 0.6130

Interpretação:

- Recall → % de bebês de baixo peso que o modelo identifica
- Precision → % das gestantes encaminhadas que realmente têm risco

Para saúde pública, recall é a métrica mais importante.

#### Eficiência do modelo

<img width="60%" src="img/lift.png">

Através da tabela acima podemos dizer que:
- Se o governo não utilizar o modelo, selecionando as gestantes de forma aleatória, terá um retorno de 50%, ou seja, de todas as gestantes abordadas, somente 50% delas teriam um bebe abaixo do peso.
- Por exemplo, com o nosso modelo, se avaliarmos 60% (percentil 6) das gestantes com maior risco, conseguimos trazer um retorno 25% (lift) maior do que não usar o modelo, onde 62% das gestantes teriam um bebe abaixo do peso.

![alt text](image-1.png)

#### Avaliando múltiplos thresholds

<img width="60%" src="img/threshold.png">

![alt text](image-2.png)

| Curva          | Comportamento                  |
| -------------- | ------------------------------ |
| Recall         | cai conforme o threshold sobe  |
| Precision      | sobe conforme o threshold sobe |
| % encaminhadas | cai rapidamente                |

#### Interpretação:

- Threshold baixo
    - identifica quase todos os casos (Recall)
    - encaminha muitas gestantes

- Threshold alto
    - menos encaminhamentos
    - perde casos de risco

O ponto central é:

Recall = casos de risco reais identificados

Ou seja:

- threshold 0.30 → identifica 94% dos casos
- threshold 0.40 → identifica 79% dos casos
- threshold 0.50 → identifica 61% dos casos

Se usarmos corte=0.50 (modelo baseline), perdemos 39% dos bebês de risco.

Vejamos quantas gestantes seriam encaminhadas:

Mas antes, uma pequena explicação sobre “% encaminhadas”.
- Quando escolhemos um threshold (ponto de corte), significa que:
    - Se a probabilidade de baixo peso ≥ threshold → encaminhar a gestante para avaliação médica, então:
        - Algumas gestantes serão encaminhadas (1 = encaminhar)
        - Outras não serão encaminhadas (0 = não encaminhar)

- A coluna “% encaminhadas” mostra qual percentual das gestantes seria encaminhado ao médico com esse threshold.

| Threshold | % Encaminhadas |
| --------- | -------------- |
| 0.30      | 86.0%          |
| 0.35      | 78.0%          |
| 0.40      | 65.0%          |
| 0.45      | 55.0%          |
| 0.50      | 45.0%          |

- threshold 0.30 → 86.0% das gestantes iriam ao médico.
- threshold 0.40 → 65.0% das gestantes iriam ao médico.
- threshold 0.50 → 45.0% das gestantes iriam ao médico.

Se observarmos, do corte 0.30 a 0.10, praticamente todas as gestantes iriam ao médico, provavelmente isso seria inviável.

#### Vamos apresentar 3 possíveis cenários.

Cenário 1
- Threshold = 0.30
- Identifica 94% dos casos
- Encaminha 87% das gestantes
- 54% das encaminhadas realmente têm risco

Cenário 2
- Threshold = 0.40
- Identifica 79% dos casos
- Encaminha 65% das gestantes
- 60% das encaminhadas realmente têm risco

Cenário 3
- Threshold = 0.50
- Identifica 61% dos casos
- Encaminha 45% das gestantes
- 68% das encaminhadas realmente têm risco

#### Onde está o melhor equilíbrio?

O melhor ponto da tabela é 0.40.

- Precision: 0.6
- Recall: 0.79
- % encaminhadas: 65%

Com um corte de 0.40, conseguimos capturar aproximadamente 79% dos casos reais de risco, encaminhando cerca de 65% das gestantes. Dentre as encaminhadas, 60% realmente apresentam risco, garantindo um equilíbrio entre cobertura e viabilidade operacional.


Vamos pegar como exemplo com 1000 gestantes.

- Encaminhadas (65%): 650 gestantes seriam encaminhadas.
- Precision (60%): 390 são casos reais de risco, com 260 casos de falso positivo.
- Recall (79%): Supondo que a quantidade total de casos reais estimados de bebe abaixo do peso é de 300, o modelo captura 237 casos reais e não identifica 63 casos. 

Motivo:
- Mantém recall alto (≈80%)
- Não sobrecarrega completamente o sistema
- Mantém boa precisão

#### Corte 0.40

<img width="60%" src="img/corte040.png">

![alt text](image-3.png)

#### Conclusão

A análise de diferentes thresholds mostrou que um ponto de corte de 0.40 oferece o melhor equilíbrio entre identificação de casos de risco e capacidade operacional do sistema de saúde.

Com esse corte, o modelo identifica aproximadamente 80% dos casos de baixo peso ao nascer, encaminhando 65% das gestantes para avaliação médica.
