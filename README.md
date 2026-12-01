# Mini SOC Analyzer

Projeto educacional em Python para praticar análise inicial de eventos de segurança, organização de logs e criação de relatórios simples.

## Status do projeto

**Em desenvolvimento.** O repositório contém uma pequena base de eventos simulados e a estrutura inicial das funções de análise. As rotinas ainda estão como tarefas de implementação, portanto o relatório ainda não é gerado.

## Objetivos de aprendizagem

- Agrupar e contabilizar eventos de segurança.
- Identificar padrões de tentativas repetidas de login.
- Reconhecer eventos que podem indicar varredura de portas.
- Listar endereços IP únicos.
- Consolidar os resultados em um relatório.

## Tecnologias

- Python 3
- Estruturas de dados nativas (listas e dicionários)
- Funções e processamento básico de eventos

## Estrutura atual

```text
mini-soc-analyzer/
├── README.md
└── soc_analyzer.py
```

## Como executar

Com Python 3 instalado:

```bash
python soc_analyzer.py
```

> Na versão atual, a execução não apresenta um relatório porque as funções de análise ainda precisam ser implementadas.

## Próximas etapas

- [ ] Implementar a contagem de eventos.
- [ ] Implementar a identificação de tentativas repetidas de login.
- [ ] Implementar a identificação de eventos de varredura.
- [ ] Listar IPs únicos.
- [ ] Gerar um resumo dos eventos analisados.

## Finalidade

Este projeto é destinado a estudos e testes com dados simulados, como parte do aprendizado em Python e Segurança Cibernética.
