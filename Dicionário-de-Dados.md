# 1.Endpoints

### 1.1. /v1/agents

- Retorna todos os agentes e habilidades disponíveis na API. 

<br>

### 1.2. /v1/agents/{agentUuid}

- Retorna um agente em específico (o que será mais utilizado).

<br>

# 2.Parâmetros

## 2.1.language:
- Define a língua, é do tipo string, tem como seu padrão o inglês (en-US) e não é obrigatório.
### 2.1.1.As línguas disponíveis são:
- ar-AE / de-DE / en-US / es-ES / es-MX / fr-FR / id-ID / it-IT / ja-JP / ko-KR / pl-PL / pt-BR / ru-RU / th-TH / tr-TR / vi-VN / zh-CN / zh-TW

<br>

## 2.2.isPlayableCharacter: 
- Filtra personagens controláveis, é do tipo boolean, não tem padrão e não é obrigatório.

<br>

# 3.Dados retornados
### O object e o data object não tem nada indicando seu funcionamento.

- _object {2}_ <br>
- status int32 - Verifica se funciona ou não. <br>
- _data object[] {25}_ <br>
- uuid (string) - Identificador do agente. <br>
- displayName (string) (localized) - Nome do agente. <br>
- description (string) (localized) - Descrição do agente. <br>
- developerName (string) - Nome de desenvolvedor. <br>
- releaseDate (dateTime) - Quando o personagem foi lançado. <br>
- characterTags (string[]) (localized) <br>
- displayIcon (string) - Imagem de ícone do agente. <br>
- displayIconSmall (string) - Imagem de ícone do agente. <br>
- bustPortrait (string) - Imagem de corpo completo do agente. <br>
- fullPortrait (string) - Imagem de corpo completo do agente. <br>
- fullPortraitV2 (string) - Imagem de corpo completo do agente. <br>
- killfeedPortrait (string) - Só a cabeça do agente. <br>
- minimapPortrait (string) - Só a cabeça do agente. <br>
- homeScreenPromoTileImage (string) <br>
- background (string) - Arte com o nome do agente escrito várias vezes. <br>
- backgroundGradientColors (string[]) - Retorna 4 códigos RGB. <br>
- assetPath (string) - Caminho do gerenciador de arquivos para achar o agente no jogo. <br>
- isFullPortraitRightFacing (boolean) - Verifica se o agente está para a direita na imagem de corpo todo. <br>
- isPlayableCharacter (boolean) - Verifica se o agente é controlável. <br>
- isAvailableForTest (boolean) - Verifica se o agente está disponível para teste. <br>
- isBaseContent (boolean) - Verifica se o agente vem liberado no inicio do jogo. <br>
- role (object {5}) - Mostra de qual classe o agente é. <br>
- uuid (string) - ID da classe. <br>
- displayName (string) (localized) - Nome da classe. <br>
- description (string) (localized) - Descrição da classe. <br>
- displayIcon (string) - Ícone da classe. <br>
- assetPath (string) - Caminho para achar a classe dentro dos arquivos do jogo. <br>

### Todos esses estão nulos (até abilities):
- _recruitmentData (object {7})_ <br>
- _counterId (string)_ <br>
- _milestoneId (string)_ <br>
- _milestoneThreshold (int32)_ <br>
- _useLevelVpCostOverride (boolean)_ <br>
- _levelVpCostOverride (int32)_ <br>
- _startDate (dateTime)_ <br>
- _endDate (dateTime)_ <br>

### A partir de abilities:

- abilities (object[] {4}) - Retorna as habilidades do agente. <br>
- slot (string) - Qual slot de habilidade está selecionado. <br>
- displayName (string) (localized) - Nome da habilidade. <br>
- description (string) (localized) - Descrição da habilidade. <br>
- displayIcon (string) - Ícone da habilidade. <br>

### Todos a partir de voiceLine estão nulos: 

- _voiceLine (object {3})_ <br>
- _minDuration (single)_ <br>
- _maxDuration (single)_ <br>
- _mediaList (object[] {3})_ <br>
- _id (int32)_ <br>
- _wwise (string)_ <br>
- _wave (string)_ <br>

