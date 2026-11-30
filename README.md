# COVID-19 no Brasil: onde, quando e quanto?

Análise exploratória em Python da base **Brasil.IO – COVID-19** (25/02/2020 a 30/07/2020), feita para o desafio *Investigue uma pergunta com Python*.

## Integrantes
- Natacha Stephany Sousa da Silva
- João Matheus Araújo Braga Martins
- Samuel

## Base de dados
- **Fonte:** [Brasil.IO](https://brasil.io/dataset/covid19/), espelhada no Kaggle em [`rafaelds/covid19-brasilio`](https://www.kaggle.com/datasets/rafaelds/covid19-brasilio)
- `dados/caso.csv`: 441.580 linhas. Casos e óbitos acumulados por estado e município, por dia, tirados dos boletins das secretarias de saúde.
- `dados/obito_cartorio.csv`: 9.881 linhas. Óbitos registrados em cartório por estado e dia, em 2019 e 2020.
- Os arquivos estão **sem nenhuma alteração**. Toda a limpeza acontece dentro do notebook.

**Por que essa base:** é pública e grande (inviável de trabalhar bem numa planilha), traz duas fontes independentes sobre o mesmo fenômeno e tem recortes naturais para comparação.

## Contexto e perguntas
A análise é feita do ponto de vista de um **gestor de saúde pública** que precisa decidir onde alocar recursos, como interpretar os boletins diários e o quanto confiar nos números oficiais.

| # | Pergunta |
|---|---|
| P1 | Quais estados e regiões têm maior **incidência** e **letalidade**? |
| P2 | Em quais **dias da semana** são registrados mais casos novos? |
| P3 | A letalidade é **maior nas capitais** do que no interior? **(teste de hipótese)** |
| P4 | Quanto os **óbitos em cartório** de 2020 superaram 2019? |

## Principais conclusões
1. **Impacto muito desigual.** O Norte teve a maior incidência (≈ 2.200 casos/100 mil). RR teve quase 9 vezes a taxa de MG. A letalidade mais alta ficou com **RJ (8,2%)** e **PE (7,0%)**, estados de incidência baixa. Incidência e letalidade não se correlacionam (Spearman ρ ≈ −0,14; p ≈ 0,48).
2. **Ritmo semanal artificial nos boletins.** Domingo e segunda registram cerca de 30% menos casos que um dia típico, e terça a sexta compensam. Em 16 de 16 semanas o menor registro caiu no domingo ou na segunda. A leitura correta é sempre a **média móvel de 7 dias**.
3. **Capitais têm letalidade aparente maior.** A mediana foi de 3,15% nas capitais contra 2,00% no interior (municípios com ≥ 100 casos). **Mann-Whitney U: p ≈ 0,0003**, então rejeitamos H₀. O efeito é moderado (delta de Cliff = 0,40; IC 95% da diferença das medianas: +0,6 a +2,1 p.p.) e o resultado se mantém no t de Welch e em todos os cortes testados.
4. **Excesso de mortalidade.** De março a junho de 2020 houve **+57,6 mil óbitos (+14,7%)** em relação a 2019, concentrados no Norte (+49%) e no Nordeste (+25%). Nessas regiões o excesso supera os óbitos registrados como COVID, um indício de subnotificação.

**Limitações:** letalidade aparente depende da testagem; casos podem ser registrados no município do hospital; os dados vão só até jul/2020; julho foi excluído dos cartórios por atraso de registro; o excesso compara com um único ano; a análise é observacional (associação, não causa).

## Estrutura
```
.
├── dados/
│   ├── caso.csv              # base original
│   └── obito_cartorio.csv    # base original
├── analise_covid.ipynb       # notebook executado e comentado
├── requirements.txt
└── README.md
```

## Como executar
```bash
pip install -r requirements.txt
jupyter notebook analise_covid.ipynb
```
Depois use **Kernel → Reiniciar e executar tudo**. O notebook lê os dados por caminho relativo (`dados/caso.csv`), então rode-o a partir da raiz do repositório.
