# Swift Scheme

**Versão 1.0** - **Licença:** Fab Standard License (consulte `LICENSE.txt`)

> **Salve os nós que você reconstrói toda hora.** O Swift Scheme captura qualquer seleção de grafo como um scheme reutilizável e versionável, mostra uma pré-visualização antes de inserir e devolve os nós com um clique ou um arrasto.

Swift Scheme é um plugin **exclusivo do editor** para **Unreal Engine 5.6, 5.7 e 5.8** no Windows. Ele armazena seleções de nós como payloads T3D com metadados e uma pré-visualização vetorial, e os insere em grafos Blueprint pelo próprio caminho de importação do engine.

- Tipo de plugin: Editor
- Fase de carregamento: `Default`
- Módulo: `SwiftScheme`
- UI: hub Swift Suite (`SortOrder = 7`) + `Window > Swift Scheme` + `Window > Graph Editor > Swift Scheme Palette` + menus de contexto de nó/pin + menu de ações do Blueprint
- Dados: `Saved/SwiftScheme/Library/` (pessoal) e uma pasta de time configurável com containers `.swiftscheme`

---

## Requisitos

- Unreal Engine **5.6**, **5.7** ou **5.8** (editor do Windows).
- Exclusivo do editor: nada é cozido em builds shipping.
- Controle de versão é opcional e não é necessário nos Lotes 1-3.

## Instalação

### Pela Fab

1. Obtenha o Swift Scheme na Fab e adicione à sua biblioteca.
2. Instale para a sua versão do engine, ou adicione ao projeto pelo plugin da Fab dentro do editor.
3. Abra o projeto e habilite **Swift Scheme** em **Edit > Plugins**.
4. Reinicie o editor.

### Do código-fonte

1. Copie a pasta `SwiftScheme` para `<SeuProjeto>/Plugins/`.
2. Habilite **Swift Scheme** em **Edit > Plugins** e reinicie o editor.
3. Compile o target do editor se for solicitado.

## Abrindo o Swift Scheme

- **Window > Swift Scheme** abre a biblioteca completa.
- **Window > Graph Editor > Swift Scheme Palette** abre a paleta compacta de busca e arrasto.
- Clique com o botão direito em um nó ou pin e abra **Swift Scheme**.
- Em um grafo Blueprint, abra **Actions for this Blueprint** para encontrar uma entrada por scheme salvo em **Swift Scheme**.

## Início rápido

1. Selecione os nós que deseja reutilizar em um grafo Blueprint.
2. Clique com o botão direito > **Swift Scheme > Save Selected Nodes as Scheme...**.
3. Informe nome, descrição, tags e autor; escolha **Personal** ou **Team**.
4. Insira o scheme de uma destas formas:
   - Selecione na biblioteca e clique em **Insert into Active Blueprint**.
   - Clique com o botão direito em um nó ou pin > **Swift Scheme > Insert Scheme**.
   - Arraste uma linha da biblioteca ou da paleta para o grafo.
   - Escolha em **Actions for this Blueprint > Swift Scheme**.
5. Para alterar metadados, selecione o scheme e clique em **Edit...**. O ID e o payload permanecem os mesmos.
6. Para reescrever um scheme existente, selecione os novos nós e use **Swift Scheme > Replace Existing Scheme...**. Nome, descrição, tags e autor são preservados.

## A aba da biblioteca

A aba usa layout 70/30: lista de schemes à esquerda, pré-visualização e metadados à direita.

- **KPIs:** total de entradas, entradas de time, variáveis e data da última captura.
- **Filtros:** pessoal/time, tipo de grafo e apenas-com-variáveis.
- **Busca:** nome, descrição, tags e asset de origem.
- **Ações:** capturar, inserir, importar, exportar, atualizar, editar e excluir.
- **Pré-visualização:** nós, comentários, pins, fios, títulos e cores desenhados com os brushes de grafo da Unreal.

Containers de time são somente leitura na UI até o Lote 4. Preflight de Source Control e publicação de time estão planejados para esse lote.

## A paleta

**Window > Graph Editor > Swift Scheme Palette** abre uma lista pequena com uma caixa de busca e nada mais. A ideia é deixá-la dockada ao lado de um grafo:

