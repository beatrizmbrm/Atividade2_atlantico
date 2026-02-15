ATIV-02 – Algoritmos em Python e Análise de Dados

1. Escreva uma função que receba uma lista de números e retorne outra lista com os números ímpares.

def numeros_impares(lista):
    return [num for num in lista if num % 2 != 0]


---

2. Escreva uma função que receba uma lista de números e retorne outra lista com os números primos presentes.

def eh_primo(n):
    if n < 2:
        return False
    for i in range(2, int(n**0.5) + 1):
        if n % i == 0:
            return False
    return True

def numeros_primos(lista):
    return [num for num in lista if eh_primo(num)]


---

3. Escreva uma função que receba duas listas e retorne outra lista com os elementos que estão presentes em apenas uma das listas.

def diferenca_listas(lista1, lista2):
    return list(set(lista1) ^ set(lista2))


---

4. Dada uma lista de números inteiros, escreva uma função para encontrar o segundo maior valor na lista.

def segundo_maior(lista):
    lista_unica = list(set(lista))
    lista_unica.sort()
    return lista_unica[-2]


---

5. Crie uma função que receba uma lista de tuplas, cada uma contendo o nome e a idade de uma pessoa, e retorne a lista ordenada pelo nome das pessoas em ordem alfabética.

def ordenar_por_nome(lista):
    return sorted(lista, key=lambda x: x[0])


---

6. Como identificar e tratar outliers em uma coluna numérica usando desvio padrão ou quartis?

Usando desvio padrão:

media = df['coluna'].mean()
desvio = df['coluna'].std()

limite_superior = media + 3 * desvio
limite_inferior = media - 3 * desvio

outliers = df[(df['coluna'] > limite_superior) | (df['coluna'] < limite_inferior)]

Usando quartis (IQR):

Q1 = df['coluna'].quantile(0.25)
Q3 = df['coluna'].quantile(0.75)
IQR = Q3 - Q1

limite_inferior = Q1 - 1.5 * IQR
limite_superior = Q3 + 1.5 * IQR

outliers = df[(df['coluna'] < limite_inferior) | (df['coluna'] > limite_superior)]


---

7. Como concatenar vários DataFrames (empilhando linhas ou colunas), mesmo que tenham colunas diferentes?

import pandas as pd

# Empilhar linhas
df_final = pd.concat([df1, df2], axis=0)

# Empilhar colunas
df_final_colunas = pd.concat([df1, df2], axis=1)

Quando há colunas diferentes, o pandas preenche os valores ausentes com NaN.


---

8. Utilizando pandas, como realizar a leitura de um arquivo CSV em um DataFrame e exibir as primeiras linhas?

import pandas as pd

df = pd.read_csv('arquivo.csv')
df.head()


---

9. Utilizando pandas, como selecionar uma coluna específica e filtrar linhas em um DataFrame com base em uma condição?

# Selecionar coluna
df['coluna']

# Filtrar linhas com condição
df_filtrado = df[df['idade'] > 18]


---

10. Utilizando pandas, como lidar com valores ausentes (NaN) em um DataFrame?

# Verificar valores nulos
df.isnull().sum()

# Remover valores nulos
df.dropna()

# Preencher valores nulos
df['coluna'].fillna(df['coluna'].mean(), inplace=True)
