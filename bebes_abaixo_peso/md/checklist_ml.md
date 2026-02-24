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

### Observações sobre as variáveis que possuem valores ausentes.
- Variáveis com alta taxa
    - ANOSMORTEFETAL : 76.93% 
    - ANOSNASCVIDA : 45.94%
    - PEDUC : 20.85% 
    - PIDADE : 20.67%
- As variáveis PRENATAL, MEDUC, ALCOOLDIA, CIGARROSDIA, NUMGRAVTOTAL, FUMA, ABORTOS, BEBE, NASCMORTO, FILHOSVIVOS também possuem valores ausentes, porém com percentuais bem baixos, variando entre 0.04% a 0.96%.

#### Observações sobre a relação linear entre as variáveis independentes numéricas e a variável y (target)
- PIDADE e ABAIXOPESO - não existe relação linear - criar categoria PIDADE_cat
- MIDADE e ABAIXOPESO - não existe relação linear - criar categoria MIDADE_cat
- PEDUC e ABAIXOPESO - não existe relação linear - criar categoria PEDUC_cat
- MEDUC e ABAIXOPESO - não existe relação linear - criar categoria MEDUC_cat
- NUMGRAVTOTAL e ABAIXOPESO - existe relação linear
- PRENATAL e ABAIXOPESO - não existe relação linear - criar categoria PRENATAL_cat
- NASCMORTO e ABAIXOPESO - 75% dos valores são iguais a zero. Distrubuição muito assimétrica. Não foi possivel categorizar.
- ABORTOS e ABAIXOPESO - existe relação linear
- ANOSMORTEFETAL e ABAIXOPESO - não existe relação linear - criar categoria ANOSMORTEFETAL_cat
- ANOSNASCVIDA e ABAIXOPESO - existe relação linear
- FILHOSVIVOS e ABAIXOPESO - existe relação linear
- CIGARROSDIA e ABAIXOPESO - existe relação linear
- ALCOOLDIA e ABAIXOPESO - 75% dos valores são iguais a zero. Distrubuição muito assimétrica. Não foi possivel categorizar.

### Resultados do nível de associação entre as variáveis independentes categóricas e ABAIXOPESO (target).
- Existe associação entre as variáveis ESTCIVIL_cat e ABAIXOPESO.
- Existe associação entre as variáveis BEBE_cat e ABAIXOPESO.
- Existe associação entre as variáveis FUMA_cat e ABAIXOPESO.
- Não existe associação entre as variáveis ANEMIA_cat e ABAIXOPESO.
- Não existe associação entre as variáveis DOENCACARDIACA_cat e ABAIXOPESO.
- Existe associação entre as variáveis DOENCAPULMONAR_cat e ABAIXOPESO.
- Não existe associação entre as variáveis DIABETES_cat e ABAIXOPESO.
- Não existe associação entre as variáveis HERPES_cat e ABAIXOPESO.
- Existe associação entre as variáveis HYDRAMNIOS_cat e ABAIXOPESO.
- Não existe associação entre as variáveis HEMOGLOB_cat e ABAIXOPESO.
- Existe associação entre as variáveis HIPERCRO_cat e ABAIXOPESO.
- Existe associação entre as variáveis HIPER_cat e ABAIXOPESO.
- Existe associação entre as variáveis ECLAMPSIA_cat e ABAIXOPESO.
- Existe associação entre as variáveis COLOUTINCO_cat e ABAIXOPESO.
- Existe associação entre as variáveis REMEDIOINFANTIL_cat e ABAIXOPESO.
- Existe associação entre as variáveis PREMATURO_cat e ABAIXOPESO.
- Existe associação entre as variáveis DOENCARENAL_cat e ABAIXOPESO.
- Não existe associação entre as variáveis RHSENSIVEL_cat e ABAIXOPESO.
- Existe associação entre as variáveis SANGRAUTERINO_cat e ABAIXOPESO.
- Não existe associação entre as variáveis AMNIO_cat e ABAIXOPESO.
- Existe associação entre as variáveis ULTRA_cat e ABAIXOPESO.
- Existe associação entre as variáveis ULTNASC_cat e ABAIXOPESO.
- Existe associação entre as variáveis PIDADE_cat e ABAIXOPESO.
- Existe associação entre as variáveis MIDADE_cat e ABAIXOPESO.
- Existe associação entre as variáveis PEDUC_cat e ABAIXOPESO.
- Existe associação entre as variáveis MEDUC_cat e ABAIXOPESO.
- Existe associação entre as variáveis PRENATAL_cat e ABAIXOPESO.
- Não existe associação entre as variáveis ANOSMORTEFETAL_cat e ABAIXOPESO.

