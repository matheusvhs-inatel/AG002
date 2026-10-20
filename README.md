# AG2 – Classificação do canal de vendas

Trabalho prático da AG2 (Engenharias de Computação e Software – Inatel).

Treinamento e avaliação de um modelo de **Árvore de Decisão** para classificar o canal de
vendas (**HoReCa** ou **Retail**) de clientes de um distribuidor atacadista, a partir do
dataset [Wholesale customers](https://archive.ics.uci.edu/dataset/292/wholesale+customers).

## Integrantes
- Matheus Vieira
- Fernando

## Como executar
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook ag2_wholesale.ipynb
```
Execute todas as células (Kernel → Restart & Run All). A última célula pede os dados de uma
nova venda e mostra o canal previsto.

## Estrutura
- `data/wholesale_customers.csv` – conjunto de dados pré-processado
- `ag2_wholesale.ipynb` – notebook com todas as etapas
- `TASKS.md` – divisão das tarefas da dupla

## Vídeo
Link: _a definir_
