# Swift Clean

**Versão 1.0** · **Licença:** Fab Standard License (veja `LICENSE.txt`)

> **Antes da sua primeira limpeza:** faça backup do projeto ou garanta que ele
> esteja sob controle de versão. "Safe to clean" é uma sugestão baseada no Asset
> Registry, não uma garantia: o Swift Clean não consegue ver assets carregados
> dinamicamente em tempo de execução. A Lixeira de 30 dias é uma segunda rede de
> segurança, não um backup.

O Swift Clean é um plugin **exclusivo do editor** para Unreal Engine 5.5, 5.7 e
5.8. Ele encontra assets não utilizados, move-os para uma lixeira recuperável de
30 dias, restaura-os com segurança, detecta duplicatas e audita caminhos longos e
redirectors ocultos.

- Tipo de plugin: Editor
- Fase de carregamento: `Default` (necessária para `-run=SwiftCleanAudit`)
- Módulo: `SwiftClean`
- UI: hub Swift Suite + subabas do Swift Clean (Cleanup, Trash, Duplicates, Audit)
- Dados: `Saved/SwiftCleanTrash/`, `Saved/SwiftCleanReports/`

---

## Requisitos

- Unreal Engine 5.5, 5.7 ou 5.8 (testado no editor do Windows; o 5.6 não foi
  testado).
- Editor do Windows (o plugin é exclusivo do editor).
- O controle de versão é opcional. Se estiver habilitado, o provedor ativo do
  engine é usado: SVN, Perforce ou Git.

## Instalação

### A partir da Fab

1. Obtenha o Swift Clean na Fab e adicione-o à sua biblioteca.
2. Instale-o para Unreal Engine 5.5, 5.7 ou 5.8 pelo Epic Games Launcher, ou
   adicione-o ao seu projeto pelo plugin Fab dentro do editor.
3. Abra seu projeto e habilite o **Swift Clean** em **Edit > Plugins**.
4. Reinicie o editor.

### A partir do código-fonte

1. Copie a pasta `SwiftClean` para `<YourProject>/Plugins/`.
2. Habilite o **Swift Clean** em **Edit > Plugins** e reinicie o editor.
3. Compile o target do editor se o editor pedir para compilar o plugin.

## Início rápido (5 minutos)

1. Faça backup do projeto ou faça o commit antes da primeira limpeza.
2. Abra **Window > Swift Clean**.
3. Mantenha **Entire Content** marcado para uma primeira análise.
4. Clique em **Scan**. Use **Cancel** enquanto ele roda, ou feche a aba para
   cancelar.
5. Ordene por **Disk** e inspecione as maiores linhas. O painel da direita mostra
   a miniatura, o caminho, as datas e as referências diretas.
6. Selecione apenas um **grupo fechado** de assets claramente não utilizados. Se
   o ícone de aviso aparecer, passe o mouse sobre ele e leia o motivo antes de
   excluir.
7. Clique no botão da lixeira, confirme e verifique a aba **Trash**.
8. Nada é perdido imediatamente: os arquivos ficam 30 dias em
   `Saved/SwiftCleanTrash/`. Restaure pela aba Trash se necessário.
9. Revise o resultado no seu cliente de controle de versão e faça o commit.

Se você só quer auditar caminhos longos ou redirectors, vá direto para
**Audit Max Path** e clique em **Scan**.

## Como ler o resultado

- **Orphan** significa que o Asset Registry não encontrou nenhum referenciador
  ativo dentro do escopo selecionado. É uma sugestão, não uma ordem: um asset
  pode ser carregado dinamicamente a partir de uma string, de uma data table ou
  de um comando de console.
- **Build Reachability** responde a uma pergunta diferente: "este asset alcança
  um mapa que será cozido?" Use antes de empacotar para encontrar ilhas inteiras
  que se referenciam entre si mas nunca alcançam um mapa publicado.
- **Safe to clean** significa que nenhum referenciador do Asset Registry, nenhuma
  correspondência de nome em `Source/`/`Config/` e nenhum checkout de outro
  usuário foram encontrados no momento da varredura. É uma sugestão, não uma
  garantia.
- **Ref in C++/INI** significa que o nome do asset aparece em `Source/` ou em
  `Config/`; o Swift Clean o bloqueia porque renomeá-lo ou excluí-lo poderia
  quebrar o código.
- **Locked: user** significa que outra pessoa tem o arquivo em checkout no
  provedor de controle de versão ativo; aguarde essa pessoa.
- **Disk** é a soma do pacote e dos seus arquivos sidecar.
- **Warning** é um triângulo com o motivo exato pelo qual uma exclusão pode
  falhar hoje.

## O que a varredura não consegue ver

A varredura usa o grafo do Asset Registry mais uma busca por nome em `Source/` e
`Config/`. Ela não consegue ver:

- assets carregados dinamicamente por string, comando de console, data table ou
  chamadas a `LoadObject` em Blueprint/C++;
- assets registrados em tempo de execução pelo Asset Manager, por Game Features
  ou por um asset manager personalizado, quando a referência não está armazenada
  no Asset Registry;
- conteúdo em outros pontos de montagem de plugins, a menos que você adicione
  esse ponto de montagem às pastas da varredura (o escopo padrão é `/Game`);
- referências criadas por código que não contém o nome do asset.

