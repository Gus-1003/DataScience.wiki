# Preparação dos dados:

## "Bases de dados" / "Dataset": 
    - Conjunto de exemplo / "amostras" que podem servir como matéria de aprendizagem para o algoritmo;
	- Cada uma dessas amostras possuindo características/atributos especificas que visam um objetivo em questão;
	- Sites ou fontes dessas "bases de dados" chamamos de "repositórios de dados";
	- Exemplos:
	       * UCI;
	       * Kaggle;
	       * OpenML;

## Tipos de dados:
	- Numérico:
		* Contínuos (Crescentes) -> Idade; 
		* Discretos (Métricos)   -> Altura; quantidade de filhos;
    - Categórico:
		* Ordinais (Ordenação e comparação) -> Exemplos: Hierarquia; Tamanho (Pequeno, médio e grande);
		* Nominais (Diferenciação) -> Exemplos: Nome; CPF; Cores;

## Principais Desafios:
	- Falta de dados em certas áreas;
	- "viés" = Forma errada de aprendizado que alguns algoritmos podem desenvolver por um desbalanceamento das amostras;
		* O "Viés" gera a não representação ou o falso simbolismo do mundo erral;

## Principais Tarefas do pré-processamento de dados:
	- Tratar dados faltosos (Campos faltosos);
		* Formas de resolução do problema:
			1. Elimina o atributo (coluna);
			2. Elimina o exemplo (Linha);
			3. Preenche manualmente o valor (Não recomendado);
			4. Utiliza alguma heurística para definir os valores ausentes;
	- Tratar outliers (dados fora do padrão / possível ruído);
		* Forma indicada de resolução do problema: Remoção da amostra;
			1. Forma alternativa: Modificar o outliers para o limite aceitável;
	- Mudanças de escala;

	- Mudanças de tipo (Strings -> números);

	- Redução de dimensionalidade;

	- Balanceamento da base (Inicio de viés);