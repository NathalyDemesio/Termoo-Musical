# 📅 Termoo Musical — Adivinhe a Data Histórica (CLI)

Jogo inspirado no clássico **Termoo** desenvolvido em Python para execução no terminal, onde o objetivo é descobrir a data exata (`DDMMAAAA`) de eventos marcantes da história do rock e da música a partir de dicas temáticas.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![JSON](https://img.shields.io/badge/JSON-000000?style=for-the-badge&logo=json&logoColor=white)

---

## 📋 Sobre o Projeto

Projeto desenvolvido para praticar manipulação de arquivos externos (`json`), dicionários, estruturas de repetição, comparação posicional de strings e validação de entrada de dados no terminal[cite: 2, 3].

### ✨ Funcionalidades
- **Base de Dados em JSON:** Carrega dinamicamente as datas e dicas a partir do arquivo `words.json`, sorteando um desafio diferente a cada partida[cite: 2, 3].
- **Feedback Visual por Dígito:** Compara cada número da data digitada com a resposta correta, exibindo `✅` para dígitos na posição exata e `❌` para dígitos incorretos.
- **Limite de Tentativas:** O jogador possui **5 chances** para acertar a data completa de 8 dígitos.
- **Validação de Entrada:** Verifica se o palpite possui exatamente 8 caracteres numéricos antes de contabilizar a tentativa[cite: 2].

---

## 🗂️ Estrutura de Arquivos

```text
NOME_DO_REPO/
├── termoo.py       # Lógica principal do jogo e interface no terminal
└── words.json      # Base de dados com as datas (DDMMAAAA) e dicas históricas