A verificação em `Source/`/`Config/` é uma correspondência de nome/token com uma
passada por substring, não um grafo completo de referências de C++. Por isso, um
nome de asset comum pode ser reportado como usado mesmo quando não é, e uma
referência dinâmica pode passar despercebida.

Pacotes `__ExternalActors__` e `__ExternalObjects__` são sempre ignorados.

## Compatibilidade do projeto

- **World Partition / One File Per Actor:** pacotes externos de atores e objetos
  são ignorados; os pacotes do nível principal são varridos normalmente.
- **Level Instances:** as referências são visíveis pelos pacotes do nível
  proprietário, mas a instanciação em tempo de execução ainda pode ocultar
  referências dinâmicas. Revise o aviso antes de excluir.
- **Conteúdo de plugins:** só é varrido quando o ponto de montagem dele é
  adicionado ao escopo de pastas. O escopo padrão é `/Game`.
- **Projetos somente Blueprint:** suportados; o plugin é exclusivo do editor e
  não exige um módulo C++ de jogo.
- **Projetos sem `Source/`:** suportados; a verificação de nome em código/config
  simplesmente não tem arquivos-fonte para inspecionar.
- **Controle de versão:** o SVN é validado em profundidade; Perforce e Git usam a
  mesma API de provedores. Veja [Provedores de controle de versão](#provedores-de-controle-de-versao).

## Fluxos de trabalho comuns

| Objetivo | Passos |
|---|---|
| Limpar uma pasta após importar um pacote da Fab | Desmarque **Entire Content**, digite a pasta, use **Scan**, selecione o lixo e envie para a lixeira |
| Encontrar assets não usados que ainda referenciam uns aos outros | Habilite **Build Reachability** em Settings, use **Scan** |
| Preparar um pacote que falha no Windows | **Audit Max Path**, **Scan**, corrija caminhos com mais de 260 caracteres |
| Remover redirectors invisíveis | **Audit Max Path**, **Fix All** |
| Recuperar um asset excluído | **Trash**, selecione a linha, clique com o botão direito em **Restore** |
| Encontrar assets repetidos | **Duplicates**, **Scan**, **Consolidate** |
| Produzir um relatório de limpeza | Clique no **document icon**, escolha o caminho e anexe o `.md`/`.csv` |


## Abrindo o Swift Clean

Use uma destas opções:

- **Window > Swift Clean**
- O botão **Swift Clean** na barra de ferramentas **Assets** do Level Editor
- O submenu **Swift Clean** nos menus de contexto do Content Browser
- A aba avulsa continua encaixável como qualquer outra aba do editor.

### Hub do Swift Suite

A janela abre na barra **SWIFT SUITE**. Cada plugin oficial da família tem um
slot fixo:

| Ordem | Plugin | Função |
|---:|---|---|
| 1 | Swift Clean | Limpador de Projetos e Assets |
| 2 | Swift Pack | Otimizador de Assets e Cook |
| 3 | Swift Perf | Profiler de Cena e Lumen |
| 4 | Swift Data | Editor de DataAsset e Tabelas em Massa |
| 5 | Swift Lock | Overlay de Controle de Versão no Viewport |

> **Apenas o Swift Clean está incluído neste produto.** Swift Pack, Swift Perf,
> Swift Data e Swift Lock são espaços reservados para ferramentas futuras,
> vendidas separadamente. Eles estão desabilitados e bloqueados, e nada no Swift
> Clean depende deles.

As abas são fornecidas por implementações de `ISwiftSuiteTabFeature` registradas
via `IModularFeatures` (`"SwiftSuiteTab"`). Plugins instalados ficam habilitados e
selecionáveis; plugins ausentes continuam visíveis com um ícone de cadeado,
esmaecidos, e com um tooltip explicando o que o plugin faz. O hub é atualizado
quando um recurso é registrado ou cancelado. O conteúdo do Swift Clean começa
selecionado por padrão.

### Layout

A janela usa três linhas de largura total: **header**, **content** e **footer**.

1. **Header:** `SWIFT CLEAN` (a parte `CLEAN` é ciano), um divisor e o subtítulo
   `Safe Project Cleaner` à esquerda; **Export**, **Filters** e **Settings** à
   direita.
2. **Tabs:** **Cleanup**, **Duplicates**, **Audit Max Path**, **Trash**.
3. **Content:** duas colunas redimensionáveis.
   - **Left (70%)**: cartões de KPI, controles de varredura, filtros e tabelas de
     resultados.
   - **Right (30%)**: uma única área de rolagem vertical com a miniatura, o
     resumo e as seções expansíveis **Feature Group**, **Group Information**,
     **Group Packages** e **Dependencies**.
4. **Footer:** o resultado da varredura à esquerda e a duração da varredura à
   direita.

Arraste o divisor entre as colunas para alterar a proporção. A prévia escala com
o painel, e as malhas 3D são enquadradas pelo renderizador de miniaturas do
editor, então props pequenos continuam visíveis. Os botões de aba quebram para
uma nova linha quando a janela fica estreita.

### Atalhos do Content Browser

Clique com o botão direito em assets no Content Browser e abra o submenu
**Swift Clean**:

| Entrada | Ação |
|---|---|
| **Move to Safe Trash (30 days)** | Confirma e copia os assets selecionados para a lixeira antes de excluí-los |
| **Add to Team Whitelist** | Protege as pastas dos assets selecionados em `Config/DefaultSwiftClean.ini` |

Clique com o botão direito em pastas na árvore de pastas (ou em várias pastas) e
abra o submenu **Swift Clean**:

| Entrada | Ação |
|---|---|
| **Audit this Folder** | Abre o Swift Clean e inicia uma varredura naquela pasta |
| **Add to Team Whitelist** | Protege as pastas selecionadas para toda a equipe |

Essas entradas usam o mesmo pipeline de segurança da janela: mapas principais e
da whitelist ainda bloqueiam, e o controle de versão é respeitado.

### Cartões de KPI

O topo da coluna esquerda mostra quatro cartões ao vivo:

| Cartão | Significado |
|---|---|
| Recoverable Disk | Tamanho total em disco dos resultados de órfãos atuais, em `B`, `KB`, `MB` ou `GB` |
| Orphan Assets | Número de assets considerados não utilizados no momento |
| Trash Items | Número de entradas atualmente na lixeira de 30 dias |
| SVN / Redirectors | Estado do controle de versão (`SVN ON`/`SVN OFF`) e quantos redirectors a última auditoria encontrou |

Eles são atualizados após varreduras, movimentos, restaurações e auditorias de
caminhos.

### Painel de inspeção

A coluna direita (30% por padrão) rola como um todo e mostra o asset selecionado:

- uma miniatura que escala com o painel (`FAssetThumbnailPool`);
- caminho, classe, tipo amigável, tamanho em disco e data da última modificação;
- **Status**, **Risk** e **Confidence**;
- quatro seções expansíveis, recolhidas por padrão:
  - **Feature Group** — nome e ID do grupo;
  - **Group Information** — tamanho do grupo, membros e detalhamento por tipo;
  - **Group Packages** — os primeiros pacotes vinculados naquele grupo;
  - **Dependencies** — as listas diretas **Used by** e **Depends on**.

Para entradas da Lixeira, o mesmo painel mostra os metadados registrados, o status
`In Trash` e os pacotes registrados no momento da exclusão.

Isso evita sair da janela para identificar nomes como `MI_Wall_04_Inst`.

---

## Cleanup

### Executando uma varredura

1. Escolha **Entire Content** ou digite uma ou mais pastas, como
   `/Game/Props, /Game/Maps`.
2. Clique em **Scan**. O botão **Cancel** é habilitado enquanto a varredura roda;
   fechar a aba do Swift Clean também a cancela.
3. A varredura roda em segundo plano. A barra de progresso fica na parte inferior
   e é ocultada quando ociosa; o rodapé mostra o resultado e a duração da
   varredura.
4. Use a caixa de filtro (arredondada, no estilo de busca do editor) para buscar
   por nome de asset ou caminho de pacote.

Uma varredura coleta os assets em disco e avalia:

- referenciadores de pacote rígidos e flexíveis;
- estado de checkout no controle de versão;
- referências em código/config em `Source/` e `Config/`;
- mapas protegidos e Ignored Folders;
- tamanho em disco, incluindo `.uasset`/`.umap`, `.uexp`, `.ubulk` e `.uptnl`.

### Tabela de resultados

| Coluna | Significado |
|---|---|
| Preview | Ícone de tipo, tingido com a cor da categoria |
| Name | Nome do asset |
| Type | Tipo amigável: Static Mesh, Blueprint, Texture, Material, ... |
| Path | Caminho longo do pacote, por exemplo `/Game/Props/Crate` |
| Disk | Tamanho total do pacote + sidecars em disco (`B`, `KB`, `MB` ou `GB`) |
| Source Control | Selo preenchido: `Safe to clean`, `Ref in C++/INI` ou `Locked: user` |
| Warning | Ícone de triângulo com o motivo pelo qual a exclusão pode falhar, incluindo um caminho próximo ou acima de `MAX_PATH` |

As linhas usam as mesmas frações de coluna do cabeçalho, incluindo o espaço do
ícone de tipo, então o redimensionamento mantém nomes, tipos, caminhos e selos
alinhados.

As colunas são arrastáveis: segure o divisor entre dois cabeçalhos. Clique em um
cabeçalho para alternar a ordenação: crescente, decrescente e depois a ordem
original. A ordenação está disponível para **Name**, **Path**, **Disk** e
**Source Control**.

### Filtrando qualquer tabela

Toda tabela (Cleanup, Trash, Duplicates, Audit) tem uma caixa de busca no estilo
nativo. Digite palavras separadas por espaços para exigir todas elas; adicione
`-` para excluir:

```text
texture /game/props -anim
```

O ícone de funil na linha de navegação abre **Filters** com uma caixa de seleção
por tipo de asset (`Static Mesh`, `Texture`, `Blueprint`, `Material`, ...).
Desmarque um tipo para ocultá-lo de todas as tabelas; **Reset Filters** traz
todos os tipos de volta.

A busca verifica todos os campos visíveis: nome, caminho, classe, tipo amigável,
status do SVN, texto de aviso, tamanho e, em Audit, o texto de
redirector/comprimento. Isso permite filtrar por "todas as texturas em
/Game/Props que não estão bloqueadas" sem sair da tabela.

### Seleção múltipla

Toda linha de Cleanup começa com uma caixa de seleção, e o cabeçalho tem uma
caixa de seleção de três estados:

- **checked** — todas as linhas visíveis estão selecionadas;
- **dash** — algumas linhas visíveis estão selecionadas;
- **empty** — nenhuma linha visível está selecionada.

Clicar no cabeçalho seleciona ou limpa todas as linhas visíveis no momento (após
filtros e ordenação). A seleção múltipla com Ctrl/Shift na lista também funciona.

### Selos de status

- 🟢 **Safe to clean** — nenhuma referência ativa encontrada.
- 🟡 **Ref in C++/INI** — o nome foi encontrado em `Source/` ou em `Config/`.
- 🔴 **Locked: user** — outro usuário tem o arquivo em checkout no provedor ativo.

Os selos são retângulos preenchidos que usam a cor do status, com contraste
automático de texto preto/branco. A lista é uma `SListView` virtualizada; ela foi
projetada para projetos muito grandes.

### Modo Build Reachability

Habilite **Build Reachability (packaging maps)** em **Settings** (ícone de
engrenagem) para varrer a partir dos mapas configurados em **Project Settings >
Packaging** (`MapsToCook`, `DirectoriesToAlwaysCook`, `bCookAll`) mais os mapas
padrão.

Assets não alcançáveis a partir dessas raízes são reportados como órfãos mesmo
quando referenciam uns aos outros. Isso encontra ilhas isoladas, como um
Blueprint antigo que referencia um Material e quatro Textures mas nunca é usado
por nenhum mapa publicado.

### Limpeza de pastas vazias

Habilite **Remove empty folders after cleanup** em **Settings** (ícone de
engrenagem) para remover diretórios vazios em `Content/` após uma movimentação. A
limpeza respeita o controle de versão: um diretório versionado é excluído via
`FDelete`; diretórios vazios não versionados são removidos localmente.
`__ExternalActors__`, `__ExternalObjects__` e `.svn` são ignorados.

### Ícone de aviso

Um triângulo de aviso amarelo aparece quando o Swift Clean já sabe que a exclusão
pode ser bloqueada. Passe o mouse para ler o motivo. Exemplos:

- asset em checkout por outro usuário;
- nome do asset encontrado em `Source/` ou em `Config/`;
- referenciador UObject ativo encontrado, por exemplo `In use by NewMap`;
- uma tentativa de exclusão anterior falhou.

Para seleções pequenas (até 10 assets), selecionar um item executa uma checagem
de referenciadores ao vivo e atualiza o tooltip de aviso. Seleções grandes pulam
essa verificação extra para evitar travar o editor.

### Menu de contexto

Clique com o botão direito nos assets selecionados:

| Ação | Descrição |
|---|---|
| Move to Trash | Mesmo fluxo do botão da lixeira |
| Locate in Content Browser | Seleciona o asset no Content Browser |
| Open File Location | Abre a pasta do asset no Explorer |
| Edit | Abre os assets selecionados nos seus editores normais |
| Reference Viewer | Abre o grafo de referências da seleção |
| Size Map | Abre o Size Map da seleção |
| Audit Asset | Abre a janela Asset Audit da seleção |
| Copy File Path | Copia o caminho completo em disco |
| Copy Relative File Path | Copia o caminho a partir de `Content/` |
| Copy Asset Name | Copia o nome do asset |
| Always Ignore in Swift Clean | Adiciona a pasta à lista compartilhada de pastas ignoradas |

### Teclado

| Tecla | Ação |
|---|---|
| `Del` | Move os assets selecionados para a Lixeira, quando a lista de resultados tem foco |

O atalho é ignorado enquanto você digita na caixa de busca.

### Movendo assets para a Lixeira

1. Selecione um ou mais assets.
2. Clique no botão da lixeira no topo, pressione `Del` ou use o menu de contexto.
3. Confirme com **Yes**.

> **Efeitos colaterais no editor:** antes de iniciar o lote, o Swift Clean fecha
> as abas do editor dos assets selecionados, limpa o histórico de desfazer/refazer
> e executa uma coleta de lixo. Salve seu trabalho primeiro; a Lixeira é
> recuperável, mas o histórico de desfazer do editor não é preservado.

O rótulo da ação mostra o impacto antes de você confirmar, por exemplo
`12 item(s) (4.80 GB)`. Se todo asset se mover corretamente, nenhum segundo
diálogo aparece. Um resumo é mostrado apenas quando algo é bloqueado ou falha, e
ele lista cada pacote com o motivo exato (em checkout por um usuário, referenciado
fora da seleção, encontrado em `Source/` ou `Config/`, alterações não salvas,
arquivo ausente, espaço em disco insuficiente ou falha de cópia). O triângulo de
aviso na linha mostra o mesmo motivo.

Regras de segurança:

- Assets em checkout por outro usuário são bloqueados.
- Assets cujos nomes aparecem em `Source/` ou em `Config/` são bloqueados por
  padrão.
- Mapas principais de `GameMapsSettings` e Ignored Folders são protegidos.
- Assets referenciados por qualquer coisa fora do conjunto selecionado são
  bloqueados.
- Pacotes `__ExternalActors__` e `__ExternalObjects__` nunca são varridos.
- `ObjectTools::DeleteAssets` realiza a exclusão final, incluindo checagens de
  referência ao vivo e `FDelete` do controle de versão em arquivos versionados.

O Swift Clean copia os arquivos para a Lixeira **antes** de excluí-los. O
manifesto é gravado antes da exclusão e revertido se a exclusão falhar.

### Blindagem do lote

Antes de tocar nos arquivos em disco, o Swift Clean:

- fecha as abas do editor dos assets alvo (`CloseAllEditorsForAsset`);
- reinicia o buffer de desfazer/refazer (`ResetTransaction`);
- executa `CollectGarbage` para liberar handles obsoletos;
- bloqueia assets cujo pacote tenha alterações não salvas;
- verifica o espaço livre na unidade da Lixeira (tamanho total + margem de
  **500 MB**).

Um pacote é tratado como um grupo indivisível: `.uasset`/`.umap`, `.uexp`,
`.ubulk`, `.uptnl`, `.m.ubulk` e, para níveis, `<Map>_BuiltData`. Cada cópia tem o
tamanho verificado; um arquivo irmão ausente ou uma divergência de tamanho
excluem a cópia parcial daquele asset e abortam o restante do lote com uma
entrada clara no log.

Cada asset copiado é anexado ao `TrashJournal.wal` antes da exclusão. O manifesto
é gravado de forma atômica (`.tmp` e depois rename, mantendo o `.bak`) antes de os
objetos serem removidos. Se o editor iniciar com um journal pendente, as entradas
são reaplicadas ao manifesto, então um crash no meio do lote não perde o registro
dos assets já copiados.

A exclusão continua sendo uma **única** chamada a `ObjectTools::DeleteAssets`: ela
agrupa internamente o `FDelete` do controle de versão e a remoção do registry e
preserva a checagem de referenciadores em conjunto fechado. Dividir essa chamada
quebraria referências entre lotes, então o plugin copia e reporta o progresso um
asset por vez.

---

## Trash

Cada movimentação bem-sucedida cria uma entrada em:

```text
Saved/SwiftCleanTrash/TrashManifest.json
```

Os arquivos são copiados em:

```text
Saved/SwiftCleanTrash/<EntryId>/Game/...
```

### Colunas

| Coluna | Significado |
|---|---|
| Preview | Ícone de tipo, tingido com a cor da categoria do asset |
| Name | Nome do asset |
| Type | Tipo amigável do asset |
| Relative Path | Caminho em disco a partir de `Content/` |
| Deleted | Data e hora da exclusão |
| Days | Dias restantes antes de esta entrada expirar |
| Size | Tamanho total dos arquivos armazenados |

A caixa de busca da Lixeira filtra os mesmos campos (nome, caminho, tipo,
tamanho). Toda linha tem uma caixa de seleção, e a do cabeçalho seleciona todas as
entradas visíveis; a seleção múltipla com Ctrl/Shift também funciona. Selecionar
uma linha preenche o painel direito com o caminho original, a classe, o tamanho
armazenado, a data de exclusão, os dias restantes e os referenciadores/dependências
registrados no momento da exclusão. Clicar com o botão direito mostra **Restore**
(com um ícone de atualização) e **Delete Permanently** para cada entrada
selecionada.

### Retenção e armazenamento

- Cada entrada tem seu próprio prazo de **30 dias**. A retenção é fixa na 1.0 e
  não é configurável.
- Entradas expiradas são removidas na **inicialização do editor**; elas não são
  purgadas enquanto o editor continua aberto.
- A Lixeira fica em `Saved/SwiftCleanTrash/`, que é **local à máquina** e
  normalmente **não está sob controle de versão**. Excluir `Saved/` exclui a
  Lixeira.
- Não há limite de tamanho separado para a Lixeira. Antes de copiar, o Swift Clean
  verifica o espaço livre em disco e exige o tamanho do lote mais uma margem de
  **500 MB**.
- O manifesto é gravado de forma atômica por um arquivo temporário e mantém uma
  cópia `.bak`. Antes de purgar, o Swift Clean reaplica o `TrashJournal.wal`
  quando um lote anterior falhou; apenas entradas cujos arquivos da Lixeira ainda
  existem são restauradas no manifesto.

### Restauração

Clique com o botão direito em uma entrada e escolha **Restore**.

- Se existirem entradas vinculadas na Lixeira, o Swift Clean pergunta se deve
  restaurar apenas o item selecionado ou a cascata completa. O aviso de cascata é
  oferecido apenas para um único alvo; a seleção múltipla restaura exatamente as
  entradas selecionadas.
- A restauração em cascata segue dependências (a montante) e dependentes (a
  jusante).
- A restauração valida o destino e se recusa a sobrescrever arquivos não
  relacionados.
- Se o controle de versão reportar uma exclusão agendada, o Swift Clean executa
  `FRevert` antes de copiar o backup de volta.
- Arquivos que não são versionados são marcados para adição com `FMarkForAdd`.
- O Asset Registry revarre imediatamente os pacotes restaurados.
- Quando uma entrada permanece na Lixeira, o diálogo de resultado lista o pacote
  e o motivo exato: arquivo da Lixeira ausente, destino fora de `Content`, em
  checkout por outro usuário, destino já existente, falha de cópia ou falha na
  atualização do manifesto.

### Excluir permanentemente

Clique com o botão direito em uma ou mais entradas e escolha **Delete
Permanently** para remover imediatamente suas entradas do manifesto e seus
arquivos da lixeira. Isso não pode ser desfeito.

### Controle de versão

O Swift Clean não faz commit de nada. Ele depende do provedor ativo:

- exclusão: `FDelete`;
- restauração: `FRevert` + `FMarkForAdd` para arquivos não versionados.

Revise e faça o commit das alterações resultantes no seu cliente de controle de
versão normal.

### Provedores de controle de versão

- **SVN:** a exclusão usa `svn delete`, a restauração usa `svn revert`. Validado
  com SVN 1.9 contra repositórios locais `file://` e `svn://`.
- **Perforce e Git:** tratados pelo provedor do engine com o mesmo fluxo de
  delete/revert/mark-for-add. Eles não foram validados com a mesma profundidade
  do SVN.
- Assets em checkout por outro usuário são bloqueados antes do início do lote.
- O Swift Clean nunca faz commit. Revise e faça o commit das alterações no seu
  próprio cliente.
- Após uma restauração bem-sucedida, a pasta da entrada na Lixeira também é
  excluída.

Comportamento detalhado do SVN 1.9 e notas de design interno estão em
`TechnicalNotes.md` no repositório de código-fonte.

---

## Duplicates

A aba **Duplicates** encontra assets com conteúdo binário idêntico.

- Os arquivos são agrupados primeiro pelo tamanho total e depois pelo MD5 do
  pacote e dos sidecars; apenas candidatos com o mesmo tamanho passam pelo hash.
- A tabela mostra o caminho do keeper, seu tipo amigável, a contagem de
  duplicatas, o tamanho, os bytes desperdiçados e um botão **Consolidate**.
- Use a caixa de busca de Duplicates para filtrar por caminho, tipo ou tamanho.
- **Consolidate** substitui as referências ativas pelo keeper
  (`ObjectTools::ForceReplaceReferences`) e move as cópias para a Lixeira de 30
  dias.
- Revise a movimentação no controle de versão antes de fazer o commit.
- Apenas **conteúdo binário idêntico** é detectado. Dois assets que parecem iguais
  mas têm metadados, configurações de importação ou dados cozidos diferentes podem
  não corresponder. Este não é um localizador de duplicatas semânticas.
- As referências são substituídas antes de as cópias serem movidas. Se uma cópia
  não puder ser movida, as referências podem já apontar para o keeper; leia o
  diálogo de resultado e revise a alteração no controle de versão.

Isso é útil após importar vários pacotes da Fab que contêm as mesmas texturas ou
malhas com nomes diferentes.

## Audit Max Path

A aba **Audit Max Path** encontra dois problemas que só aparecem durante
**Package Project**:

- falhas de `MAX_PATH` no Windows: assets cujo nome de arquivo físico está em ou
  acima de **260 caracteres** (listados a partir de 240 como "near limit");
- assets `ObjectRedirector` ocultos deixados por movimentações e renomeações.

1. Digite pastas ou deixe a caixa vazia para `/Game`.
2. Clique em **Scan**. A lista mostra redirectors e caminhos longos com o
   comprimento exato do nome do arquivo.
3. Use a caixa de busca para filtrar por caminho, redirector, "long path" ou
   comprimento.
4. Clique em **Fix All** para corrigir referências e remover todos os redirectors
   no escopo.

> **O Fix All executa imediatamente.** Ele modifica assets e pode acionar o
> provedor de controle de versão do engine para fazer checkout de arquivos. Não
> há confirmação por redirector; revise as alterações no controle de versão antes
> de fazer o commit.

A varredura principal também sinaliza caminhos longos no tooltip de aviso, então
uma varredura normal de órfãos também os expõe. Encurte os nomes de pastas/assets
(ou mova os assets para uma pasta mais rasa) antes de empacotar; o Swift Clean não
renomeia assets.

## Configurações e pastas ignoradas

Clique no ícone de **gear** no canto superior direito da área de trabalho do Swift
Clean. A janela abre como uma janela flutuante não modal sobre o editor, então
você pode continuar usando o Content Browser e voltar à janela para aplicar uma
pasta. Ela contém:

- **Build Reachability (packaging maps)**;
- **Remove empty folders after cleanup**;
- a lista **Ignored Folders** da equipe.

> **Terminologia:** o menu do Content Browser chama isso de **Team Whitelist**. A
> janela de Settings chama isso de **Ignored Folders**, e a chave de configuração
> compartilhada é `WhitelistFolders` em `Config/DefaultSwiftClean.ini`. São a
> mesma lista.

Cada linha da lista tem um caminho de pasta, um tipo e três ações:

| Ação | Significado |
|---|---|
| Ícone de seta | **Use Selected Asset from Content Browser** — pega a pasta do asset selecionado (ou a pasta selecionada) |
| Ícone de pasta | **Browse to Asset in Content Browser** — foca o Content Browser naquela pasta |
| Ícone X | **Clear** — remove a linha |

Use **+ Add Folder** para uma nova linha e **Clear All** para esvaziar a lista; o
Clear All pede confirmação. **Save** grava a configuração compartilhada; **Cancel**
descarta as alterações. A janela permanece acima do editor, então selecionar um
asset e pressionar a seta funciona sem fechá-la.

### Tipos de pasta

Os tipos existem para tornar listas longas legíveis: `Auto`, `Assets`, `Textures`,
`Materials`, `Blueprints`, `Meshes`, `Animations`, `Audio`, `UI`, `Levels`,
`Data`, `Mixed`, `Empty`.

Quando um caminho é digitado (ou selecionado), o Swift Clean conta os assets sob
ele e sugere a categoria dominante. Se houver mais texturas que Blueprints, o tipo
vira `Textures`; se a pasta não tiver assets, vira `Empty`. O tipo é apenas um
rótulo para a lista; alterá-lo nunca muda o que é ignorado. Passe o mouse sobre uma
linha para ver um resumo curto da contagem de assets.

### Armazenamento compartilhado

A lista é armazenada em `Config/DefaultSwiftClean.ini` para que a equipe a herde:

```ini
[SwiftClean]
+WhitelistFolders=/Game/Props/KeepMe
+WhitelistFolderTypes=Materials
```

`WhitelistFolders` é a lista que o scanner lê; `WhitelistFolderTypes` é a lista
paralela de exibição. Há quatro formas de adicionar uma pasta:

1. O botão **+ Add Folder** em Settings.
2. O botão de seta em uma linha, que copia a pasta selecionada na árvore do
   Content Browser, na visualização de caminho, ou a pasta do asset selecionado.
3. **Swift Clean > Add to Team Whitelist** em um asset.
4. **Swift Clean > Add to Team Whitelist** em uma pasta.

As rotas de menu de contexto gravam diretamente na mesma lista mostrada em
**Settings > Ignored folders** e classificam a pasta automaticamente. Limpar a
lista mantém `DefaultSwiftClean.ini` presente com uma seção `[SwiftClean]` vazia,
para que o arquivo rastreado não desapareça do controle de versão. Faça o commit
de `DefaultSwiftClean.ini` para que todo membro da equipe receba a mesma proteção.
Assets em pastas ignoradas nunca são reportados como órfãos.

Usuários avançados ainda podem usar a API C++:

```cpp
TArray<FString> Folders;
FSwiftCleanScanner::GetWhitelistFolders(Folders);
FSwiftCleanScanner::SetWhitelistFolders({ TEXT("/Game/Props/KeepMe") });
```

## Relatórios

Clique no **document icon** na linha de navegação para abrir o diálogo de
salvamento nativo. A pasta atual é `Saved/SwiftCleanReports/` e o arquivo padrão é
`SwiftClean_<date>_<time>.md`; digite outro caminho ou navegue até uma pasta, e o
`.csv` correspondente é gravado ao lado.

O relatório lista os assets movidos, o disco liberado e a contagem atual da
lixeira. Anexe-o a um commit ou entregue-o a um lead.

## Linha de comando (CI/CD)

O mesmo scanner roda sem a UI do editor por meio de um commandlet:

```bash
UnrealEditor-Cmd.exe <YourProject>.uproject -run=SwiftCleanAudit \
  -ExportReport=Saved/Audit.json \
  -Folders=/Game/Props,/Game/Environment \
  -BuildReachability \
  -FailOnOrphans
```

| Parâmetro | Significado |
|---|---|
| `-ExportReport=<path>` | Grava um relatório JSON (`.json` é adicionado quando ausente) |
| `-Folders=/Game/A,/Game/B` | Escopo; omitido significa todo o `/Game` |
| `-BuildReachability` | Usa os mapas de empacotamento/raízes always-cook como raízes de alcançabilidade |
| `-FixRedirectors` | Corrige e remove redirectors antes da auditoria |
| `-FailOnOrphans` | Código de saída `2` quando órfãos são encontrados |

Códigos de saída: `0` sucesso, `1` Asset Registry indisponível, `2` órfãos
encontrados com `-FailOnOrphans`.

O JSON contém `summary` (`orphanCount`, `orphanBytes`, `longPathCount`,
`redirectorCount`), `orphans` (pacote, classe, bytes em disco, comprimento do
caminho) e `pathIssues` (caminhos longos e redirectors). Use-o como gate de
Jenkins/GitHub Actions/TeamCity ou como artefato de build.

## Arquivos criados

| Caminho | Propósito |
|---|---|
| `Saved/SwiftCleanTrash/TrashManifest.json` | Entradas da Lixeira e prazos |
| `Saved/SwiftCleanTrash/TrashManifest.json.bak` | Backup do manifesto |
| `Saved/SwiftCleanTrash/TrashJournal.wal` | Log write-ahead do lote atual (removido em caso de sucesso) |
| `Saved/SwiftCleanTrash/<EntryId>/` | Arquivos de assets copiados |
| `Saved/SwiftCleanReports/` | Relatórios Markdown/CSV exportados |
| `Saved/Audit.json` | Exemplo de relatório JSON de CI (caminho escolhido por `-ExportReport`) |
| `Config/DefaultSwiftClean.ini` | Pastas ignoradas compartilhadas e seus tipos |

O Swift Clean só cria arquivos em `Content/` ao restaurar; pacotes excluídos são
removidos de `Content/` por `ObjectTools::DeleteAssets`.

---

## Solução de problemas

### "Deletion failed" ou o asset continua listado

- O asset pode estar aberto em um editor ou referenciado por um mapa carregado.
- Passe o mouse sobre o ícone de aviso para ver o nome do referenciador ao vivo.
- Feche o asset referenciador e tente novamente.
- Verifique o Output Log para saber o motivo do bloqueio.

### O asset é bloqueado por "referenced by X outside selection"

Selecione também o asset referenciador. O Swift Clean só exclui um conjunto
fechado.

### A varredura não encontra nada

- Verifique o escopo da varredura: **Entire Content** ou a caixa de texto de
  pastas.
- Limpe a caixa de busca e os filtros de tipo.
- Certifique-se de que o Asset Registry terminou de carregar após abrir o
  projeto.
- Assets em Ignored Folders são ignorados por design.

### O Swift Clean não aparece no menu

- Habilite o **Swift Clean** em **Edit > Plugins** e reinicie o editor.
- Confirme que o projeto usa UE 5.5, 5.7 ou 5.8 e que o plugin está instalado para
  essa versão do engine.
- Verifique o Output Log para erros de `LogSwiftClean` durante a inicialização.

### Disco cheio ou a cópia para a Lixeira falha

- O Swift Clean precisa do tamanho do lote mais uma margem de 500 MB na unidade de
  `Saved/`.
- Libere espaço ou mova o projeto para uma unidade maior.
- A Lixeira fica em `Saved/SwiftCleanTrash/`; excluir `Saved/` a exclui.

### A restauração falha

O diálogo de restauração informa o motivo exato: arquivo da Lixeira ausente,
destino fora de `Content`, em checkout por outro usuário, destino já existente,
falha de cópia ou falha na atualização do manifesto. Leia o motivo, corrija a
condição e tente novamente.

### O controle de versão não está conectado

- Habilite o provedor em **Project Settings > Source Control**.
- Reinicie o editor após alterar o provedor.
- O Swift Clean não faz commit; revise e faça o commit no seu próprio cliente.

### Os arquivos estão somente leitura

- Faça o checkout dos arquivos no seu cliente de controle de versão, ou limpe o
  atributo somente leitura.
- O Swift Clean limpa o somente leitura nos arquivos que está prestes a excluir,
  mas um checkout bloqueado por outro usuário ainda bloqueia o lote.

### A varredura mostra atores externos do World Partition

Pacotes `__ExternalActors__` e `__ExternalObjects__` são ignorados por design. Se
eles aparecerem, revarra a pasta e verifique se o plugin está habilitado.

### Como ver o log completo

Abra **Window > Output Log** e filtre por `LogSwiftClean`. Itens bloqueados e com
falha incluem o caminho do pacote e o motivo exato.

## Compilar a partir do código-fonte

Substitua `<UE_5.x>` e `<YourProject>` pelos seus caminhos locais.

```powershell
& "<UE_5.x>/Engine/Build/BatchFiles/Build.bat" `
  <YourProject>Editor Win64 Development `
  -Project="<YourProject>/<YourProject>.uproject" `
  -WaitMutex -NoHotReloadFromIDE -NoUBA -NoUBALocal
```

Testes de automação:

```powershell
UnrealEditor-Cmd.exe "<YourProject>/<YourProject>.uproject" `
  -ExecCmds="Automation RunTests SwiftClean; Quit" `
  -unattended -nopause -nosplash -nullrhi -log
```

## Suporte

Use a página do produto na Fab para reportar problemas e fazer perguntas. Inclua a
versão do Unreal Engine, o texto exato do diálogo ou do aviso e as linhas
relevantes do Output Log.

## Licença

O Swift Clean é distribuído sob a **Fab Standard License**. Veja `LICENSE.txt` no
plugin e os termos completos em <https://www.fab.com/legal>.

## Privacidade

O Swift Clean não coleta telemetria e não faz requisições de rede próprias. Ele
roda localmente no editor. As operações de controle de versão são executadas pelo
provedor do engine contra o servidor configurado no seu projeto.

## Histórico de alterações

### 1.0

- Lançamento inicial.
- Scanner de assets órfãos, Build Reachability, localizador de duplicatas e
  auditoria de caminhos longos e redirectors.
- Lixeira recuperável de 30 dias com restauração por seleção múltipla e exclusão
  permanente.
- Motivos exatos de bloqueio/falha nos diálogos, nos tooltips de aviso e nos selos
  de status.
- Ignored Folders da equipe, relatórios Markdown/CSV e o commandlet
  `SwiftCleanAudit`.
- Testado com Unreal Engine 5.5, 5.7 e 5.8 no Windows.

## Limitações

- Exclusivo do editor; não é empacotado em builds de shipping.
- Testado no editor do Windows com UE 5.5, 5.7 e 5.8. UE 5.6 e Linux/macOS não
  foram testados.
- O scanner é conservador: assets referenciados por qualquer coisa fora da seleção
  são bloqueados.
- Cargas dinâmicas, labels do Asset Manager e Game Features não são visíveis para
  a varredura; veja [O que a varredura não consegue ver](#o-que-a-varredura-nao-consegue-ver).
- Checagens de referenciadores ao vivo rodam apenas para seleções pequenas.
- A otimização de texturas não faz parte do Swift Clean.
- A retenção de 30 dias da Lixeira é fixa na 1.0 e não é configurável.
- Nenhum benchmark de desempenho é publicado para a 1.0; o tempo de varredura
  depende do Asset Registry, da velocidade do disco e do tamanho do projeto.
- A consolidação de duplicatas substitui referências ativas e move as cópias para
  a Lixeira; revise o resultado antes de fazer o commit.
- O Build Reachability depende dos mapas e dos diretórios always-cook
  configurados em Project Settings > Packaging.
- Caminhos longos são reportados, não renomeados; encurte manualmente os nomes de
  pastas/assets.
- O Type de uma pasta ignorada é apenas um rótulo/ajuda para a lista; ele não
  altera o que o scanner protege.
- O classificador de tipos conta assets por classe; uma pasta mista pode ser
  rotulada com a sua categoria mais comum em vez de todas as categorias.
- Um crash entre copiar um asset e anexar sua entrada ao journal pode deixar
  arquivos não referenciados em `Saved/SwiftCleanTrash/`; os assets continuam em
  `Content/` e nada é excluído.
