# Metodologia

A recomendação parte de cinco bases de dados reais de Itapema — Airbnb (via `Details`, `Hosts`, `Mesh`, `Price_AV`) e mercado de venda (`VivaReal`) — limpas e cruzadas **antes** de qualquer cálculo. O princípio que guia tudo: cada premissa é decidida e escrita explicitamente antes da primeira conta, porque premissas escondidas viram conclusões falsas.

## As 4 perguntas do desafio

**Pergunta 1 — Qual o melhor perfil de imóvel?**
Respondida cruzando tipologia (apartamento/casa/outros) × nº de quartos, com receita medida por grupo e filtro mínimo de 10 imóveis. Resultado: o **apartamento de 2–3 quartos** é o de melhor receita sustentável; os **compactos (0–1 quarto)** são os de menor receita. A baixa ocupação dos compactos passou por **três testes de robustez** (calendário, distribuição inteira, anúncio novo vs estabelecido) e sobreviveu a todos — é estrutural, não artefato. 

<div align="center">
  <img src="https://github.com/user-attachments/assets/320ca1a3-56b8-4f4d-92f3-0c3ca4f2553e" width="800" alt="Mapa de Itapema" />
</div>


**Pergunta 2 — Qual a melhor localização (em receita)?**
Meia Praia lidera em receita, mas o ranking bruto por bairro é enganoso porque **os bairros vendem tipologias diferentes**. Controlando por tipologia (comparando 2q com 2q, 3q com 3q), aparece um **Paradoxo de Simpson**: no agregado Meia Praia > Centro, mas dentro do estrato de 3 quartos a ordem se inverte. A vantagem do Centro no 3q, porém, **não é estatisticamente significativa** (n=45, bootstrap sobreposto, Mann-Whitney p=0,27) — fica como observação direcional, não argumento central.

<div align="center">
  <img src="https://github.com/user-attachments/assets/d790d07a-0dd7-42ce-bd49-b369d698e406" width="800" alt="Mapa de Itapema" />
</div>

**Pergunta 3 — Que características explicam as receitas?**
Deliberadamente marcada como **fora de escopo** pela restrição de tempo (take-home de 1 dia). A modelagem de drivers individuais (superhost, reviews, gestão profissional, comodidades) exigiria uma regressão controlando por tipologia e localização, e traria endogeneidade relevante (esses atributos são em parte *resultado* de boa performance, não só causa). Fica como próximo passo prioritário — declarar o que **não** foi feito é parte do rigor.

**Pergunta 4 — Qual o yield, e a tese interna se sustenta?**
Cruzando receita anual com o preço mediano de compra (VivaReal por bairro × quartos). Veredito: o **2q de Meia Praia** lidera (3,83%) e o **compacto no Centro** é o último (2,79%) — a tese está **refutada**. O ranking é **invariante ao parâmetro de anualização** (s = 40%/50%/60%), então não depende do chute de sazonalidade.

<div align="center">
  <img src="https://github.com/user-attachments/assets/ac712446-2e73-4c50-8d86-383daad88a1c" width="800" alt="Mapa de Itapema" />
</div>

## Premissas fechadas

| Premissa | Valor | Por quê |
|---|---|---|
| **TOTAL_DIAS** | **105** noites (06/jan–20/abr/2025) | É o período que o calendário Price_AV realmente cobre. Não há dado de maio a dezembro — assumir "um ano" seria inventar. |
| **Ocupação inferida** | (105 − noites abertas) ÷ 105, como **teto (upper bound)** | Uma noite ausente do calendário pode ser reserva **ou** bloqueio do anfitrião; os dois são indistinguíveis, então a ocupação real é ≤ a inferida. |
| **Anualização** | receita anual = receita da janela ÷ **s**, base **s = 50%** | A janela é só alta temporada. `s` nomeia a fração da receita anual concentrada nela; o ranking é invariante a `s` (testado em 40% e 60%). |
| **Mediana** (não média) | em todas as métricas por grupo | Preços de aluguel e venda têm cauda longa; poucos imóveis de luxo distorcem a média. A mediana é robusta a isso. |
| **Filtro mínimo** | **n ≥ 10** imóveis por grupo | Abaixo disso a mediana é instável e vira conclusão falsa. Grupos menores são marcados "amostra insuficiente" em vez de reportar um número. |
| **Yield** | **bruto** (não desconta gestão, condomínio, IPTU) | Faltam dados de custo operacional completos; o líquido é menor, mas o ranking relativo se mantém. |

## Pipeline de dados

```
DADOS BRUTOS (5 CSVs)          LIMPEZA                          ANÁLISE                          YIELD                          SAÍDA
                               limpeza_itapema.py               analise_investimento.py
─────────────────────          ──────────────────────────      ──────────────────────────      ─────────────────────────      ──────────────────────────
Details_Itapema.csv     ┐      Price: dedup (imóvel, data)      ADR mediano por imóvel           receita_anual (÷ s=50%)        relatorio.md
Mesh_Ids_Data.csv       │        → captura mais recente         ocupação inferida (teto)                ÷                       dashboard (index.html)
Price_AV_Itapema.csv    ├───▶  Hosts: dedup owner_id       ───▶ receita = ADR × ocup × 105    ───▶ preço mediano de compra ───▶ dados/yield_comparativo.csv
Hosts_ids_Itapema.csv   │        → snapshot mais recente        mediana por grupo                (VivaReal, bairro × quartos)   dados/receita_por_perfil.csv
VivaReal_Itapema.csv    ┘      VivaReal: suburb_norm            (mínimo 10 imóveis/grupo)        = yield bruto                  dados/receita_por_bairro.csv
                                 + mapa de sinônimos
                               → grava em dados/clean/
```

**Chaves de junção:** `airbnb_listing_id` liga Details↔Mesh↔Price_AV; `owner_id` liga Details↔Hosts; `suburb_norm` liga VivaReal↔Airbnb **por bairro** (o VivaReal não tem coordenadas, então o cruzamento com o mercado de venda é necessariamente agregado por bairro, não imóvel a imóvel).

**Universo:** a análise de receita usa os **1.005 imóveis com dado de Price_AV — 22,6% dos 4.441 anúncios**. É uma amostra enviesada para imóveis ativos/profissionais (ver [[Limitações]]).
