### Observações sobre o tipo de dados das variáveis
Algumas variáveis estão com o tipo de dados `float`, porém os dados representam categorias.
Para estas variáveis iremos criar outras variáveis do tipo `object` e caso possuam valores ausentes (NaN), a principio sinalizaremos como "missing" para posteriormente tratarmos esses valores.

- ABAIXOPESO : O = Não | 1 = Sim
- ULTNASC :  1 = nascimento com vida | 2 = morte fetal | 9 = não se aplica
- ESTCIVIL : 1 = Casado | 2 = Não Casado
- BEBE : O = Não | 1 = Sim
- FUMA : O = Não | 1 = Sim
- ANEMIA : O = Não | 1 = Sim
- DOENCACARDIACA : O = Não | 1 = Sim
- DOENCAPULMONAR : O = Não | 1 = Sim
- DIABETES : O = Não | 1 = Sim
- HERPES : O = Não | 1 = Sim
- HYDRAMNIOS : O = Não | 1 = Sim
- HEMOGLOB : O = Não | 1 = Sim
- HIPERCRO : O = Não | 1 = Sim
- HIPER : O = Não | 1 = Sim
- ECLAMPSIA : O = Não | 1 = Sim
- COLOUTINCO : O = Não | 1 = Sim
- REMEDIOINFANTIL O = Não | 1 = Sim
- PREMATURO : O = Não | 1 = Sim
- DOENCARENAL : O = Não | 1 = Sim
- RHSENSIVEL : O = Não | 1 = Sim
- SANGRAUTERINO : O = Não | 1 = Sim | 9 = Desconhecido
- AMNIO : O = Não | 1 = Sim
- ULTRA : O = Não | 1 = Sim

#### Conclusões VIF
- VIF = inf => infinito
- Se analisarmos NUMGRAVTOTAL = 1 + FILHOSVIVOS + NASCMORTO + ABORTOS, ou seja, uma variável pode ser reconstruída pelas outras.
    - Criar uma variável categórica primeira_gravidez: 0=Não | 1=Sim
- Manterei FILHOSVIVOS + NASCMORTO + ABORTOS
- Apesar de PIDADE x MIDADE = 0.755824 e PEDUC x MEDUC = 0.707419 apresentarem esses valores na correlação de pearson, no VIF entre 1 e 5, são valores aceitáveis. Vou manter essas variáveis. 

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

### Dúvidas

- Variável independente numérica sem relação linear com y (categórico) e que possue valores ausentes:
    - categorizo essa variavel antes ou depois do tratamento de valores ausentes? -> Depois
    - pensando em ML, levo a variável original (numérica) ou ela categorizada? 
        ## ✅ O ideal (por modelo)

        ### 🌳 Decision Tree / Random Forest / XGBoost

        👉 **Use as variáveis numéricas originais (sem categorizar)**

        * Esses modelos já capturam não-linearidade sozinhos
        * Binning geralmente **perde informação**
        * Em XGB principalmente, o ganho do numérico bruto costuma ser bem maior

        📌 Melhor prática:

        * manter o numérico
        * criar **missing flag**
        * imputar (mediana geralmente já resolve)

        ---

        ### 📉 Lasso / Ridge / Elastic Net (logística regularizada)

        👉 **Use as variáveis categorizadas (bins)**

        Porque esses modelos são lineares no logito, então:

        * se a relação não for linear → o modelo “erra a forma”
        * binning transforma em algo que o modelo consegue representar

        📌 Melhor prática:

        * binning (supervisionado ou por quantis)
        * OneHot nos bins
        * ou WoE (muito bom para logística)

        ---

        # ⭐ Melhor estratégia (muito usada em projetos reais)

        ### 🔥 Você monta DOIS conjuntos de features:

        ## Conjunto A (para árvores e boosting)

        * numéricos originais
        * missing flags
        * categóricas com encoding apropriado (OneHot / CatBoost etc.)

        ## Conjunto B (para modelos lineares)

        * numéricos binados
        * missing como categoria (ou flag)
        * OneHot / WoE

        ---

        # Resumo final bem direto

        ✅ **Árvore / RF / XGB → numérico original**
        ✅ **Lasso / Ridge / ElasticNet → numérico categorizado (bins)**

    ---

- Outro caso:
    - Uma dessa variável X do tipo float, seus dados na verdade representam categorias, no caso binário 0 ou 1. 
    - Ela possuem valores ausentes.
    - Vou criar uma nova variável "X_cat".
    - Faço isso antes ou depois do tratamento dos valores ausentes?

    Boa! Nesse caso muda um pouquinho — porque **essa variável já é categórica na essência**, só está “disfarçada” de float.

        ### ✅ Melhor prática

        **Crie a `X_cat` ANTES da imputação.**

        ---

        ## Por quê?

        Porque você quer que a variável final tenha **3 estados possíveis**:

        * `0`
        * `1`
        * `missing`

        E isso é extremamente informativo em muitos casos.

        Se você imputar antes, você vai ser obrigado a escolher:

        * imputar como 0 (chutando)
        * imputar como 1 (chutando)
        * imputar pela moda (pode distorcer)

        E aí você perde o sinal do “não informado”.

        ---

        # Pipeline ideal nesse caso

        ### 1) Criar a variável categórica preservando missing

        Exemplo lógico:

        * se `X == 0` → `X_cat = 0`
        * se `X == 1` → `X_cat = 1`
        * se `X is NaN` → `X_cat = "missing"` (ou -1)

        ### 2) Depois você decide se vai imputar ou não

        E aqui vem o pulo do gato:

        ✅ **Para variável binária, normalmente você NÃO precisa imputar**, basta tratar o missing como categoria.

        ---

        # Resumo

        👉 Para float que na prática é binário:

        ✅ **Crie `X_cat` antes**
        ✅ **E mantenha missing como categoria** (ou crie flag)