- Digite para filtrar por nome, descrição, tags ou asset de origem.
- Arraste qualquer linha para um painel de grafo aberto para inserir na posição do drop.
- O tooltip da linha mostra a descrição completa e o tipo de grafo.
- A lista atualiza automaticamente após salvar, importar, editar ou excluir.

Um cartão flutuante acompanha o mouse durante o arrasto e mostra o nome e o tipo do scheme.

## Comportamento da inserção

Inserir é mais do que colar texto:

- O preflight bloqueia PIE, grafos somente leitura, payloads inválidos e schemas incompatíveis antes de qualquer mutação.
- Variáveis são sintetizadas antes do import T3D.
- Nós importados recebem GUIDs únicos.
- Eventos duplicados são removidos; um evento existente habilitado é mantido.
- Pins de borda são auto-conectados apenas quando a correspondência é inequívoca e a entrada de destino está livre.
- A operação inteira é uma única transação de undo.
- Apenas grafos Blueprint suportam inserção direta. Grafos Material, Animation, Niagara, Sound Cue, Behavior Tree, PCG e (5.8+) State Tree usam **Copy T3D Payload** mais o comando de colar do editor.

## Armazenamento e containers

Um scheme pessoal é uma pasta em `Saved/SwiftScheme/Library/<guid>/` com:

- `entry.json` - metadados, variáveis, checksum e resumo.
- `payload.t3d` - o texto do grafo capturado.
- `preview.json` - retângulos dos nós, títulos, cores, pins e fios.

Um scheme de time é um ZIP `.swiftscheme` com exatamente esses três arquivos na raiz. Containers rejeitam caminhos de traversal, entradas duplicadas, mais de três entradas e arquivos acima de 8 MB.

A pasta de time é configurada em **Project Settings > Plugins > Swift Scheme**. Pode ser relativa ao projeto ou absoluta.

## Pré-visualização

A pré-visualização é **esquemática**, não uma renderização viva do grafo. Ela é construída uma vez na captura e pintada sem acesso a UObjects:

- Corpo dos nós, title spill, gloss e sockets de pin usam os brushes de grafo da própria Unreal.
- As fontes escalam com o zoom da pré-visualização.
- Fios têm um traço escuro de fundo e um núcleo colorido.
- Comentários, títulos e uma grade sutil de grafo fazem parte do desenho.

Tamanhos de nós e linhas de pin são aproximados quando o engine ainda não os mediu.

## Limites

- O right-click no canvas vazio não pode ser estendido pelo engine. Use o menu de ações do Blueprint, os menus de nó/pin, a aba da biblioteca, a paleta ou o drag-and-drop.
- Inserção direta é somente para Blueprint. Outros tipos de grafo usam o caminho de clipboard descrito acima.
- Preflight de Source Control e publicação de time ainda não estão ligados (Lote 4).
- O orçamento de pintura da pré-visualização é um alvo de validação manual, não um gate de CI.

## Engines suportadas e empacotamento

- Builds de código e `RunUAT BuildPlugin -StrictIncludes -Rocket` passam na UE **5.5**, **5.6**, **5.7** e **5.8**.
- Pacotes Fab são gerados para as três últimas: **5.6**, **5.7** e **5.8**, cada um com seu próprio `EngineVersion`.
- Cada ZIP contém `Source/`, `Config/FilterPlugin.ini`, `Resources/`, `Docs/`, `README.md`, `CHANGELOG.md`, `LICENSE.txt` e `SwiftScheme.uplugin`.
- Nenhuma pasta `Binaries`, `Intermediate` ou `Saved` é enviada.

| Engine | Fab source package |
| --- | --- |
| 5.6 | `SwiftScheme_1.0.0_UE5.6_Fab.zip` |
| 5.7 | `SwiftScheme_1.0.0_UE5.7_Fab.zip` |
| 5.8 | `SwiftScheme_1.0.0_UE5.8_Fab.zip` |

## Suporte

- Documentação e issues: [github.com/breno-777/swift-ue5-docs](https://github.com/breno-777/swift-ue5-docs)
- Página do vendedor na Fab: [fab.com/sellers/Breno Amarante](https://www.fab.com/sellers/Breno%20Amarante)
- Publicador: [amarante.dev](https://www.amarante.dev/)
