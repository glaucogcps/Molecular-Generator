# MolGPT: Geração Molecular de Novo via Transformer-Decoder

Este projeto consiste na implementação e validação de um pipeline de geração molecular utilizando a arquitetura MolGPT. O modelo foi treinado em um dataset híbrido de alta diversidade para aprender a gramática de strings SMILES através da tarefa de predição do próximo token (Next Token Prediction), permitindo a geração incondicional e condicional de moléculas.

## Inspiração e Referência

Este trabalho e fundamentado e inspirado na pesquisa original: </br>
**MolGPT: Molecular Generation Using a Transformer-Decoder Model**
*Viraj Bagal, Rishal Aggarwal, P. K. Vinod, and U. Deva Priyakumar*
Journal of Chemical Information and Modeling 2022 62 (9), 2064-2076
DOI: 10.1021/acs.jcim.1c00600
</br>
[Link para o github original](https://github.com/devalab/molgpt)
## Ferramentas e Tecnologias

- **Linguagem:** Python
- **Deep Learning:** TensorFlow / Keras (Arquitetura Transformer-Decoder)
- **Quimioinformática:** RDKit (Validação de valencia, conectividade e visualização)
- **Processamento de Dados:** Pandas, NumPy
- **Visualização:** Matplotlib e Exportação SVG (para compatibilidade com ambientes sem suporte ao Cairo)

## Metodologia e Técnicas

### 1. Bases de Dados
O modelo utiliza a unificacao de duas bases robustas da quimioinformática:
- **GuacaMol (v1):** Obtida em formato .smiles. [Link Original](https://github.com/BenevolentAI/guacamol)
- **MOSES (Molecular Sets):** Processada a partir de arquivos .csv. [Link Original](https://github.com/molecularsets/moses)

O conjunto unificado atingiu a marca de 2.811.527 moléculas únicas. 

### 2. Pré-processamento e Treinamento
- **Unificação:** Remoção de duplicatas utilizando estruturas de conjunto (set) para evitar overfitting.
- **Amostragem Estatística:** Devido a restrições de memória RAM, foi adotada uma estratégia de amostragem de 50.000 moléculas para treino e 5.000 para validação.
- **Arquitetura:** Implementação de blocos Transformer com Causal Multi-Head Attention, Camadas de Embedding, Positional Encoding e Redes Feed-Forward.
- **Otimização:** Utilização do otimizador Adam (learning rate 0.001) e Early Stopping para monitoramento da perda de validacao.

### 3. Geração e Validação
A geração e realizada via amostragem autorregressiva a partir de uma semente (atomo de Carbono 'C'). A validade química das estruturas geradas é verificada rigorosamente pela biblioteca RDKit, convertendo strings SMILES em representações estruturais 2D.

## Resultados Obtidos

- O treinamento foi conduzido por 5 épocas, demonstrando convergência estável.
- **Acurácia de Validação Final:** 89,80%.
- **Perda (Loss) de Validação Final:** 0.2844.
- O modelo mostrou-se capaz de capturar regras de valência e propor diversos andaimes moleculares (scaffolds) quimicamente válidos.
![Grade de Moleculas](resultados_geracao/grade_moleculas.svg)


