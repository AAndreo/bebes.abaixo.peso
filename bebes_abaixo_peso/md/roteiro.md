## Passo a passo EDA

- ### Verificação dos tipos de dados
- ### Verificação dos valores ausentes
    - Para variáveis Xs do tipo float, porém os dados representam categorias, no caso binário 0 ou 1
        - Criar outra variável `X_cat` do tipo `object` antes da imputação, porque essa variável já é categórica na essência.
- ### Análise univariada das variáveis Xs
- ### Análise bivariada das variáveis Xs
    - Multicolinearidade variáveis Xs numéricas
    - Análise do nível de associação entre as variáveis Xs categóricas e y (target)
- ### Tratamento das variáveis Xs com valores ausentes
    - #### Estratégias gerais para imputação dos valores ausentes
        - Variáveis categóricas: se `X is NaN` → `X_cat = "missing"`.
            - No final tenho 3 estados (categorias) possíveis
                - `0`
                - `1`
                - `missing`    
        - Variáveis numéricas: Criar uma flag de missing → X_is_missing = 1 se está nula, 0 se não está.
            - Útil porque às vezes o fato de estar ausente é informativo.
            - Assim o modelo consegue distinguir: “valor real” e “valor imputado”.
        - Imputar os valores ausentes conforme análise.
- ### Análise da relação linear entre as variáveis Xs numéricas e a variável y (target)
    - #### Importante
        - Trate os valores ausentes primeiro (imputação) e só depois faça a categorização.
            > Por que imputar antes de categorizar?
            >> Categorização precisa de valores, para binar/segmentar (quartis, faixas, etc.), é  preciso que a variável esteja completa.

            >> Se categorizar antes, irá lidar com: bins com NaN, regras “NaN viram categoria” ou bins distorcidos porque a distribuição está incompleta.

            >> A imputação funciona melhor no formato numérico, pois é mais consistente do que imputar já “binada”.
            >>- Numérico → imputar pela mediana, regressão, etc.
            >>- Binado → imputar “categoria”, é uma imputação muito mais grosseira.

            >> Criar bins com dados faltantes, os cortes podem ficar diferentes do que seriam no dataset real, sendo especialmente crítico quando se usa quantis (qcut).
                
    - Com relação linear com y: manter numéricas.
    - Sem relação linear com y: categorizar.
        - Análise do nível de associação entre as novas variáveis Xs categorizadas e y (target)

