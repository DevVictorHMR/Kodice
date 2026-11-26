# 01 · Visão geral do Kodice

## Propósito

Jogadores e mestres de RPG de mesa perdem tempo com fichas em papel, PDFs editáveis e planilhas
espalhadas. O Kodice reúne num só lugar, no celular, as fichas de personagem, as rolagens, as
anotações de sessão e as imagens de cada personagem, respeitando as regras de cada sistema de jogo.

## Princípios

1. **Celular e web.** Confortável numa tela de 360px, com uma mão, na mesa de jogo; e com layout
   próprio de navegador em telas largas (menu lateral, ficha em duas colunas).
2. **Sistemas são plugáveis.** O núcleo (conta, permissões, armazenamento) não conhece regras de
   nenhum sistema. Cada sistema é um módulo que declara sua ficha, seus cálculos e suas rolagens.
3. **A ficha calcula, o jogador decide.** Valores derivados (PV, Defesa, bônus de perícia) são
   calculados, mas o jogador sempre pode sobrescrever com um ajuste manual — mesas usam regras da casa.
4. **Funciona com internet ruim.** A ficha aberta deve continuar utilizável offline (PWA) e
   sincronizar depois.
5. **Sem texto protegido.** O app guarda os dados que o usuário digita e os valores mecânicos
   necessários para os cálculos. Não reproduz descrições de livros (ver "Questões de licença").

## Personas

| Persona | Quem é | O que mais importa |
|---|---|---|
| **Visitante** | Ainda não tem conta | Entender o app e se cadastrar rápido |
| **Jogador** | Usuário comum; cria e usa as próprias fichas | Ficha rápida de consultar, rolar dados com um toque |
| **Mestre** | Jogador que conduz a mesa; recebe fichas compartilhadas | Ver as fichas dos jogadores, anotações da campanha |
| **Administrador** | Mantém a plataforma | Gerenciar usuários, papéis e quais sistemas estão disponíveis |

> "Mestre" não é um papel global: é uma permissão (Leitor ou Editor) sobre fichas
> compartilhadas com ele.

## Escopo do MVP (primeira versão publicada)

- Cadastro, login, recuperação de senha e perfil.
- Papéis globais (Administrador, Usuário) e compartilhamento de fichas (Leitor, Editor).
- Gaveta de sistemas com **Ordem Paranormal RPG** ativo e os demais como "em breve".
- Dentro de Ordem Paranormal: Fichas, Rolagens, Anotações e Galeria.
- Instalável como PWA, com leitura offline da última versão das fichas.

### Fora do MVP (backlog futuro)

- Mesas/Campanhas (agrupar jogadores e fichas sob um mestre).
- Rolagens em tempo real compartilhadas com a mesa (WebSocket).
- Login social (Google/Discord).
- Novos sistemas: D&D 5e, O Chamado de Cthulhu 7e, Tormenta20 etc.
- Exportar/importar ficha em PDF/JSON.

## Glossário

| Termo | Significado |
|---|---|
| **Sistema** | Conjunto de regras de um RPG (Ordem Paranormal, D&D 5e…). No código: um *system module*. |
| **Gaveta** | Tela inicial que lista os sistemas disponíveis para o usuário entrar. |
| **Ficha** | Personagem de um usuário em um sistema. Guarda dados genéricos + dados do sistema. |
| **Teste** | Rolagem associada a uma regra (ex.: teste de Investigação na Ordem Paranormal). |
| **Rolagem livre** | Expressão de dados qualquer (ex.: `2d6+3`). |
| **Compartilhamento** | Permissão dada a outro usuário sobre uma ficha (Leitor ou Editor). |

### Termos de Ordem Paranormal usados no projeto

| Termo | Significado |
|---|---|
| **Atributos** | Agilidade, Força, Intelecto, Presença, Vigor (AGI, FOR, INT, PRE, VIG) |
| **NEX** | Nível de Exposição Paranormal, em porcentagem; funciona como o "nível" do personagem |
| **PV / PE / SAN** | Pontos de Vida, Pontos de Esforço, Sanidade |
| **Classe** | Combatente, Especialista, Ocultista |
| **Origem** | Passado do personagem; concede perícias treinadas e um poder |
| **Trilha** | Especialização da classe, escolhida a partir de certo NEX |
| **Perícias / grau de treinamento** | Destreinado, Treinado, Veterano, Expert |
| **Rituais / Elementos** | Magias paranormais ligadas a Sangue, Morte, Conhecimento, Energia ou Medo |
| **Patente / Prestígio** | Posição do agente na Ordem e pontos que definem o limite de itens |

## Premissa sobre a versão das regras

A modelagem inicial de Ordem Paranormal segue o **Livro de Regras** (com as regras opcionais de
*Sobrevivendo ao Horror* previstas como variantes). Todos os números de regra (PV por classe,
custo de atributos, bônus por grau) ficam em **dados de configuração do módulo do sistema**, não
espalhados pelo código — assim, se a mesa usar outra edição ou regras da casa, muda-se a
configuração. **Ainda a confirmar: qual edição e quais suplementos o app deve seguir.**

## Questões de licença

- Ordem Paranormal RPG, D&D e O Chamado de Cthulhu são marcas e obras de seus donos.
- O Kodice **não** deve embutir textos descritivos dos livros (descrição de rituais, poderes,
  origens). Guarda apenas nomes e valores mecânicos necessários para cálculo; descrições são
  digitadas pelo usuário ou vêm de conteúdo com licença aberta (ex.: SRD 5.1 de D&D, CC-BY-4.0).
- Não usar logotipos ou identidade visual oficiais dos sistemas.
- Antes de publicar, revisar as políticas de uso de fãs de cada editora.
