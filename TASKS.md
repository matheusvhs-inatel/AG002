# Divisão de tarefas

Entrega: **02/11/2026** – link do repositório (público) + vídeo de até 7 min com acesso para
renzo@inatel.br.

Cada um trabalha em sua branch e faz merge na `main` ao terminar.

## Matheus Vieira – setup e dados (branch `dados`)
- [x] Setup do repositório, ambiente e estrutura do notebook
- [x] Download do CSV para `data/`
- [x] Etapa 2: leitura do CSV com `pd.read_csv`
- [x] Etapa 3: conversão de `Channel` e `Region` para int64 com `replace`
- [x] Etapa 4: reordenação das colunas com `reindex`
- [x] Etapa 5: divisão 80/20 com `train_test_split`
- [ ] README final (resultados e link do vídeo)

## Fernando – modelo e interação (branch `modelo`)
- [x] Etapa 6: configuração da `DecisionTreeClassifier` e justificativa da escolha
- [x] Etapa 7: treino (`fit`) e classificação do teste (`predict`)
- [x] Etapa 8: `classification_report`, acurácia e matriz de confusão
- [x] Etapa 9: leitura de novos dados com `input()` e exibição de HoReCa/Retail

## Ambos
- [ ] Rodar o notebook do zero e revisar
- [ ] Gravar o vídeo (Matheus: etapas 1–5, Fernando: etapas 6–9)
- [ ] Tornar o repositório público e enviar os links
