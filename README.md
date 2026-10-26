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

## Resultados

Com `random_state=42`, o modelo usa 352 amostras de treinamento e 88 de teste.
A acurácia no teste é **93,18%** (82 acertos em 88 amostras).

| Canal | Precisão | Recall | F1-score | Amostras de teste |
|---|---:|---:|---:|---:|
| HoReCa | 0,950 | 0,950 | 0,950 | 60 |
| Retail | 0,893 | 0,893 | 0,893 | 28 |

A etapa 8 mostra também a matriz de confusão. Na etapa 9, informe a região
(`0 = Lisbon`, `1 = Oporto`, `2 = Other`) e os seis gastos anuais como inteiros
não negativos, sem separadores de milhar. O modelo exibe HoReCa ou Retail.

## Entrega e vídeo

Prazo: **02/11/2026**. O trabalho é em dupla e deve ser entregue como ZIP com
todo o projeto ou por link do repositório no GitHub.

O vídeo deve ter até **7 minutos** e explicar as etapas do projeto. Disponibilize
o vídeo e o ZIP (se usado) no OneDrive ou Google Drive, com acesso para
`renzo@inatel.br`. As instruções finais do enunciado pedem acesso público ao link
caso a entrega seja pelo GitHub; confira a visibilidade antes da entrega.

Link do vídeo: _a definir_ (pendente).
