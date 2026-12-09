# 📦 Painel de Performance Logística — Power BI

Painel de indicadores logísticos para uma **distribuidora de alimentos**, construído em Power BI com modelagem em estrela e medidas em DAX. O painel acompanha prazo de entrega, custo de frete, avarias e desempenho por transportadora e por categoria de produto.

> ⚠️ **Os dados são fictícios.** Foram gerados de forma sintética exclusivamente para este projeto de portfólio. Nenhum número aqui representa uma empresa real.

---

## 🖼️ Prévia

| Visão Geral | Transportadoras |
|---|---|
| ![Visão Geral](imagens/visao-geral.png) | ![Transportadoras](imagens/transportadoras.png) |

| Produtos | Detalhamento |
|---|---|
| ![Produtos](imagens/produtos.png) | ![Detalhamento](imagens/detalhamento.png) |

---

## 🎯 Perguntas de negócio

- As entregas estão chegando no prazo?
- Quanto a operação gasta de frete, por entrega e por quilo transportado?
- Qual transportadora entrega melhor e qual custa mais?
- Quais produtos e categorias concentram mais avarias e perdas?
- Como o desempenho varia mês a mês?

---

## 📊 Indicadores (KPIs)

| Indicador | O que mede | Referência usada no painel |
|---|---|---|
| **Total de Entregas** | Quantidade de pedidos no período | — |
| **OTIF %** | % de pedidos entregues no prazo sobre o total de pedidos | Verde a partir de 95%, amarelo entre 90% e 95%, vermelho abaixo de 90% |
| **Lead Time Médio** | Dias médios entre a data do pedido e a data da entrega | — |
| **Custo Médio do Frete** | Custo médio de frete por pedido | — |
| **Custo por Kg** | Custo total de frete dividido pelo peso total transportado | — |
| **Taxa de Avarias/Perdas** | % de pedidos com produto avariado ou perdido | Referência sugerida: até 3% |

---

## 🔎 Resultados em destaque (no dataset fictício)

Visão geral: **900 entregas**, **OTIF de 69%**, **lead time médio de 3,06 dias** e **custo médio de frete de R$ 233,84**.

| Transportadora | Modal | OTIF % | Custo médio do frete | Custo por Kg | Taxa de avarias/perdas |
|---|---|---:|---:|---:|---:|
| Congel Express | Rodoviário Refrigerado | 74% | R$ 268,09 | R$ 3,14 | 8% |
| Malha Sul Logística | Rodoviário | 73% | R$ 196,62 | R$ 2,33 | 8% |
| Via Expressa Cargas | Rodoviário | 71% | R$ 205,05 | R$ 2,24 | 6% |
| RapidoLog Transportes | Rodoviário | 66% | R$ 219,14 | R$ 2,24 | 7% |
| FrioTrans Refrigerados | Rodoviário Refrigerado | 64% | R$ 276,79 | R$ 3,06 | 10% |

O que o painel evidencia:

- As **duas transportadoras de carga refrigerada** têm os maiores custos, tanto por pedido quanto por quilo.
- A **FrioTrans** tem o menor OTIF (64%) e a maior taxa de avarias/perdas (10%).
- Os **produtos perecíveis** (hortifruti, laticínios e congelados) ocupam o topo do ranking de avarias/perdas. Banana (19%), Iogurte Natural (18%) e Hambúrguer Congelado (14%) são os primeiros.
- O OTIF oscila entre cerca de 64% e 73% ao longo dos meses de janeiro a junho de 2026.

> Esses padrões decorrem das premissas usadas para gerar os dados (veja a seção **Sobre os dados**, mais abaixo). O objetivo do projeto é demonstrar a construção do painel, não tirar conclusões sobre operações reais.

---

## 🗂️ Estrutura do relatório

1. **Visão Geral** — cartões de KPI (Total de Entregas, OTIF %, Lead Time Médio, Custo Médio do Frete), evolução mensal do OTIF e quantidade de entregas por status.
2. **Transportadoras** — OTIF por transportadora, tabela comparativa e gráficos de Custo por Kg e Taxa de Avarias/Perdas.
3. **Produtos** — peso transportado por categoria, ranking de produtos por taxa de avarias/perdas e filtro por produto perecível (Sim/Não).
4. **Detalhamento** — tabela de pedidos com filtros por transportadora, UF de destino, status da entrega e período.

---

## 🧱 Modelo de dados (esquema estrela)

```
Dim_Transportadoras ──┐
                      ├──< Fato_Entregas >── Dim_Calendario
Dim_Produtos ─────────┘
```

**Relacionamentos (muitos para um):**

- `Fato_Entregas[TransportadoraID]` → `Dim_Transportadoras[TransportadoraID]`
- `Fato_Entregas[ProdutoID]` → `Dim_Produtos[ProdutoID]`
- `Fato_Entregas[DataPedido]` → `Dim_Calendario[Data]`

**Tabelas:**

