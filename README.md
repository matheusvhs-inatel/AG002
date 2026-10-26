# AG2 – Classificação do canal de vendas

Trabalho prático da AG2 (Engenharias de Computação e Software – Inatel).

Treinamento e avaliação de um modelo de **Árvore de Decisão** para classificar o canal de
vendas (**HoReCa** ou **Retail**) de clientes de um distribuidor atacadista, a partir do
dataset [Wholesale customers](https://archive.ics.uci.edu/dataset/292/wholesale+customers).

## Integrantes
- Matheus Vieira
- Fernando

## Como executar
No Windows (PowerShell), execute na pasta do projeto:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m notebook ag2_wholesale.ipynb
```

Esses comandos usam diretamente o Python do ambiente virtual, sem precisar ativá-lo
ou alterar a política de execução do PowerShell.

No Linux/macOS:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m notebook ag2_wholesale.ipynb
```

No VS Code, abra o notebook e selecione **Select Kernel → Python Environments →
.venv**. O interpretador sugerido pelo projeto é `.venv`.

Execute todas as células (Kernel → Restart & Run All). A última célula pede os dados de uma
nova venda e mostra o canal previsto.

## Estrutura
- `data/wholesale_customers.csv` – conjunto de dados pré-processado
- `ag2_wholesale.ipynb` – notebook com todas as etapas
- `TASKS.md` – divisão das tarefas da dupla

## Vídeo
Link: _a definir_
