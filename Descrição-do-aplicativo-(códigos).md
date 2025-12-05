# 1.Telas


## Main

<img width="519" height="580" alt="image" src="https://github.com/user-attachments/assets/a22c0b86-6348-4bbd-8f28-8d8c8889e4b4" /> <br>

- O código escrito no script Main inicia um aplicativo Flutter exibindo a tela telaInicio como página inicial. <br>

## 1.1.Tela de Personagens (telaPerson)

<img width="806" height="693" alt="image" src="https://github.com/user-attachments/assets/534e901c-6dfb-4b81-bd74-c93dcab90c29" />
<img width="825" height="788" alt="image" src="https://github.com/user-attachments/assets/e803799b-26bf-43f5-99cc-7a4af27e9cdd" />
<img width="840" height="833" alt="image" src="https://github.com/user-attachments/assets/49666c20-27ce-4ce0-b086-334220336615" />
<br>

- A telaPerson contém as classes Personagenspage e _PersonagenspageState, sendo a classe Personagenspage uma auxiliar de carregamento para a classe _PersonagenspageState. A classe _PersonagenspageState traz as informações contidas na API e as carrega como forma de lista de Agentes. Além disso, na classe também está presente a construção visual dessa lista, contendo informações sobre nome e foto dos Agentes listados individualmente. <br>

## 1.2.Tela de Início (telaInicio)

<img width="1164" height="869" alt="image" src="https://github.com/user-attachments/assets/b1babc59-7936-477d-9225-5d7b4dea31f4" />
<img width="1227" height="831" alt="image" src="https://github.com/user-attachments/assets/059a6723-cd83-4ae6-accb-c7405cb9cc00" />
<br>

- A telaInicio contém como sua principal classe a Homepage, classe criada para ajustar informações apresentadas na tela inicial do aplicativo denominado "vavaAPI", inspirada na valorantAPI. A classe carrega informações sobre a cor do background da tela, textos de boas vindas escritos, textos auxiliares e um botão para avançar para a próxima tela do aplicativo (telaPerson ou tela de personagens). <br>

## 1.3.Tela de Agente (telaAgente)

<img width="1227" height="831" alt="image" src="https://github.com/user-attachments/assets/2f91dd65-f1c9-4688-854a-24026d9540c4" />
<img width="846" height="837" alt="image" src="https://github.com/user-attachments/assets/bfa8ab32-dcfa-420d-be4e-3ff5590b67d2" />
<img width="865" height="829" alt="image" src="https://github.com/user-attachments/assets/02f81d0c-d0d5-47d3-b209-0367e90a38a4" />
<img width="730" height="831" alt="image" src="https://github.com/user-attachments/assets/f929b0ed-be4e-4676-9a11-51b8b5383481" />
<img width="920" height="834" alt="image" src="https://github.com/user-attachments/assets/78edd93c-4831-4f23-9624-3eb0aa54cdb4" />
<br>

- A telaAgente contém as classes Agentepage e _AgentspageState, sendo a classe Agentepage uma auxiliar de carregamento para a classe _AgentspageState. A classe _AgentspageState traz as informações contidas na API e as carrega como uma página individual do personagem (Agente) escolhido. Além disso, na classe também está presente a construção visual dessa página, contendo informações como: nome, foto do Agente, nome dado pelos desenvolvedores, breve descrição sobre a classe que o Agente pertence dentro do jogo e suas funções e descrição de habilidades usáveis durante a gameplay (com a imagem de cada habilidade ao lado). <br>

# 2.Classes

## 2.1.API (classe que contém a API)

<img width="1007" height="787" alt="image" src="https://github.com/user-attachments/assets/9ee3d97b-226b-448e-a48b-8d457d296697" /><br>

- A classe Api puxa as informações da valorantAPI via comando "get", utilizando a url (https) como orientação e também utilizando o arquivo Json para leitura de lista, assim, mesclando as informações e usando o Id do Agente para automatização do encontro de informações para a exibição em tela. <br>

# 3.JsonAgente (contém o arquivo Json dos Agentes)

<img width="754" height="889" alt="image" src="https://github.com/user-attachments/assets/42de0732-e45a-4dee-aaee-8e05b291f984" />
<img width="849" height="880" alt="image" src="https://github.com/user-attachments/assets/cad4a835-8a82-40b6-acf9-674044fc1fba" />
<img width="813" height="682" alt="image" src="https://github.com/user-attachments/assets/6f1e16f4-2370-466c-880b-3e7f66c1fa08" />
<img width="759" height="738" alt="image" src="https://github.com/user-attachments/assets/1702854a-d2cc-41e9-82bb-0e44a2d404b4" />
<img width="776" height="812" alt="image" src="https://github.com/user-attachments/assets/ad289974-7db5-47b6-b4af-a76a51ba629d" />
<img width="908" height="624" alt="image" src="https://github.com/user-attachments/assets/192bc757-6cf3-4b48-93c4-c461c290353a" />
<br>

- No arquivo Json estão presentes em forma de classes (Agente, Role, Abilities) e strings as informações contidas na API que poderão ser mostradas no aplicativo, sendo um meio de facilitação de leitura. As classes são meios de controle e organização das informações, sendo a classe Agente para informações dos agentes de modo individual; Role para assets, display e descrições; Abilities para as habilidades (com informações e informações) de cada agente. <br>

# 4.Vídeo do aplicativo funcionando


https://github.com/user-attachments/assets/e0055b06-5e71-4bdb-9ba4-2a9ee92b99c4

