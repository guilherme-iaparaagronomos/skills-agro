# Fontes, datas-marco e limites

O dossiê não cria dado: reúne o que cada fonte entrega para o perímetro. Esta
página diz o que é cada fonte e até onde ela vai.

O dossiê sai do perímetro do imóvel (um arquivo ou uma fazenda salva) e não
traz o Cadastro Ambiental Rural: ele não sai pelo número do CAR.

## Uso e cobertura do solo (MapBiomas)

- **O que é**: mapas anuais de uso e cobertura do solo do Brasil, com pixel de
  30 m, de 1985 ao último ano publicado.
- **O que o dossiê mostra**: as classes do último mapa; as classes nos anos
  das datas-marco; a situação de cada pixel (vegetação nativa, uso que já
  existia em 2008, aberto em cada período); e o ano em que cada área em uso
  deixou de ser vegetação nativa.
- **Limites**:
  - é classificação de imagem, com erro: mancha de poucos pixels pode não
    existir no terreno, e a borda do imóvel mistura o que está fora;
  - cada mapa é do ano inteiro, não do dia do marco;
  - não é a base oficial do crédito rural (essa é o PRODES) nem substitui o CAR.

## Cobertura do solo recente (Dynamic World)

- **O que é**: classificação automática de cada imagem Sentinel-2, com pixel
  de 10 m, em 9 classes genéricas, com a probabilidade de cada classe.
- **O que o dossiê mostra**: a classe mais provável de cada pixel na média das
  imagens dos últimos 12 meses, a área de cada classe, a probabilidade média
  e a segunda classe mais provável.
- **Limites**:
  - é a leitura de um modelo, não um fato do imóvel;
  - "Lavoura" não diz qual cultura e "Gramíneas" junta pasto e campo nativo;
  - não separa vegetação nativa de plantada e não mede desmatamento;
  - probabilidade baixa indica com o que a classe se confunde, não erro.
- **Para que serve ao lado do mapeamento anual**: o mapeamento anual dá a
  história e as datas-marco, com pixel de 30 m e um mapa por ano; a cobertura
  recente dá o retrato dos últimos meses, com pixel de 10 m.

## Supressão de vegetação nativa (PRODES e DETER, INPE)

- **PRODES**: mapeamento anual, consolidado, da supressão de vegetação nativa,
  por bioma, de 2008 em diante. O ano é o da temporada de imagens. Na Mata
  Atlântica, na Caatinga e no Pampa as imagens se espalham pelo ano civil.
- **DETER**: alertas rápidos, não consolidados, na Amazônia, no Cerrado e no
  Pantanal. Um alerta anterior à última imagem do PRODES pode já estar nele.
- **Mínimo da nota do MMA**: o tamanho de polígono, medido inteiro, a partir
  do qual a nota técnica usada no crédito rural considera a supressão: mais de
  6,25 ha na Amazônia; mais de 5 ha no Cerrado e no Pantanal; mais de 2 ha na
  Mata Atlântica, na Caatinga e no Pampa. O dossiê mostra todos os polígonos e
  de que lado do mínimo cada um fica; não tira conclusão disso.
- **Licença**: CC BY-SA 4.0. Cite como a ferramenta manda.

## Relevo (modelo digital de terreno de 30 m)

- **O que é**: modelo do terreno, sem a vegetação, com pixel de 30 m.
- **O que o dossiê mostra**: altitude, desnível, declive, as classes de relevo
  da Embrapa e as faixas de declive usuais para mecanização.
- **Limites**: não vê terraço, curva de nível nem obra recente; não substitui
  levantamento topográfico. As faixas de mecanização são referência técnica
  usual, não regra.

## Unidades de conservação, terras indígenas, termos de embargo e florestas públicas

