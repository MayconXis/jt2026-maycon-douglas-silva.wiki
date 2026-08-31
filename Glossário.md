# Glossário

Os termos técnicos usados na análise, definidos em linguagem direta.

### ADR (Average Daily Rate)
Diária média — aqui, a **mediana** das diárias de um imóvel no calendário observado. É o "preço por noite" típico daquele anúncio. Usamos mediana em vez de média para não deixar poucas diárias muito altas distorcerem o valor.

### Ocupação inferida
Estimativa de quão cheio fica um imóvel: **(105 − noites abertas no calendário) ÷ 105**. Se um anúncio tem 40 das 105 noites disponíveis, inferimos 65 noites ocupadas → 62% de ocupação. É **inferida** porque não vemos reservas diretamente, só quais noites estão abertas.

### Upper bound (teto)
Um limite superior. A ocupação inferida é um upper bound porque uma noite ausente do calendário pode ser uma **reserva** ou um **bloqueio** do anfitrião — não conseguimos distinguir, então a ocupação real é **no máximo** a inferida, nunca maior. Todo número de receita e yield herda esse teto.

### Yield bruto
Retorno anual sobre o capital investido: **receita anual ÷ preço de compra**. Um yield de 3,83% significa que o imóvel gera 3,83% do seu preço de compra em receita por ano. É **bruto** porque não desconta custos operacionais (gestão, condomínio, IPTU); o yield **líquido** seria menor.

### s (parâmetro de anualização)
A fração da receita anual que se concentra na janela observada (alta temporada). Como só temos 105 dias de dados, estimamos a receita anual dividindo a receita da janela por `s`. **Base: s = 50%** — ou seja, assumimos que metade do faturamento do ano acontece nesses 105 dias (multiplicador 2,0). Testamos também s = 40% e s = 60% para mostrar que o ranking dos perfis não muda.

### Paradoxo de Simpson
Um fenômeno estatístico em que uma tendência que aparece no agregado **se inverte** quando os dados são separados em grupos. Aqui: no total, Meia Praia rende mais que o Centro; mas **dentro do estrato de 3 quartos**, o Centro rende mais. A causa é o mix de produto — o Centro tem muitos compactos de baixa receita que afundam sua média geral e escondem um segmento de 3 quartos competitivo. A lição: sempre compare grupos comparáveis antes de concluir.

### suburb_norm
O campo de bairro **normalizado** — em minúsculas, sem acento e com espaços colapsados — mais um mapa manual de sinônimos. Serve de chave para cruzar o Airbnb com o VivaReal por bairro, já que as bases não compartilham identificador geográfico e o VivaReal não tem coordenadas. Foi ele que elevou de 8 para 12 os bairros cruzáveis entre as bases.

### TOTAL_DIAS
O tamanho da janela temporal coberta pelo calendário: **105 noites** (06/jan a 20/abr de 2025). É o denominador da ocupação inferida e a base da receita da janela. Foi medido diretamente nos dados, não assumido — calendários de captura única costumam cobrir só alguns meses à frente, então "um ano" seria uma suposição errada.

### Pickup (viés de captura)
As noites que ainda estavam abertas quando o calendário foi fotografado, mas que **viriam a ser reservadas** depois. Medimos o pickup comparando ondas de raspagem (20% das noites de fevereiro fecharam em 14 dias, 8% de março, 3% de abril). Ele indica que a janela **subestima** a receita real do ombro em ~10–15% — um viés que deixamos declarado em vez de corrigir, mantendo os números conservadores.
