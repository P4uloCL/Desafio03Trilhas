# Desafio 03 — O Mistério do Festival Ilha do Som

## 1. Integrantes do Squad

| Integrante | Trilha |
|---|---|
| Paulo Roberto Costa Leite Junior | Ciência de Dados |
| Cristiano Mateus Morais Pessoa | Ciência de Dados |
| Lucas Leandro Viana Serra | Automação e AI |
| Natã Sampaio Silva | Ciência de Dados |
| Erick Breno de Morais | Ciência de Dados |
| David Dominici | Ciência de Dados |

## 2. Ferramenta utilizada

**Google Sheets**

A análise foi desenvolvida utilizando planilhas para organização, tratamento, cruzamento e visualização dos dados.

## 3. Planilha do Squad

A planilha pública do projeto está disponibilizada para consulta no Google Sheets.

## 4. Metodologia

O desenvolvimento foi dividido em etapas:

1. **Tratamento dos dados de vendas:** conferência dos registros, identificação dos pontos de venda e organização dos valores por faixa horária.
2. **Preparação dos relatos:** organização das avaliações, classificação dos motivos e identificação dos locais e horários correspondentes.
3. **Cruzamento dos dados:** comparação entre o volume de reclamações e a variação do faturamento em cada ponto de venda e faixa horária.
4. **Visualização:** elaboração de mapas de calor para facilitar a identificação dos períodos críticos.
5. **Diagnóstico:** identificação do ponto com maior concentração de reclamações associada à queda no faturamento e elaboração de recomendações.

## 5. Mapas de calor

### Mapa de vendas

![Mapa de vendas](Mapa.calor.faturamento.PNG)

### Mapa de relatos

![Mapa de relatos](Mapa.calor.reclamacoes.PNG)

## 6. Respostas às perguntas do desafio

### 1. Em qual horário e setor houve mais reclamações?

O maior volume de reclamações foi identificado no **Bar Lagoa, entre 18h e 20h**, com **5 relatos**.

### 2. Qual foi o principal motivo das reclamações em cada local?

Considerando os pontos de venda:

- **Bar Central:** Fila e Estoque, com 1 relato cada.
- **Bar Lagoa:** Pagamento, com 4 relatos.
- **Bar Palco Principal:** Fila, com 3 relatos.
- **Praça de Alimentação:** Fila, com 2 relatos.

### 3. Onde e quando as reclamações coincidem com a queda nas vendas?

O principal ponto crítico foi o **Bar Lagoa, entre 18h e 20h**.

Nesse período, o faturamento caiu de **R$ 25.000 para R$ 18.000**, representando uma variação negativa de **28%** em relação à faixa anterior.

Foram registrados 5 relatos nesse local e horário, sendo 4 relacionados a problemas de pagamento.

A coincidência entre a queda no faturamento e a concentração de reclamações indica possíveis falhas no processo de pagamento. Entretanto, os dados demonstram uma associação, não uma comprovação definitiva de causalidade.

## 7. Resumo dos resultados

| Campo | Resultado |
|---|---|
| ponto_critico | Bar Lagoa, 18h–20h |
| principal_motivo | Pagamento |
| qtd_relatos_ponto_critico | 5 |
| variacao_vendas | -28% |
| recomendacoes | Contingência de pagamento, melhoria da conectividade e suporte técnico nos horários de pico. |

## 8. Recomendações à diretoria

Com base nos resultados encontrados, recomendamos:

1. **Implementar contingência para pagamentos:** disponibilizar alternativas de pagamento para reduzir perdas durante eventuais falhas nos sistemas.
2. **Melhorar a conectividade dos pontos de venda:** garantir uma rede estável e adequada para o funcionamento simultâneo dos equipamentos de pagamento.
3. **Disponibilizar suporte técnico nos horários de pico:** manter profissionais preparados para identificar e solucionar rapidamente problemas operacionais.

---

**Conclusão:** A análise identificou o Bar Lagoa, entre 18h e 20h, como o principal ponto crítico do festival. A concentração de reclamações relacionadas a pagamentos, acompanhada de uma queda de 28% no faturamento, aponta para a necessidade de melhorias na infraestrutura e nos processos operacionais dos pontos de venda.

Link público da planilha: https://docs.google.com/spreadsheets/d/e/2PACX-1vS492k4Fao_jIUjKwAwsZT5eCMdXWNG0celGZ0ARJGCVFSdTNiQgjE9wCPW0TT7J4Kn77Gy_IvosKCA/pubhtml?utm_source=chatgpt.com

