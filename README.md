# Auditoria de Laços de Repetição em Script de Processamento – Loja Ágil

Este projeto documenta a auditoria e correção de laços de repetição (`while` e `for`) em um script de processamento de pedidos de uma loja fictícia chamada **Loja Ágil**. O foco é identificar falhas lógicas, corrigir riscos de loop infinito e subcontagem, e registrar critérios de escolha entre laço condicional e laço contado. 

## Objetivo

- Garantir que o script processe corretamente pedidos pagos e não cancelados, calculando o faturamento sem travamentos.
- Corrigir a contagem de embalagens com altura acima de 50 cm, usada para cálculo logístico.
- Explicar quando é mais adequado usar `while` e quando usar `for` em cenários reais.

## Arquivos do repositório

- `auditoria_lacos_loja_agil.ipynb`: notebook em Python com os exemplos de dados e os laços corrigidos (`while` e `for`).
- `Trabalho_Auditoria_Lacos.docx`: relatório acadêmico com a descrição completa da auditoria, problemas encontrados e justificativas das correções.

## Principais problemas identificados

- **Risco de loop infinito no `while`** por falta de atualização do índice `i`.
- **Interrupção prematura da varredura** quando o status do pedido não era `"pago"`, causando perda de faturamento.
- **Subcontagem no `for`** ao começar o `range` em `1` e não percorrer todo o vetor de alturas.

## Correções implementadas

- Laço `while` ajustado para:
  - Atualizar `i` em todas as iterações.
  - Somar apenas pedidos pagos, não cancelados e com valor acima do limite definido.

- Laço `for` ajustado para:
  - Percorrer toda a lista de alturas com `range(0, len(alturas))`.
  - Contar corretamente todas as embalagens com altura maior ou igual a 50 cm.

## Competências demonstradas

- Python básico aplicado a problemas de negócio.
- Uso correto de laços `while` e `for` e controle de índices.
- Auditoria e refatoração de código.
- Relação entre erros de programação e impacto em faturamento e logística.
