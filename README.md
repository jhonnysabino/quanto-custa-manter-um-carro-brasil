# Quanto custa manter um carro no Brasil em 2026 — por perfil

Tabela comparativa com o **custo mensal de manter um carro** no Brasil em 2026, separando o que sai da conta todo mês (custo de caixa: combustível + seguro + IPVA + manutenção) do que o carro custa de verdade quando a depreciação entra.

Números calculados para perfis de mercado: popular (R$ 30 mil), usado (R$ 50 mil), intermediário (R$ 60 mil / R$ 80 mil / R$ 100 mil), premium (R$ 150 mil) e uso intensivo de aplicativo (3.000 km/mês). Todos os blocos são editáveis na calculadora.

**Resposta curta:** manter um carro popular (R$ 30 mil, 1.000 km/mês) custa **R$ 891.66** de caixa por mês e **R$ 1,141.66** contando a depreciação. Um premium (R$ 150 mil) custa **R$ 2,108.33** de caixa e **R$ 2,608.33** no total. Uso intensivo de aplicativo (3.000 km/mês num R$ 60 mil) dispara o custo de caixa para **R$ 2.108,33**/mês.

**Versão em página:** https://jhonnysabino.github.io/quanto-custa-manter-um-carro-brasil/

| Perfil | Valor do carro | km/mês | Custo de caixa/mês | Depreciação/mês | Custo total/mês |
|---|---:|---:|---:|---:|---:|
| R$ 30 mil | R$ 30.000 | 1000 | R$ 891.66 | R$ 250.00 | R$ 1.141.66 |
| R$ 50 mil | R$ 50.000 | 1000 | R$ 1.025.00 | R$ 416.67 | R$ 1.441.67 |
| R$ 60 mil | R$ 60.000 | 1000 | R$ 1.091.66 | R$ 500.00 | R$ 1.591.66 |
| R$ 80 mil | R$ 80.000 | 1000 | R$ 1.225.00 | R$ 666.67 | R$ 1.891.67 |
| R$ 100 mil | R$ 100.000 | 1000 | R$ 1.358.33 | R$ 833.33 | R$ 2.191.66 |
| R$ 150 mil | R$ 150.000 | 1000 | R$ 1.691.66 | R$ 1.250.00 | R$ 2.941.66 |
| app (3.000 km) | R$ 60.000 | 3000 | R$ 2.108.33 | R$ 500.00 | R$ 2.608.33 |

## O que a tabela mostra

- **O custo de caixa é o número que decide se o carro cabe no mês:** combustível + seguro + IPVA + manutenção. É o que sai da conta todo mês e o que vira Saída na prévia do Mar Vermelho.
- **A depreciação não é dinheiro que sai da conta, mas é custo:** o carro perde valor todo mês. Contar só o custo de caixa subestima o custo real em ~20-30%.
- **Uso de aplicativo muda a conta:** 3.000 km/mês num R$ 60 mil custa R$ 2.108,33 de caixa — o combustível domina (R$ 1.525,00/mês). O custo por km cai para R$ 0,70 de caixa porque o quilômetro fixo é diluído.
- **Quanto mais caro o carro, mais a depreciação pesa:** num premium (R$ 150 mil) a depreciação é R$ 1.250,00/mês, 42% do custo total.

## Como a conta é feita

- **Combustível/mês** = (km/mês ÷ consumo km/L) × preço do litro.
- **Anuais/mês** = (seguro + IPVA + manutenção por ano) ÷ 12.
- **Custo de caixa/mês** = combustível + anuais.
- **Depreciação/mês** = valor do carro × % de depreciação anual ÷ 12.
- **Custo total/mês** = custo de caixa + depreciação.
- **Custo por km** = custo ÷ km/mês.
- **Custo anual** = custo mensal × 12.

Os blocos (valor, km, consumo, preço do combustível, anuais, depreciação) são editáveis: ajuste para o seu carro e sua cidade.

**Fontes:** preços de combustível, seguro, IPVA e manutenção são referências de mercado para 2026; depreciação média de 10% a.a. para carros populares/usados e até 15% para premium. Os valores são exemplos — use a calculadora com os seus números.

## Dados abertos

A tabela está em [`dados/custos-carro-2026.csv`](dados/custos-carro-2026.csv) com as colunas:

```
perfil, valor_carro_reais, km_mes, custo_caixa_mensal_reais, depreciacao_mensal_reais, custo_total_mensal_reais, custo_por_km_caixa_reais, custo_por_km_total_reais, custo_caixa_anual_reais, custo_total_anual_reais, pagina
```

Você pode usar os dados citando a fonte: **Moedux — Custos de manter um carro no Brasil (2026), https://github.com/jhonnysabino/quanto-custa-manter-um-carro-brasil**.

## Calcule com os seus números

Escolha o seu perfil e ajuste os blocos do mês: https://www.moedux.com/calculadoras/quanto-custa-manter-um-carro?utm_source=github&utm_medium=repo&utm_campaign=custo-carro-2026

Depois de saber o custo, o próximo problema é se ele cabe no seu mês: a prévia do Mar Vermelho mostra em que data o seu saldo chega a zero com esse custo como Saída mensal — https://www.moedux.com/previa-mar-vermelho?utm_source=github&utm_medium=repo&utm_campaign=custo-carro-2026

## Licença

Dados e texto: CC BY 4.0 — use, adapte e cite a fonte. https://creativecommons.org/licenses/by/4.0/
