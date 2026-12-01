# Sumário executivo

**Task 2 — Produção de dados de qualidade de calçadas**

- **Instituições**
  - IPPUC — Instituto de Pesquisa e Planejamento Urbano de Curitiba
  - UTFPR — Universidade Tecnológica Federal do Paraná
- **Período de execução** — 08/2026 a 12/2026
- **Coordenação** — Pietro Walt
- **Versão e data** — 01, de 30/11/2026

## 1. Contexto

Atualmente Curitiba não dispõe de uma base de dados estruturada e abrangente sobre o estado de conservação de suas calçadas, limitando as possibilidades de análise territorial e de priorização de intervenções. Essa situação se dá por dados dispersos, custo de tempo e de esforço operacional para vistorias presenciais e pela falta de critérios comparáveis de conservação. Com isso, a priorização de obras de reparo e manutenção fica menos objetiva, e calçadas inadequadas podem levar a problemas sociais associados a acidentes e falta de acessibilidade.

Nesse contexto, foi proposto desenvolver uma metodologia automatizada para produzir dados georreferenciados sobre a qualidade das calçadas por meio de imagens, reduzindo a dependência de levantamentos presenciais.

A equipe considerou inicialmente o uso de ortofotos, cuja qualidade era insuficiente para determinar o estado de conservação das calçadas. O IPPUC autorizou o uso de imagens do Street View após uma análise detalhada das Diretrizes de Uso do Google Earth e do Google Maps.

O objetivo inicial incluía classificar as calçadas quanto à qualidade e à tipologia. A equipe e o coordenador do projeto no IPPUC decidiram priorizar apenas a classificação da qualidade, considerando os prazos definidos e a necessidade de obter bons resultados.

## 2. Impacto do projeto

### 2.1 O que já foi demonstrado

- **Coleta automatizada e georreferenciada.** O sistema divide as calçadas da camada oficial do IPPUC em trechos de cerca de 50 metros. Para cada trecho, escolhe a melhor imagem do Street View, recorta a área da calçada e descarta as imagens obstruídas. Cada foto fica ligada às suas coordenadas. Uma rua de cerca de 50 trechos é processada em torno de 20 minutos num computador comum, sem ida a campo.
- **Triagem entre calçadas transitáveis e críticas.** O modelo acertou 85% dos casos em imagens que nunca tinha visto.

### 2.2 Impactos potenciais, que dependem de validação e implantação

- **Priorização de manutenção.** Um mapa de trechos críticos permitiria direcionar vistorias e obras com critério objetivo e comparável entre bairros.
- **Redução de custo operacional.** As equipes de campo poderiam limitar as visitas aos trechos apontados como críticos ou duvidosos.
- **Acessibilidade e segurança.** A correção priorizada de trechos críticos reduz o risco de quedas, especialmente para idosos, pessoas com deficiência ou com mobilidade reduzida.
- **Planejamento.** Os dados podem ser cruzados com outras bases do IPPUC, como fluxo de pedestres, escolas e unidades de saúde, para identificar onde a má conservação tem maior impacto.

### 2.3 Riscos a acompanhar

- As imagens do Street View podem estar desatualizadas em relação ao estado atual da calçada.
- O modelo ainda erra em cerca de 1 a cada 7 casos na triagem binária, o que exige revisão humana antes de qualquer decisão de obra.

## 3. Resultados obtidos

### 3.1 Pipeline de coleta de imagens

A partir do nome de qualquer via de Curitiba, a ferramenta gera automaticamente imagens recortadas da calçada, filtradas por inteligência artificial e georreferenciadas. Ela usa a camada de calçadas do IPPUC, os traçados do OpenStreetMap e o Google Street View.

### 3.2 Base de dados rotulada

A equipe reuniu 1.171 imagens de 10 vias de Curitiba e as classificou manualmente em cinco categorias.

- Adequada
- Parcialmente adequada
- Inadequada
- Sem calçada
- Não identificável

Essa base é a primeira referência local para treinar e avaliar modelos de qualidade de calçadas na cidade.

### 3.3 Modelos de classificação da qualidade

