# Limitações

<div align="center">
  <img src="https://github.com/user-attachments/assets/ece8c5eb-b4b2-4c31-af80-f74becdef400" width="800" alt="Método e Limites da Análise" />
</div>

Toda limitação da análise, declarada abertamente. Esconder um "asterisco" enfraquece a credibilidade mais do que mostrá-lo — e nenhuma destas invalida a recomendação, porque cada uma tem direção conhecida.

## Ocupação é teto, não realizado
A ocupação inferida confunde **reserva** com **bloqueio do anfitrião** — uma noite ausente do calendário pode ser qualquer um dos dois. Isso **superestima** a ocupação real. O viés é consistente entre perfis (não distorce o ranking), mas os níveis absolutos de receita e yield devem ser lidos como otimistas.

## Cobertura da amostra: 22,6% do mercado
A análise de receita vive nos **1.005 imóveis com dado de Price_AV — 22,6% dos 4.441 anúncios**. Essa fatia é provavelmente enviesada para imóveis **ativos e profissionais**. As conclusões valem para esse universo, não necessariamente para os 77% restantes, que podem ter perfil de operação diferente.

## Só alta temporada
O calendário cobre **105 noites (jan–abr/2025)** — pico mais o início do ombro. Não há dado de maio a dezembro. A receita anual depende do parâmetro de anualização `s`; o **ranking é invariante** a `s`, mas os valores absolutos de yield mudam com a suposição de sazonalidade.

## Viés de captura não corrigido
Como o calendário foi fotografado em janeiro, noites de fev–abr ainda abertas viriam a ser reservadas depois. Medimos esse *pickup* (~10–15% de receita subestimada) mas **não** aplicamos a correção. Isso torna receita e yield **conservadores** — especialmente para os perfis mais dependentes do ombro (a orla), o que, se algo, reforça a recomendação.

## Yield é bruto, não líquido
O yield não desconta **gestão (~20–25%), condomínio nem IPTU** — dados de custo operacional que faltam ou vêm com ~30% de nulos no VivaReal. O líquido, que é o que a Seazone de fato otimiza, seria menor e possivelmente comprimiria as diferenças entre perfis.

## Cruzamento por bairro, não por imóvel
Sem coordenadas no VivaReal, o preço de compra é a **mediana do bairro × tipologia**, não do imóvel específico. Não há precisão intra-bairro: um 2 quartos na quadra da praia e um a 1 km dela entram na mesma mediana.

## Preço de compra é o pedido, não o transacionado
O `sale_price` do VivaReal é **preço de anúncio**, não de fechamento. O preço real tende a fechar 5–15% abaixo, o que elevaria **todos** os yields uniformemente — sem mudar o ranking.

## Amostra fina em duas células
Dois números centrais vêm de amostras modestas: o **compacto no Centro tem n=22** no VivaReal (mediana robusta, mas pequena) e o **3q do Centro tem n=45** no Airbnb — foi justamente esse n que derrubou a significância estatística do achado de Simpson (Mann-Whitney p=0,27). Por isso a vantagem do Centro no 3q é tratada como direcional, não conclusiva.
