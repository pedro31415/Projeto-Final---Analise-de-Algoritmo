# Faculdade – IFMA Campus Imperatriz  
### Professor: Emmanuel Xavier  
### Integrantes (Alunos):
- Pedro Henrique Araujo Cardoso  
- Paulo Rafael Costa Silva  
- Alan de Sousa Sarasate  
- Carlos Alessandro Ferreira dos Santos  
- Gustavo Henrique da Silva Moura  
- Pedro Pinto de Mesquita Neto  

---

# Análise Teórica x Análise Empírica de Algoritmos de Ordenação

Este projeto tem como objetivo comparar a **análise teórica** (notação assintótica) com a **análise empírica** (tempo real de execução) de três algoritmos de ordenação:

- **Insertion Sort** (quadrático – O(n²))  
- **Merge Sort** (log-linear – O(n log n))  
- **Algoritmo Híbrido** (Merge + Insertion), inspirado no **Timsort**

Além disso, o projeto encontra **experimentalmente o valor n₀**, que determina o ponto em que o Insertion Sort deixa de ser eficiente e o Merge Sort passa a ser melhor.

---

# Motivação do Trabalho

Algoritmos quadráticos (como o Insertion Sort) são ótimos apenas para entradas pequenas, enquanto algoritmos log-lineares (como o Merge Sort) são melhores para entradas grandes.  
Por isso, linguagens modernas combinam algoritmos diferentes, como no caso do **Timsort**, utilizado internamente pelo Python.

Este trabalho reproduz esse comportamento:
- ✔ encontra o **n₀ empiricamente**
- ✔ usa Insertion Sort quando `n <= n₀`
- ✔ usa Merge Sort quando `n > n₀`

---

# Descrição do Híbrido

O algoritmo híbrido funciona assim:

1. Se o subvetor tiver tamanho menor ou igual a **n₀**, usa **Insertion Sort**, que é muito rápido em listas pequenas.  
2. Caso contrário, divide o vetor em duas metades recursivamente.  
3. Ordena cada metade com o próprio híbrido.  
4. Junta as metades com **Merge**, garantindo desempenho O(n log n).

Isso o torna uma **versão simplificada do Timsort**, com excelente desempenho em Python.

---

# Por que Insertion + Merge funciona tão bem em Python?

Python possui características que influenciam na performance:

- Comparações são caras → Insertion Sort é ótimo em listas pequenas  
- Objetos dinâmicos tornam acessos sequenciais mais rápidos → Merge Sort se beneficia disso  
- Interpretação introduz overhead em loops longos → híbridos reduzem esse problema  
- O próprio Python usa uma combinação similar internamente (Timsort)

Por isso, o híbrido escolhido é **altamente adequado para Python**, tanto para fins acadêmicos quanto práticos.

---

# Metodologia Experimental

Para cada algoritmo (Insertion, Merge, Híbrido) e para cada coleção:

- **10.000 números ordenados**
- **10.000 números em ordem inversa**

Foram feitas **100 execuções**, coletando:

- Tempo mínimo  
- Tempo máximo  
- Tempo médio  
- Moda  
- Mediana  
- Desvio padrão  
- Gráficos comparativos (boxplot, barras e linha)

Todos os experimentos são executados na **mesma máquina**, como exigido.

---

# Cálculo do n₀

O script testa tamanhos crescentes de n:

1. Gera vetores aleatórios para cada n  
2. Mede o tempo médio do Insertion Sort  
3. Mede o tempo médio do Merge Sort  
4. Assim que `Insertion(n) > Merge(n)` ocorre, o valor de n é definido como **n₀**

Esse valor é então usado pelo híbrido durante toda a experimentação.

---

# Gráficos Gerados

Para cada coleção (ordenada e inversa), são gerados automaticamente:

- **Boxplot** dos tempos  
- **Gráfico de barras** das médias  
- **Gráfico de linha** das 100 execuções  

Esses gráficos ajudam a visualizar diferenças reais entre os algoritmos.

---

# Conclusões Gerais

- O Insertion Sort é rápido apenas para listas pequenas.  
- O Merge Sort é superior para listas grandes devido ao seu custo O(n log n).  
- O híbrido combinando ambos é claramente o mais eficiente, especialmente no Python.  
- Os resultados reforçam a importância de híbridos modernos como o Timsort.  
- A análise empírica confirma a análise teórica e permite determinar o **n₀ real** da máquina utilizada.  

---

