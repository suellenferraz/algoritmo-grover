# algoritmo-grover

Atividade exploratória: investigando o algoritmo de Grover, da disciplina ECT3623 - Introdução à Informação Quântica.

O algoritmo de Grover procura uma resposta em meio a muitas opções sem ordem, com bem menos tentativas que um computador comum.

## Arquivos

- `docs/roteiro_grover.pdf`: o roteiro da atividade.
- `notebooks/aula_grover.ipynb`: o notebook da aula (autor: Diogo Duarte), com as respostas da atividade.

No notebook, as respostas ficam antes da seção "5. Aplicação".

## Como executar

É preciso ter o Python 3.11 ou mais recente.

```bash
pip install pennylane numpy matplotlib jupyterlab
jupyter lab notebooks/aula_grover.ipynb
```

Execute as células na ordem, de cima para baixo.

## O que foi investigado

1. **Tamanho da busca:** de 2 a 5 qubits.
2. **Número de iterações:** com 3 qubits, o melhor é 2 (94,5% de acerto).
3. **Ruído:** quanto mais ruído, menor a chance de acertar.