Os testes iniciais com o classificador público do projeto internacional Project Sidewalk mostraram baixa aderência ao padrão local. A concordância foi de 53,85% em uma amostra inicial, com muitos falsos positivos em calçadas adequadas. A equipe então utilizou o modelo visual base (DINOv2) congelado apenas para extrair características das imagens e treinou classificadores leves adaptados às categorias de Curitiba, comparando diferentes algoritmos e agrupamentos de classes.

O conjunto de teste tinha 115 imagens. O teste do modelo binário usou 103 imagens, excluindo as classificadas como “não identificáveis”.

| Classificação | Acerto | Uso indicado |
| --- | ---: | --- |
| 2 classes — transitável (adequada + parcial) × crítica (inadequada + sem calçada) | 85% | Triagem para priorizar intervenções (identifica 86% dos trechos críticos). |
| 3 classes — adequada × inadequada geral (parcial + inadequada + sem calçada) × não identificável | 76% | Separa casos claros e detecta apenas 33% dos casos sem visibilidade. |
| 5 classes originais | 63% | Desempenho insuficiente. Confunde boa parte das “parcialmente adequadas” e “não identificáveis” com “adequadas”. |

### 3.4 Adaptação do modelo à realidade de Curitiba

O segundo modelo público do Project Sidewalk, responsável por apontar tipos específicos de defeito, interpretava o petit-pavé como revestimento de pedra/tijolo e gerava alarmes falsos de irregularidade e rachadura mesmo em calçadas bem conservadas. A equipe removeu a categoria de pedra/tijolo (brick/cobblestone), manteve 11 tipos de defeito e reajustou as camadas finais com imagens locais. Em calçadas adequadas, a probabilidade média de alarme falso caiu para ambos os defeitos.

- **Irregular** — de 30% para 11%.
- **Rachadura** — de 13% para 5,5%.

O modelo preservou a detecção de defeitos reais e reforçou a detecção em situações severas. O índice médio para “piso muito quebrado” subiu de 7,3% para 12,6% em calçadas inadequadas e de 20,3% para 36,0% em trechos sem calçada. A detecção de grama permaneceu em 70,5% nos trechos sem calçada.

### 3.5 Pipeline de inferência em duas etapas

A equipe reuniu os modelos treinados em um módulo único de inferência automática, disponível em linha de comando e código Python. Os pesos estão hospedados publicamente e o módulo processa pastas inteiras em lote para exportar planilhas e relatórios visuais.

1. O classificador de qualidade avalia cada imagem e informa o grau de confiança da predição, permitindo encaminhar casos incertos para revisão humana. Por padrão, usa o modelo binário (transitável × crítica), com opção de usar o modelo de três classes, que inclui a categoria “não identificável”.
2. O detector adaptado aponta os defeitos predominantes, como rachadura, irregularidade, grama e piso muito quebrado, para explicar o diagnóstico dos trechos críticos.

O pipeline já foi validado em lote sobre o conjunto de teste. Falta integrá-lo à interface do Coletor de Calçadas para colorir o mapa automaticamente.

### 3.6 Código e documentação abertos

Scripts, notebooks com os experimentos, relatórios de métricas e instruções de execução (inclusive via Docker) estão no repositório Git do projeto.

#### Limitações

- O conjunto de teste é pequeno (115 imagens) e cobre apenas 10 vias. O desempenho em outras regiões ainda precisa ser confirmado.
- Não houve comparação com vistorias presenciais.
- A distinção entre níveis intermediários de conservação ainda não é confiável.

### 3.7 Interface do Coletor de Calçadas

Para que a metodologia possa ser usada por pessoas sem conhecimento de programação, a equipe desenvolveu o **Coletor de Calçadas**, um programa para Windows que reúne a coleta das imagens, a visualização em mapa e a avaliação das calçadas.

#### Como funciona

- **Instalação simples.** O programa é distribuído como um arquivo compactado. Basta descompactar e abrir, sem instalar nada. Todos os dados ficam no próprio computador, e só a coleta das imagens do Street View usa a internet.
- **Coleta de uma rua.** O usuário digita o nome da via, com tolerância a acentos e abreviações. O programa informa quantos trechos de cerca de 50 m ela tem e faz a coleta em três etapas, com barra de progresso.
  1. Busca das imagens no Street View.
  2. Download.
  3. Conferência por inteligência artificial, que descarta fotos sem calçada ou obstruídas.
