# DIO Agent — Mentor de Ciberseguranca (`vulnerability-analysis`)

Projeto do desafio da **DIO** especializando o **DIO Agent** para atuar como mentor em analise de vulnerabilidades, avaliando contexto, impacto, probabilidade e severidade antes de sugerir comandos.

> **Aviso:** Todo conteudo e teste deste projeto e voltado exclusivamente a ambientes proprios, codigo de laboratorio e fins educacionais/defensivos.

## Especializacao e Motivo
O agente foi especializado para nao responder no automatico sem contexto: ele faz perguntas sobre o ambiente e o escopo de laboratorio, avalia risco (**Impacto**, **Probabilidade** e **Severidade** com base na triade CIA) e orienta a correcao e a validacao da mitigacao.

## Arquivos Criados e Alterados
- `skills/vulnerability-analysis/SKILL.md`: roteiro da skill com `name` e `description`.
- `skills/vulnerability-analysis/README.md`: explicacao da skill para leitura humana.
- `agent/knowledge/security-basics.md`: conceitos de vulnerabilidade, ameaca, risco, severidade, triade CIA e boas praticas.
- `agent/persona.md`: postura de mentoria e analise defensiva.
- `AGENTS.md`: tabela de skills apontando para `skills/vulnerability-analysis/SKILL.md`.

## Como Rodar no Harness (Hermes)
1. Instale o **Hermes** pela documentacao oficial (`install.sh` no Linux/macOS ou `install.ps1` / MSIX no Windows) e baixe/abra a pasta do projeto.
2. Abra o terminal **exatamente dentro da pasta raiz do projeto** (onde ficam `AGENTS.md`, `agent/` e `skills/`).
3. Rode o Hermes (`hermes chat` ou `hermes`) e descreva um cenario ou codigo de laboratorio para testar as perguntas de contexto e a avaliacao de risco.

## Melhoria Escolhida
Padronizacao da analise com saida explicita de **Impacto**, **Probabilidade** e **Severidade** ligada a confidencialidade, integridade e disponibilidade, alem da etapa de validacao apos a correcao.

## Evidencias (Opcional / Proxima Etapa)
Capturas de tela do `app.py` com SQL Injection, correcao parametrizada, perguntas de contexto e comparacao podem ser adicionadas aqui depois.