- **O que é**: bases públicas cruzadas com o perímetro. Unidades de
  conservação: Cadastro Nacional de Unidades de Conservação (CNUC), do
  Ministério do Meio Ambiente. Terras indígenas: FUNAI. Termos de embargo:
  IBAMA e ICMBio. Florestas públicas: Cadastro Nacional de Florestas Públicas,
  do Serviço Florestal Brasileiro, com as destinadas (Tipo A), mostradas ao
  lado da base de cada órgão, e as não destinadas (Tipo B).
- **Divergência entre as fontes**: onde a base do órgão e o cadastro de
  florestas públicas registram áreas diferentes, o dossiê mostra os hectares
  de cada uma e a diferença, como fato, cada fonte com a sua data. Não diz qual
  das duas está certa.
- **O que o dossiê mostra**: o que sobrepõe o perímetro (quantos, hectares e
  % da área) e o que fica perto (até 10 km para unidade de conservação e terra
  indígena; até 1 km para termo de embargo), com a data de cada base.
- **Termos de embargo**: aparecem pelo número, sem nome e sem documento de
  pessoa. Há termo com contorno e termo marcado só por um ponto (o órgão
  registrou a coordenada, não o contorno). A base do IBAMA tem termos sem
  localização, que não entram no cruzamento.
- **Limites**: é a leitura das bases na data de cada uma; não equivale a
  certidão e não substitui a consulta ao órgão. Ficam de fora territórios
  quilombolas, assentamentos, embargos de órgãos estaduais e a zona de
  amortecimento de cada unidade. Estar dentro de unidade de uso
  sustentável não diz, por si, o que é permitido: as regras são de cada unidade.

## Solo: textura e carbono (SoilGrids)

- **O que é**: SoilGrids 2.0, mapa mundial de solos do ISRIC (World Soil
  Information), feito por modelo, com pixel de 250 m. Licença CC BY 4.0.
- **O que o dossiê mostra**: argila, areia, silte, classe textural (grupamento
  da Embrapa) e carbono orgânico por profundidade; o estoque de carbono de
  0–30 cm; a variação entre os pixels do perímetro e a faixa de 90% que o
  próprio modelo informa.
- **Limites**: são valores modelados, não medições. O ISRIC informa que o
  mapa não foi feito para a escala de fazenda, e os valores tendem ao meio da
  faixa (solo muito arenoso ou muito argiloso costuma sair como médio). Não
  substitui análise de solo. O estoque de carbono não equivale a crédito de
  carbono. A matéria orgânica é o carbono × 1,724 (conversão convencional).

## Imagem de satélite (Sentinel-2 e CBERS-4A)

- **Cor real, 10 m (Sentinel-2)**: o dossiê traz a cena mais recente sem
  nuvem, com a data e o percentual do perímetro livre de nuvem.
- **Alta resolução, 2 m (CBERS-4A, câmera WPM, INPE)**: a cena mais recente
  dos últimos 36 meses que cobre o perímetro inteiro com pouca nuvem. O
  satélite repete a área a cada 31 dias e muita passagem tem nuvem; quando
  nenhuma serve, o documento diz isso e lista as datas que existem.
- O GeoTIFF de cada imagem, para o QGIS, vem das ferramentas `imagem_satelite`
  e `imagem_cbers`, não do dossiê.

## As datas-marco

| Marco | De onde vem | Como aparece |
|---|---|---|
| 22/07/2008 | Código Florestal (Lei 12.651/2012): data de referência da área rural consolidada | mapa de 2008 |
| 31/07/2019 | corte usado nas regras do crédito rural para supressão de vegetação nativa | mapa de 2019; PRODES 2020 em diante |
| 31/12/2020 | regulamento europeu de produtos livres de desmatamento (EUDR) | mapa de 2020 |

O dossiê informa a área em cada lado de cada data. O que isso significa para
o imóvel depende de análise que não é feita aqui.

## Como citar

Use o texto de fonte que cada ferramenta devolve, sem trocar palavra. Sobre o
processamento, a única frase é: "processado pelas ferramentas da comunidade
agrônomo10X (OagronomIA)".