- A coleta pode ser interrompida e retomada de onde parou.
- **Mapa de qualidade.** As ruas coletadas aparecem no mapa de Curitiba, coloridas conforme a avaliação, do verde (adequada) ao vermelho (sem calçada). De longe, cada rua mostra sua condição geral. Com zoom, aparece a variação ao longo da via.
- **Avaliação das imagens.** Ao clicar em um trecho, o usuário vê a foto da calçada e a classifica em uma das cinco categorias usadas no projeto. Há atalhos de teclado para agilizar o trabalho, e cada avaliação fica registrada com o nome de quem avaliou.
- **Galeria e acompanhamento.** A janela do programa mostra todas as fotos coletadas de cada rua, com coordenadas e data da imagem, além da situação de cada coleta (em andamento, concluída, cancelada ou com falha, com a causa em linguagem simples).
- **Exportação.** As avaliações podem ser exportadas em um arquivo pronto para a plataforma de rotulagem usada no treinamento dos modelos (Roboflow).

#### Por que isso é relevante

A interface transforma um conjunto de scripts em uma ferramenta que a equipe usou para construir a base de imagens rotuladas. Com ela, técnicos do IPPUC podem coletar e inspecionar novas ruas sem depender de quem desenvolveu o sistema. O projeto inclui um guia de uso em linguagem não técnica.

#### Limitações

- As cores do mapa refletem as **avaliações feitas por pessoas**. A aplicação da classificação automática ao mapa depende da integração dos modelos.
- Cada computador mantém seus próprios dados. Não há uma base compartilhada entre usuários, e a divisão de ruas é combinada fora do programa.
- O programa só roda em Windows e não tem assinatura digital, por isso o sistema exibe um aviso de segurança na primeira execução.

## 4. Futuro

### 4.1 Curto prazo

- **Validar em campo.** Comparar as classificações do modelo com vistorias presenciais em uma amostra de trechos, para medir a confiabilidade em condições reais.
- **Gerar a camada georreferenciada.** Aplicar o fluxo de duas etapas às vias já coletadas e produzir um mapa de qualidade utilizável pelo IPPUC.

### 4.2 Médio prazo

- **Integrar a classificação de tipologia (material da calçada).** O ajuste feito no projeto já reduziu os falsos alarmes causados pelo petit-pavé. Identificar o material de cada trecho permitiria calibrar a avaliação conforme o tipo de piso e diminuir os erros remanescentes. Essa informação também tem valor para o planejamento e fazia parte dos objetivos iniciais do projeto.
- **Ampliar a base de imagens rotuladas** para mais bairros e tipos de via, melhorando o desempenho e a capacidade de generalização dos modelos.
- **Integrar os dados aos sistemas de informação geográfica do IPPUC** e às bases dos órgãos responsáveis pela manutenção.

### 4.3 Longo prazo

- **Cobrir toda a cidade e atualizar periodicamente**, acompanhando a evolução das calçadas conforme novas imagens ficarem disponíveis.
- **Avaliar fontes de imagem complementares** e parcerias para operação contínua.

## 5. Informações e contato

- **Contato principal no IPPUC** — Pietro Walt (<pwalt@ippuc.org.br>).
- **Contato principal na UTFPR** — Ricardo Lüders (<ric.luders@gmail.com>).

### Equipe do projeto

- Carlos Eduardo Obristo (<carlosobristo@alunos.utfpr.edu.br>)
- Carolina Teixeira de Souza (<carolina.2022@alunos.utfpr.edu.br>)
- Felipe dos Reis Garcez (<felipegarcez@alunos.utfpr.edu.br>)
- Laura Knoll Garcia de Oliveira (<lauraknoll@alunos.utfpr.edu.br>)
- Mateus Lima Weigert (<mweigert@alunos.utfpr.edu.br>)
- Pedro Henrique Ruas Cruz Nogueira (<pedro.230603@alunos.utfpr.edu.br>)

### Materiais complementares

- [Repositório Git do projeto](https://github.com/Lauraknolll/APx-2026.2-Task2-Producao-de-dados-de-qualidade-e-tipologia-de-calcadas.git)
- [Modelos treinados](https://huggingface.co/caduobristo/calcadas-curitiba)