### Estratégias gerais para tratamento das variáveis com valores ausentes
- Variáveis categóricas: se `X is NaN` → `X_cat = "missing"`.
- Variáveis numéricas: Criar uma flag de missing → X_is_missing = 1 se está nula, 0 se não está.
    - útil porque às vezes o fato de estar ausente é informativo.
    - Assim o modelo consegue distinguir: “valor real” e “valor imputado”.
- Nessa variável até 75% dos casos FILHOSVIVOS = 1 ➡ imputar mediana.
- Nessa variável até 50% dos casos ABORTOS = 0 ➡ imputar mediana.
- Nessa variável até 75% dos casos NASCMORTO = 0 ➡ imputar mediana.
- imputar NUMGRAVTOTAL = NASCMORTO + ABORTOS + FILHOSVIVOS.
- Nessa variável até 75% dos casos CIGARROSDIA = 0 ➡ imputar mediana.
- Nessa variável até 75% dos casos ALCOOLDIA = 0 ➡ imputar mediana.
- Nessa variável até 50% dos casos MEDUC = 12 ➡ imputar mediana.
- Nessa variável até 50% dos casos PRENATAL = 2 ➡ imputar mediana.
- Verifiquei se PIDADE = NaN acontecia somente em casos onde ESTCIVIL = 2 = Não Casado. Existem 3602 (53%) casos de um total de 6802, de mulheres não casadas, onde consta a informação da idade do pai.
    - Existem casos de muheres casadas onde também não consta a informação da idade do pai.
    - Criar uma flag de missing → X_is_missing = 1 se está nula, 0 se não está.
    - Nessa variável até 50% dos casos PIDADE = 29 ➡ imputar mediana.
- Verifiquei se PEDUC = NaN acontecia somente em casos onde ESTCIVIL = 2 = Não Casado. Existem 3591 (53%) casos de um total de 6802, de mulheres não casadas, onde consta a informação da educação do pai.
    - Existem casos de muheres casadas onde também não consta a informação da educação do pai.
    - Criar uma flag de missing → X_is_missing = 1 se está nula, 0 se não está.
    - Nessa variável até 50% dos casos PEDUC = 12 ➡ imputar mediana.
- Criar uma flag de missing → X_is_missing = 1 se está nula, 0 se não está.
    - Verifiquei que dos 7838 casos de ANOSNASCVIDA = NaN, 6153 (78%) casos são de mulheres na sua primeira gravidez ou nunca ficaram gravidas NUMGRAVTOTAL <= 1 e ULTNASC_cat = 9.
        - nesses casos ➡ ANOSNASCVIDA = 0.
        - Outros 1685 (21%) casos restantes ➡ imputar mediana.
- Criar uma flag de missing → X_is_missing = 1 se está nula, 0 se não está.
    - Verifiquei que dos 13127 casos de ANOSMORTEFETAL = NaN, 6159 (47%) casos são de mulheres na sua primeira gravidez ou nunca ficaram gravidas NUMGRAVTOTAL <= 1 e ULTNASC_cat = 9 ou 1.
        - nesses casos ➡ ANOSMORTEFETAL = 0.
        - Outros 6968 (53%) casos restantes ➡ imputar mediana.            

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

