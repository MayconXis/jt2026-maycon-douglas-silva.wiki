# Decisões e Premissas

Cada decisão técnica desta análise foi tomada de forma explícita e registrada. Abaixo, para cada uma: **o que** foi decidido, **por quê**, e **o impacto** de ter decidido diferente. É essa cadeia que torna a recomendação auditável.

## 1. Deduplicar o Price_AV pela captura mais recente

**Decisão.** O mesmo par `(imóvel, data-de-estadia)` aparecia várias vezes no Price_AV, com preços diferentes. Mantivemos **a captura mais recente**, usando `aquisition_date` como desempatador. Resultado: 118.839 → 59.040 linhas.

**Por quê.** As duplicatas não são série temporal de reservas — são recapturas do mesmo calendário em momentos diferentes, com o preço dinâmico do Airbnb variando entre elas. A captura mais recente é a foto mais fiel do estado atual do anúncio.

**Impacto de decidir diferente.** Manter todas as capturas inflaria artificialmente a contagem de noites e misturaria preços de instantes diferentes, distorcendo tanto o ADR quanto a ocupação inferida. Pegar a captura *mais antiga* traria preços desatualizados.

## 2. Deduplicar o Hosts por `owner_id`

**Decisão.** `drop_duplicates` por `owner_id`, mantendo o snapshot mais recente. Resultado: 4.440 → 3.057 linhas.

**Por quê.** Os snapshots repetidos de um mesmo `owner_id` caíam numa janela de ~1 hora — é a **mesma raspagem repetida**, não histórico real do anfitrião. Além disso, métricas de host devem ser agregadas por `owner_id`, nunca por nome: operadoras profissionais têm um nome e muitos imóveis.

**Impacto de decidir diferente.** Não deduplicar contaria o mesmo anfitrião várias vezes, enviesando qualquer métrica de concentração ou profissionalização do mercado.

## 3. Criar `suburb_norm` + mapa de sinônimos

**Decisão.** Normalizar o campo de bairro nas duas bases (minúsculas, sem acento, espaços colapsados) e aplicar um mapa manual de sinônimos (ex.: "jardim praia mar" → "jardim praiamar"; "taboleiro" → "tabuleiro dos oliveiras"). Resultado: de 8 para **12 bairros cruzáveis** (84% da oferta VivaReal, 99% da Airbnb).

**Por quê.** As bases não compartilham chave geográfica e o VivaReal não tem coordenadas. Sem normalizar, grafias quase-iguais ficariam como bairros distintos e o cruzamento aluguel↔venda perderia dezenas de imóveis.

**Impacto de decidir diferente.** Cruzar só pelas grafias exatas reduziria a amostra de yield por bairro, jogando células importantes abaixo do mínimo de 10 e enfraquecendo a comparação Centro × Meia Praia.

## 4. Mediana em vez de média

**Decisão.** Todas as métricas por grupo (ADR, ocupação, receita, preço de compra) usam **mediana**.

**Por quê.** Preços de aluguel e de venda têm cauda longa — um punhado de imóveis de luxo puxa a média para cima e não representa o imóvel típico. A mediana é robusta a esses outliers.

**Impacto de decidir diferente.** Com média, um único anúncio de R$6 milhões num bairro elevaria o "preço típico" e afundaria o yield do grupo inteiro, produzindo um ranking que reflete outliers, não o mercado.

## 5. Anualização por parâmetro `s = 50%`

**Decisão.** Receita anual = receita da janela ÷ `s`, com **base s = 50%** (multiplicador 2,0) e sensibilidade em s = 40% e s = 60%.

**Por quê.** A janela de 105 dias cobre só a alta temporada; não há dado do ano inteiro. Em vez de esconder um multiplicador fixo, `s` nomeia explicitamente a suposição de sazonalidade — e o **ranking dos perfis é invariante a `s`** (só o nível absoluto muda). Isso blinda a conclusão contra a incerteza da anualização.

**Impacto de decidir diferente.** Um `s` menor (mais concentração na alta) elevaria todos os yields uniformemente; um `s` maior os reduziria. Em nenhum cenário testado o vencedor ou o perdedor mudam — por isso a decisão é segura.

 <div align="center">
  <img src="https://github.com/user-attachments/assets/03af0e26-7b45-43dd-8948-8219f9cbc037" width="800" alt="Sensibilidade da Anualização" />
</div>

## 6. Filtro mínimo de 10 imóveis por grupo

**Decisão.** Grupos com menos de 10 imóveis (no lado Airbnb **ou** VivaReal) são marcados `amostra_insuficiente` em vez de reportar um número.

**Por quê.** Medianas de grupos de 1–5 imóveis são instáveis e viram conclusões falsas. O filtro é o que separou os perfis reportáveis dos ruidosos.

**Impacto de decidir diferente.** Sem o filtro, apartamentos de 4–5 quartos e casas grandes (n=6 a 12) apareceriam no topo do ranking de receita — mas com amostra pequena demais para sustentar a recomendação. Foi o filtro que evitou recomendar um nicho instável.

## 7. Ocupação inferida como teto (upper bound)

**Decisão.** Tratar a ocupação inferida como um **limite superior**, não como ocupação realizada, e declarar isso em toda a análise.

**Por quê.** Uma noite ausente do calendário pode ser reserva **ou** bloqueio do anfitrião — os dados não distinguem. Assumir que toda ausência é reserva superestimaria a ocupação.

**Impacto de decidir diferente.** Vender a ocupação inferida como "real" produziria yields otimistas demais e uma recomendação superconfiante. Como o viés é consistente entre perfis, ele **não distorce o ranking** — mas os níveis absolutos precisam ser lidos como teto.

## 8. Não aplicar a correção de viés de captura

**Decisão.** Medimos o *pickup* não realizado (20% das noites de fevereiro reservadas em 14 dias, 8% de março, 3% de abril → janela subestima a receita em ~10–15%), mas optamos por **não** aplicar a correção.

**Por quê.** Empilhar correção sobre correção sem dado de reserva real adicionaria incerteza em vez de precisão. Mantivemos a receita observada como **base conservadora** e o viés como limitação declarada.

**Impacto de decidir diferente.** Aplicar a correção elevaria os yields, especialmente dos perfis mais dependentes do ombro de temporada (a orla) — ou seja, reforçaria ainda mais a recomendação do 2q de Meia Praia. Não corrigir é a escolha mais defensável.
