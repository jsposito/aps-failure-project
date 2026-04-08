# APS Failure Project

## Diagnóstico de Falhas no Sistema de Pressão de Ar (APS)

Este projeto tem como objetivo desenvolver, comparar e analisar modelos de classificação supervisionada para detecção de falhas no sistema de pressão de ar de caminhões.

O problema utiliza dados operacionais de caminhões pesados e considera um cenário de negócio com custo assimétrico:

- Falso Positivo (FP): custo 10
- Falso Negativo (FN): custo 500

## Objetivo

Prever se um caminhão apresenta falha no sistema APS a partir de variáveis anônimas de sensores e contadores operacionais.

## Estrutura do Projeto

```text
aps-failure-project/
├── app.py
├── README.md
├── requirements.txt
├── data/
│   ├── raw/
│   │   ├── aps_failure_training_set.csv
│   │   └── aps_failure_test_set.csv
│   └── processed/
├── notebooks/
│   └── aps_pipeline_colab.ipynb
├── src/
│   ├── preprocess.py
│   ├── train_compare.py
│   └── train_mlp.py
├── artifacts/
│   ├── figures/
│   ├── reports/
│   └── models/
│       ├── best_classic_model.joblib
│       └── best_mlp_model.pth
