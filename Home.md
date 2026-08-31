# Recomendação de Investimento Imobiliário — Itapema (SC)

Entrega do **Hackathon Jovens Talentos AI Builder 2026 · Seazone**. Análise de dados reais do mercado de short-stay (Airbnb) e de venda (VivaReal) de Itapema (SC) para decidir **onde e no que investir** — construída com IA (Claude) como ferramenta de trabalho, não como gerador de respostas prontas.
 

<div align="center">
  <img src="https://github.com/user-attachments/assets/9fc65dd0-7de2-4b7e-b721-a0634371d1d3" width="800" alt="Dashboard Seazone" />
</div>

## Recomendação em uma linha

**Compre apartamentos de 2 quartos em Meia Praia.** É o perfil de maior eficiência de capital do mercado analisado — yield bruto de **3,83% a.a. na janela de alta temporada**, 20% acima do segundo colocado — e o mais líquido dos dois lados (187 imóveis em operação, 243 à venda). A tese interna dos "compactos no Centro" está **refutada**: é o **pior** dos cinco perfis testados (2,79%).

## Como navegar esta wiki

- **[[Metodologia]]** — as 4 perguntas do desafio, como cada uma foi respondida, as premissas e o diagrama do pipeline de dados.
- **[[Decisões e Premissas]]** — cada decisão técnica e de negócio: o que foi decidido, por quê, e o impacto de ter decidido diferente.
- **[[Achados e Insights]]** — os 5 achados centrais explicados em linguagem acessível.
- **[[Limitações]]** — tudo o que a análise não cobre, declarado abertamente.
- **[[Glossário]]** — os termos técnicos definidos (ADR, yield, ocupação inferida, Paradoxo de Simpson…).

## Arquivos principais do repositório

- [`relatorio.md`](https://github.com/MayconXis/jt2026-maycon-douglas-silva/blob/main/relatorio.md) — **a resposta**: recomendação, as quatro perguntas e a posição sobre a tese, com tom executivo.
- [`PROCESSO.md`](https://github.com/MayconXis/jt2026-maycon-douglas-silva/blob/main/PROCESSO.md) — uma página sobre **como a IA foi usada** (brainstorm, erros corrigidos, hipóteses recusadas).
- [`index.html`](https://github.com/MayconXis/jt2026-maycon-douglas-silva/blob/main/index.html) — **dashboard interativo** (GitHub Pages): mapa, gráficos, recomendador personalizado e chat com agente analítico.
- [`scripts/`](https://github.com/MayconXis/jt2026-maycon-douglas-silva/tree/main/scripts) — pipeline reproduzível (`limpeza_itapema.py` + `analise_investimento.py`).
- [`ai-log/`](https://github.com/MayconXis/jt2026-maycon-douglas-silva/tree/main/ai-log) — o diálogo completo com a IA, em 4 partes.

## O veredito em números (yield bruto, cenário base s = 50%)

| Perfil                   |     Yield | Receita anual | Preço de compra |
| ------------------------ | --------: | ------------: | --------------: |
| **Apto 2q — Meia Praia** | **3,83%** |      R$41.400 |     R$1.080.000 |
| Apto 2q — Centro         |     3,18% |      R$36.594 |     R$1.150.000 |
| Apto 3q — Meia Praia     |     2,84% |      R$53.580 |     R$1.885.000 |
| Apto 3q — Centro         |     2,82% |      R$59.200 |     R$2.100.000 |
| Compacto 0–1q — Centro   |     2,79% |      R$24.838 |       R$890.000 |
