# 🤖 Detecção de Fraudes com Machine Learning

Projeto desenvolvido para a Avaliação N1 — BSI/BCC (FMU)

## 📌 Sobre o Projeto

Sistema de Machine Learning capaz de identificar transações financeiras suspeitas com base em padrões históricos. Dado um conjunto de transações (valor, hora, tipo, localização, etc.), o modelo aprende a distinguir o que é legítimo do que é fraude.

## 🧠 Tecnologias e Algoritmos

- **Linguagem:** Python
- **Algoritmo principal:** Random Forest
- **Baseline:** Regressão Logística
- **Validação:** Stratified K-Fold (5 folds)
- **Métricas:** Accuracy, Precision, Recall, F1-Score, AUC-ROC

## 📦 Estrutura do Projeto

| Artefato | Descrição |
|----------|-----------|
| Artefato 1 | Coleta e limpeza de dados |
| Artefato 2 | Desenvolvimento do modelo de ML |
| Artefato 3 | Avaliação e aprimoramento |
| Artefato 4 | Visualização dos resultados |
| Artefato 5 | Apresentação final e relatório |

## 📊 Resultados

- Dataset com 5.000 transações simuladas (~7% fraudes)
- Random Forest com AUC > 0.85
- Threshold ajustado para 0.4 priorizando Recall
- Sem sinais de overfitting (diferença treino/teste < 5%)

git add README.md
git commit -m "docs: adiciona README do projeto"
git push
