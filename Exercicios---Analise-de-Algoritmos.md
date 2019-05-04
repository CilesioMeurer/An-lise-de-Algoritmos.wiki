# Análise de Algoritmos

## Lista de Exercícios


Utilize os seus conhecimentos sobre análise de algoritmos para resolver as questões
abaixo.

###  **1 Problema**
Quais são as duas características mais comuns para analisar algoritmos?

**R:** Tempo e consumo de memória, complexidade de tempo e de espaço

### **2 Problema**
Por que a medida de tempo em segundos não representa qualificadamente o tempo de execução de um algoritmo?

**R:** Porque ele pode ser afetado tanto pelo ambiente de hardware como pelo tamanho da entrada

### **3 Problema**
A medida de tempo de um algoritmo é realizada através de qual informação? O que pode afetá-la?

**R:** É realizada pela quantidade de passos que o algoritmo precisa para finalizar sua execução, o que pode afeta-lo pode ser tanto o tamanho da entrada como o hardware

### **4 Problema**
Na análise de algoritmos, qual é o valor da base da função logarítmica e exponencial? Por que é escolhido este valor?

**R:** O valor da base é 2, que é escolhido porque são as possíveis variações de um binário.

### **5 Problema**
O que é complexidade de tempo?

**R:** É a quantidade de trabalho necessário para executar uma tarefa.

### **6 Problema**
Dado dois algoritmos A e B com as complexidades de tempo respectivamente f1 e f2, qual é o melhor algoritmo? O que indica qual é o melhor algoritmo?

**R:** O F1, pois o algoritmo que tiver um valor menor representa a melhor solução.

### **7 Problema**
Em uma função de complexidade, o que representa o termo n?

**R:** O tamanho da entrada.

### **8 Problema**
Quais são as operações primitivas de um algoritmo?

**R:** Atribuição de valores a variáveis, chamadas de métodos, operações aritméticas, comparação de dois números, acesso a um arranjo, seguimento de uma referência. para um objeto, retorno de um método

### **9 Problema**
Qual é o valor de uma operação primitiva de um algoritmo?

**R:** O valor para cara operação primitiva é de 1.

### **10 Problema**
Desenvolva o pseudocódigo do algoritmo SOMA, que realiza a soma de dois números inteiros recebidos por parâmetro e tem como saída a resultado da operação. Identifique a sua função de complexidade de tempo.

**R:** 
~~~~
 Algoritmo Soma
 Soma ← N1 + N2;
 retorna Soma
~~~~

### **11 Problema** 
Desenvolva o pseudocódigo do algoritmo SOMA_VETOR, que realiza a soma de todos os elementos de um vetor. O algoritmo recebe o vetor V e tem como saída o resultado. Identifique a sua função de complexidade de tempo.

**R:**
~~~~
Algoritmo Soma_Vetor (V)
 Total ← 0
  Para I ← 1 Até N
      Total ← Total + V[I]
    retorna total
~~~~

### **12 Problema**
Desenvolva o pseudocódigo do algoritmo CONTAGEM_IMPARES, que realiza a contagem de números impares de um vetor. O algoritmo recebe o vetor V e tem como saída o resultado. Identifique a sua função de complexidade de tempo.

**R:**
~~~~
Algoritmo Contagem_Impares
Contagem_Impares (V)
	Impares← 0
	Para I ← 1 Até N
		SE V[I] % 2 != 0 Então
			Impares ← Impares + 1
	Retorna Impares
~~~~


### **13 Problema**
Desenvolva o pseudocódigo do algoritmo SOMA_MATRIZ, que realiza a soma de todos os elementos de uma matriz. O algoritmo recebe a matriz M e tem como saída o resultado. Identifique a sua função de complexidade de tempo.

**R:**
~~~~
Algoritmo Soma_Matriz
Soma_Matriz (M)
	Soma ← 0
	Para I ← 1 Até N
		Para J ← 1 Até N
			Soma ← Soma + M[I][J]
	Retorna Soma
~~~~

### **14 Problema**
Desenvolva o pseudocódigo do algoritmo BUSCA MATRIZ, que identifica posição x e y de um elemento em uma matriz. O algoritmo recebe a matriz M e o valor V e tem como saída a posição x e y. Identifique a sua função de complexidade de tempo.

**R:**
~~~~
Algoritmo Busca_Matriz
Busca_Matriz(M, V)
	Pos ← [2]
	Para I ← 1 Até N
		Para J ← 1 ATÉ N
			Se M[I][J] = V Então
				Pos[0] ← I
				Pos[1] ← M
	Retorna Pos
~~~~

### **15 Problema**
O que é o processo da análise assintótica? Crie um exemplo.

**R:** É um processo que busca compreender o tempo de execução para entradas grandes.

### **16 Problema** 
Qual é o processo da análise assintótica? Crie um exemplo.

**R:**

![image](https://user-images.githubusercontent.com/37191196/57135221-01cd0b80-6d7f-11e9-9f8c-42be12261a1a.png)
~~~~
1- Ele define a variável f(n)
2- Depois identificar o componente de maior ordem.
3- 6n³
4- Ignorar os coeficientes.
5- n³
~~~~
### **17 Problema** 
O que é a notação assintótica?

**R:** Prever o que o algoritmo irá precisar

### **18 Problema**
O que é a notação O-Grande ou Big-Oh?

**R:** O que descreve o comportamento limitante de uma função quando o argumento tende a um valor especifico ou para o infinito.

### **19 Problema**
Qual é a definição formal da notação O-Grande?

**R:** Ela diz que uma função é menor que ou igual a outra função

### **20 Problema** 
Crie um gráfico explicando a notação O-grande. Utilize f(n) = 2n + 4. Qual é um valor possível para n0?

**R:**

### **21 Problema**
O que é a notação o-pequeno ou Little-Oh?

**R:** É o que diz que uma função é menor que a outra função g(n)

### **22 Problema**
Qual é a definição formal da notação O-pequeno?

**R:** f(n) = o(g(n)) onde f(n) > Kg(n) (K é uma constante qualquer).

### **23 Problema**
Crie um gráfico explicando a notação o-pequeno.

**R:**

### **24 Problema** 
Passe a notação O-grande e o-pequeno as funções abaixo:
* A F(n) = n + 1
* B F(n) = 8
* C F(n) = 2n² − 1
* D F(n) = nlogn
* E F(n) = 3n! + 2n
* F F(n) = 3n³ + 2n² + 4n + 6
* G F(n) = 5n + 11
* H F(n) = 3logn

**R:**

| N° | Big-Oh | Little-Oh |
|:--:|:------:|:---------:|
|  1 |    n   |   nlogn   |
|  2 |    1   |     n     |
|  3 |    n²  |    2n³    |
|  4 |  nlogn |     n²    |
|  5 |    n!  |    3n²!   |
|  6 |    n³  |   2<sup>n</sup>|
|  7 |   5<sup>n</sup> |     n!    |
|  8 |  logn  |     n     |

### **25 Problema**
Identifique o O-Grande dos algoritmos desenvolvidos nos Problemas 10 até 14.

**R:**
~~~~
* Problema 10
f(n)=2 
Big oh = 1 

* Problema 11
f(n) = 3n+3 
Big Oh = n 

* Problema 12
f(n) = 4n+3 
Big oh = n 

* Problema 13
f(n) = 3n² + 2n + 3 
Big oh = n² 

* Problema 14
f(n) = 4n² + 2n + 2 
Big oh = n²
~~~~