| Tabela | Conteúdo | Principais colunas |
|---|---|---|
| `Fato_Entregas` | Uma linha por pedido (900 linhas) | PedidoID, DataPedido, DataPrevista, DataEntrega, TransportadoraID, ProdutoID, ArmazemOrigem, UF_Destino, CidadeDestino, QuantidadeItens, PesoTotalKg, DistanciaKm, CustoFreteR$, StatusEntrega |
| `Dim_Transportadoras` | 5 transportadoras | TransportadoraID, Nome, Modal |
| `Dim_Produtos` | 25 produtos em 6 categorias | ProdutoID, Categoria, Produto, PesoUnitarioKg, Perecivel |
| `Dim_Calendario` | Uma linha por dia, de 01/01/2026 a 30/06/2026 | Data, Ano, Mes, MesNome, Trimestre, DiaSemana |

`StatusEntrega` assume quatro valores: `Entregue no Prazo`, `Entregue com Atraso`, `Avariada/Perda` e `Cancelada`.

---

## 🧮 Medidas DAX

```dax
Total Entregas = COUNTROWS(Fato_Entregas)
```

```dax
Entregas No Prazo =
CALCULATE(
    [Total Entregas],
    Fato_Entregas[StatusEntrega] = "Entregue no Prazo"
)
```

```dax
OTIF % = DIVIDE([Entregas No Prazo], [Total Entregas])
```

```dax
Lead Time Medio =
AVERAGEX(
    Fato_Entregas,
    DATEDIFF(Fato_Entregas[DataPedido], Fato_Entregas[DataEntrega], DAY)
)
```

```dax
Custo Medio do Frete = AVERAGE(Fato_Entregas[CustoFreteR$])
```

```dax
Custo por Kg =
DIVIDE(
    SUM(Fato_Entregas[CustoFreteR$]),
    SUM(Fato_Entregas[PesoTotalKg])
)
```

```dax
Taxa de Avarias/Perdas =
DIVIDE(
    CALCULATE(
        [Total Entregas],
        Fato_Entregas[StatusEntrega] = "Avariada/Perda"
    ),
    [Total Entregas]
)
```

**Decisões e limitações do cálculo:**

- O OTIF é uma versão simplificada: o dataset não tem a quantidade entregue por pedido, então o "in full" não é medido de forma independente. Um pedido conta como OTIF quando o status é `Entregue no Prazo`.
- Pedidos cancelados entram no denominador do OTIF e da taxa de avarias, pois a base de cálculo é o total de pedidos.
- Pedidos cancelados não têm `DataEntrega`, então ficam de fora da média do lead time.

---

## 🎨 Design

- Tema personalizado em [`tema/tema_painel_performance_logistica.json`](tema/tema_painel_performance_logistica.json), com paleta em azul-marinho (`#1F4E78`) e tons de azul, verde, laranja e vermelho de apoio.
- Formatação condicional nos cartões de OTIF % (verde, amarelo e vermelho conforme a faixa).
- Layout em grade, com título em cada página, filtros agrupados e gráficos alinhados.

**Para aplicar o tema:** no Power BI Desktop, vá em *Exibição → Temas → Procurar temas* e selecione o arquivo `.json`.

---

## 🧪 Sobre os dados

Os dados foram gerados por um script com semente fixa (resultado reproduzível), seguindo estas premissas:

- 900 pedidos entre 01/01/2026 e 30/06/2026, com prazo prometido de 1 a 5 dias.
- 5 transportadoras (3 rodoviárias e 2 de carga refrigerada), 2 centros de distribuição de origem e 15 cidades de destino em 10 UFs.
- 25 produtos em 6 categorias (Hortifruti, Laticínios, Grãos e Cereais, Bebidas, Congelados e Mercearia). Hortifruti, laticínios e congelados são marcados como perecíveis.
- Status sorteado por probabilidades fixas (cerca de 70% no prazo), com **chance extra de avaria/perda para produtos perecíveis**.
- Custo de frete calculado em função da distância e do peso, com variação aleatória e **acréscimo de 35% para transportadoras refrigeradas**.

---

## ▶️ Como abrir

**Requisitos:** [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (gratuito, para Windows).

1. Baixe o arquivo `painel_performance_logistica.pbix`.
2. Abra no Power BI Desktop. Os dados já estão carregados no arquivo.
3. Se quiser atualizar ou trocar a base, acesse *Transformar dados → Configurações da fonte de dados* e aponte para `dados/dataset_logistica_distribuidora_alimentos.xlsx`, ajustando o caminho para a sua máquina.

---

## 🛠️ Competências demonstradas

- Modelagem de dados em esquema estrela
- Medidas e cálculos em DAX (`CALCULATE`, `DIVIDE`, `AVERAGEX`, `DATEDIFF`)
- Definição e interpretação de KPIs logísticos (OTIF, lead time, custo por kg, avarias)
- Visualização de dados, formatação condicional e padronização visual com tema personalizado
- Organização de relatório em várias páginas, com filtros e segmentações

---

## 🚀 Possíveis evoluções

- Mapa com entregas e OTIF por UF de destino
- Comparação do OTIF com uma meta configurável (parâmetro *What-if*)
- Análise de atraso em dias por transportadora e por rota
- Páginas de detalhamento acessadas por *drill-through*

---

## 👤 Autor

Projeto de portfólio feito por **Erick Pessanha Martins**.

🔗 [LinkedIn](https://www.linkedin.com/in/erick-pessanha-martins)
