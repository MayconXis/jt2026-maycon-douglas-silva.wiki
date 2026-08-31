# Achados e Insights

Os cinco achados mais importantes da análise, em linguagem acessível.

## 1. Compactos rendem menos por um motivo estrutural — e isso resistiu a três testes

No agregado, um compacto (studio ou 1 quarto) rende **metade** de um apartamento maior: ADR de R$385 contra R$592, ocupação de 31% contra 43%. A ocupação baixa era o número mais suspeito da análise, então foi atacada por três ângulos:

1. **Não é calendário aberto por descuido.** Só 9% dos apartamentos de 1 quarto têm mais de 90 das 105 noites abertas; a mediana é 76 noites abertas.
2. **A distribuição inteira é mais aberta, não só a ponta.** No p25 e na mediana, os compactos têm sistematicamente mais noites vagas que os apartamentos de 2–3 quartos.
3. **Não é anúncio novo.** Só 8% dos compactos têm zero reviews; isolando os 92% estabelecidos, a ocupação continua em 29%.

**Insight:** a menor demanda por compactos em Itapema é um **fato do mercado**, não um artefato de gestão. Itapema é destino de família e grupo — a demanda pende para imóveis maiores.

## 2. Paradoxo de Simpson: o mix de produto explica quase tudo sobre "localização"

Comparar receita bruta por bairro parece medir localização, mas na verdade mede **tipologia disfarçada**. Meia Praia é 54% de apartamentos de 3 quartos e só 5% compactos; o Centro é 40% compactos e 23% de 3 quartos.

Quando se controla por tipologia (2q com 2q, 3q com 3q), acontece uma reversão clássica: **no agregado Meia Praia > Centro, mas dentro do estrato de 3 quartos o Centro rende mais** (R$29.600 vs R$26.790). O Centro parecia fraco porque está carregado de compactos de baixa receita que afundam sua média — não porque a localização seja ruim.

**Insight:** nunca conclua sobre localização sem comparar maçã com maçã. O Centro é uma praça de **diária cara e ocupação menor**, não uma praça fraca.

<div align="center">
  <img src="https://github.com/user-attachments/assets/df5c782f-4a15-4ebd-9250-6f29c3d25132" width="800" alt="Paradoxo de Simpson" />
</div>

## 3. Yield ≠ receita: o Centro perde mesmo rendendo mais

Este é o coração da recomendação. O apartamento de 3 quartos no Centro **rende mais em reais** que o da orla (R$59.200 vs R$53.580 ao ano), mas o **preço de compra sobe mais rápido** que a receita (R$2,10M vs R$1,885M). Os dois efeitos se cancelam e o yield empata.

O compacto vai longe demais na direção oposta: corta o preço para R$890k, mas corta a receita ainda mais (R$12,4k na janela). O **2 quartos é o ponto de equilíbrio** — cada real investido rende mais. Por isso o vencedor não é quem fatura mais, e sim quem tem a melhor relação receita/custo.

**Insight:** receita alta é uma armadilha se o preço de entrada for alto demais. A conta só fecha no yield.

## 4. O bug sazonal encontrado e corrigido

Uma primeira versão do cálculo reportou um "colapso" do Centro em fevereiro: **7% de ocupação contra 32%** da orla — um número dramático que teria virado uma conclusão forte. Ao validar a hipótese alternativa levantada pelo próprio processo (seria artefato de horizonte de calendário?), descobriu-se que **o código estava errado**, por duas causas:

- imóveis sem nenhuma noite de fevereiro no calendário foram tratados como **0% ocupados** (quando na verdade o calendário nem alcançava fevereiro);
- imóveis cujo calendário nem chegava a fevereiro foram incluídos na comparação.

Restringindo aos imóveis cujo calendário comprovadamente passa de fevereiro (93% chegam a março, 87% a abril), o gap real é **modesto: 34% no Centro vs 43% na orla (~9 pontos)**.

**Insight:** o achado mais dramático era o mais frágil. A disciplina de testar a hipótese alternativa antes de registrar transformou um erro em uma correção — e o processo está documentado no `ai-log/`.

## 5. Morretes: um achado inesperado na grade completa

Os cinco perfis do relatório foram escolhidos em torno da tese (Centro × Meia Praia). Mas a **grade completa** de bairro × tipologia — a mesma que alimenta o recomendador e o chat do dashboard — revela um candidato fora do radar: **apartamento de 2 quartos em Morretes, com yield bruto de 4,33%**, acima até do vencedor oficial (3,83%).

O motor é o preço de entrada baixo: receita anual de R$34.200 sobre um preço mediano de compra de apenas **R$790.000** (contra R$1,08M em Meia Praia), com **oferta de venda abundante** (n=1.037 anúncios no VivaReal). A ressalva honesta: a amostra de operação é menor (n=51 vs 187 em Meia Praia), então Morretes precisaria passar pela mesma bateria de robustez antes de virar recomendação — mas é exatamente o tipo de pista que um segundo ciclo de análise deveria perseguir.

**Insight:** a resposta "certa" para o desafio é o 2q de Meia Praia (líquido, defensável, robusto), mas a ferramenta construída **abre a porta** para hipóteses que a pergunta original não pedia. É a diferença entre entregar um número e entregar um instrumento de decisão.
