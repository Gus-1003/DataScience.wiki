# Introdução:
## Conceitos primordiais:
### Ciência da computação > Inteligência Artificial > Aprendizado de maquina > Aprendizado de maquina profundo;
	1 Algoritmo computacional / clássico = Instruções planejadas para todas as variáveis (geralmente aplicados em problemas de menor complexidade);
	2 Inteligência Artificial = Máquina que execute tarefas, assim como um humano, a partir de regras aplicadas a determinados eventos;
	3 Aprendizado de maquina = A partir de dados coletados o algoritmo conseguiria analisar o padrão e gerar informações;
	4 Ciência dos dados = Estuda o ciclo de vida dos dados (desde a aquisição até a transformação em informação);
	5 Aprendizado de maquina profundo = Geralmente aplicado a atividades extremamente específicos a partir de regras retiradas de padrões prévios;
		
### Formas de Raciocínio:
	1 Indutivo: Parte da situação visando a conclusão em uma tese (Especifico -> Geral);
		1.1. O raciocínio indutivo estuda padrões e comportamentos visando chegar a uma conclusão;
		1.2. É a forma empregado nos sistemas de aprendizado de maquina;
		1.3. Por causa dessa forma de raciocinar estar sujeito a erros de amostragem é importante que os dados sigam um padrão e um nível alto de confiabilidade;
	2 Dedutivo: Parte de uma teoria(verdade) para novas situações (Geral -> Especifico);
		2.1. O raciocínio Dedutivo depende de fatos visando a construção de regras e premissas;
	3 Abdutivo:

### Formas de Aprendizado:
	1 Aprendizado em Lote:
		1.1 Sistema treinado a partir de todas as amostras disponíveis e só depois é colocado em produção;
		1.2. Desvantagem: Não aprende mais depois que é colocado em produção. Não é preparado para eventos fora do previsto;
		1.3. Para voltar a aprender é necessário desenvolver uma nova versão do sistema com um novo conjunto completo de amostras;
	2 Aprendizado online:
		2.1. Sistema treinado a partir de dados inseridos pelo usuário;
		2.2. Desvantagem: Pode acabar sendo enviesado;
		2.3. É mais econômico em relação ao uso de armazenamento de dados;
		2.4. Taxa de aprendizagem = Velocidade de adaptação do sistema às mudanças dos dados. Possuindo a desvantagem de: mais Aprendizagem = menos memoria;
				
### Predição X Interpretação / Inferência:
        1 Predição = Interesse na performance preditiva (Ver passos a frente);
        2 Interpretação = Interesse em entender a relação entre variáveis;

        _**Problema: Modelos facilmente interpretáveis normalmente têm pior performance preditiva;**_


### Aprendizado Indutivo (Machine Learning):
	1 Supervisionado:
                * Quando os dados incluídos para treinar o algoritmo incluem a solução desejada, ou rótulo ("Label")
		1.1. Classificação - Variável a ser predita é qualitativa (Categóricas);
		1.2. Regressão - Variável a ser predita é quantitativa (Numéricas);
	2 Aprendizado semi-supervisionado:
                * A partir de alguns dados com rótulo ele procura o padrão para identificar amostras parecidas;
		2.1. Aprendizado Ativo: Estratégia que seleciona as melhores amostras para criação de um modelo sólido;
		2.2. Aprendizado por reforço: Reforçar e recompensar ações consideradas positivas e punir ações consideradas negativas;
	3 Não Supervisionado:
                * O algoritmo sem rótulo pega alguma característica ou conjunto de características e tenta encontrar um padrão 
		3.1. Agrupamento;
		3.2. Associação;
        4 Aprendizado por Reforço:
                * Interação com um ambiente dinâmico com feedback em termos de premiações e punições;


### Razões que levam a uma performance preditiva ruim:
        1 Pré-processamento inadequado dos dados
        2 Validação inadequada dos algoritmos (Erro na decisão de qual seria o melhor algoritmo e quais seriam os melhores hiper-paramentros)
        3 Extrapolação inadequada - Treinar em uma população e aplicar em outra.
        4 sobreajuste



### Tipos de algoritmo de machine learning:
	1 Simbólicos: Constroem representações simbólicas dos conceitos;
		1.1. Regras;
		1.2. Árvores de Decisão;# 
	2 Estatísticos: Fazem uso de fórmulas estatísticas e cálculos de probabilidade;
		2.1. Naive Bayes;
	3 Baseado em Exemplos: Visa classificar amostras inéditas a partir de amostras conhecidas;
		3.1. KNN (K - Nearest Neighbors) = K - Vizinhos mais próximos;
