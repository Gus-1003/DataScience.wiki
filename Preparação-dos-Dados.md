# Preparação dos dados:

## "Bases de dados" / "Dataset": 
    - Conjunto de exemplo / "amostras" que podem servir como matéria de aprendizagem para o algoritmo;
	   * Cada uma dessas amostras possuindo características/atributos especificas que visam um objetivo em questão;
	   * Sites ou fontes dessas "bases de dados" chamamos de "repositórios de dados";
	   * Exemplos:
	       + UCI;
	       + Kaggle;
	       + OpenML;

## Tipos de dados:
    - Numérico:
	  * Contínuos (Crescentes - Float - Conjunto dos Reais) -> Idade; 
	  * Discretos (Métricos - Int - Conjunto dos inteiros ) -> Altura; quantidade de filhos;
    - Categórico:
	  * Ordinais (Ordenação e comparação) -> Exemplos: Hierarquia; Tamanho (Pequeno, médio e grande);
	  * Nominais (Diferenciação) -> Exemplos: Nome; CPF; Cores;

## Principais Desafios:
    - Falta de dados em certas áreas;
    - "viés" = Forma errada de aprendizado que alguns algoritmos podem desenvolver por um desbalanceamento das amostras;
	  * O "Viés" gera a não representação ou o falso simbolismo do mundo real;

***

# Técnicas de Pré-processamento:
    - Seleção das variáveis;
    - Vazamento de dados - "data leakage";
    - Padronização;
    - Redução de dimensão;
    - Colinearidade;
    - Valores missing (Faltantes;
    - One-hot encoding;

## Seleção de Variáveis:

* Pré-selecionar variáveis que sejam preditoras plausíveis;
* Evitar que o modelo dê importância para variações aleatórias e erros de medida;
* Consequência caso ignorado: Ira existir uma probabilidade do algoritmo confundir coincidências com uma regra.

## Vazamento de dados:

* Dados de treinamento apresentam informações escondidas -> O modelo aprenderá padrões desinteressantes;
Ex.: A coluna de ID's de uma lista de pacientes hospitalares;



