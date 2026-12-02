# Swift Pack

**Versão 1.0** · **Licença:** Fab Standard License (veja `LICENSE.txt`)

> **Antes da sua primeira otimização:** faça backup do projeto ou garanta que ele
> esteja sob controle de versão. O Swift Pack faz backup de cada asset que altera
> e registra uma entrada de restauração, mas o controle de versão continua sendo a
> principal rede de segurança.

O Swift Pack é um plugin **exclusivo do editor** para Unreal Engine 5.5 que audita
o tamanho dos assets, a VRAM e o footprint de cook e aplica otimizações reversíveis
por asset. A varredura é somente leitura; as alterações só são aplicadas quando
você seleciona assets e pressiona **Apply Selected**.

- Tipo de plugin: Editor
- Módulo: `SwiftPack`
- UI: hub Swift Suite > Swift Pack
- Dados: `Saved/SwiftPackChanges.json`, `Saved/SwiftPackBackups/`,
  `Saved/SwiftPackSnapshots/`, `Saved/SwiftPackReports/`

---

## Requisitos

- Unreal Engine 5.5
- Editor do Windows (o plugin é exclusivo do editor)
- ACL Plugin habilitado para compressão de animação
- O controle de versão é opcional. SVN e Perforce são os provedores validados;
  checkout, backup e restauração usam a API de controle de versão do engine.

## Instalação

### A partir da Fab

1. Obtenha o Swift Pack na Fab e adicione-o à sua biblioteca.
2. Instale-o para Unreal Engine 5.5 pelo Epic Games Launcher, ou adicione-o ao seu
   projeto pelo plugin Fab dentro do editor.
3. Abra seu projeto e habilite o **Swift Pack** em **Edit > Plugins**.
4. Reinicie o editor.

### A partir do código-fonte

1. Copie a pasta `SwiftPack` para `<YourProject>/Plugins/`.
2. Habilite o **Swift Pack** em **Edit > Plugins** e reinicie o editor.
3. Compile o target do editor se o editor pedir para compilar o plugin.

## Início rápido

1. Faça backup do projeto ou faça o commit.
2. Abra **Window > Swift Pack** (ou a aba **Swift Pack** no hub Swift Suite).
3. Mantenha **Entire Content** marcado para uma primeira passada, ou digite pastas
   como `/Game/Environment, /Game/UI`.
4. Clique em **Scan**. A varredura lê as tags do Asset Registry e os tamanhos em
   disco; ela não carrega nem modifica assets.
5. Selecione uma linha e revise a prévia à direita.
6. Use **Analyze Textures** ou **Analyze Animations** para dados sob demanda.
7. Selecione os assets que você quer e clique em **Apply Selected**. Confirme a
   alteração.
8. Revise o resultado em **Changes** ou use **Restore Last** se necessário.
9. Revise e faça o commit das alterações no seu cliente de controle de versão.

## Área de trabalho

A janela segue o layout do Swift Suite:

- **Header:** marca `SWIFT PACK`, subtítulo e as ações **Changes**, **Build
  Simulator** e **Filter**.
- **Cartões de KPI (coluna esquerda):** Assets, Disco varrido, VRAM analisada,
  Candidatos de origem e Precisam de revisão.
- **Tabela (coluna esquerda):** os assets varridos.
- **Prévia (coluna direita):** um painel rolável com as seções **Asset**,
  **Details**, **Risk & Plan** e **Flags**.
- **Rodapé:** status da varredura à esquerda e duração da varredura à direita.

## Varredura

- A varredura é **somente leitura**. Ela usa o Asset Registry e os tamanhos de
  arquivo e não mantém UObjects carregados.
- **Entire Content** varre o projeto inteiro; desmarque para varrer uma lista de
  pastas separadas por vírgula.
- Use **Cancel** enquanto uma varredura estiver rodando, ou feche a aba.
- O menu **Filter** limita a tabela a All, Textures, Meshes, Audio ou Animations.
- A caixa de busca aceita tokens separados por espaço; prefixe um token com `-`
  para excluí-lo.

## Colunas da tabela

| Coluna | Significado |
|---|---|
| Name | Nome do asset |
| Type | Texture, Static Mesh, Audio ou Animation |
| Role | Função de textura ou áudio usada pelas regras de otimização |
| Flags | Aviso específico do tipo, como `NeverStream`, `No mips` ou `>30 FPS` |
| Disk | Tamanho do pacote e dos sidecars em disco |
| VRAM | Memória de textura analisada, quando disponível |
| Risk | `Safe`, `Review` ou `Blocked` |
| Plan | Ação sugerida para aquele asset |

### Níveis de risco

- **Safe** — a alteração sugerida é conservadora e nenhuma condição bloqueante foi
  encontrada.
- **Review** — o asset pode ser alterado, mas inspecione o motivo primeiro; por
  exemplo, uma textura grande, uma função incomum ou uma dependência.
- **Blocked** — a alteração não é permitida, por exemplo outro usuário tem o
  arquivo em checkout, o asset está sujo ou o formato não é suportado.

A seção de prévia **Risk & Plan** mostra o motivo e a sugestão exatos.

## Texturas

**Analyze Textures** carrega até as 200 maiores texturas para ler dados reais. A
varredura em si só lê tags.

O detalhe da textura inclui:

- resolução, mips e estado de textura virtual;
- formato de origem, compressão de origem e payload de origem;
- sRGB, configurações de compressão, RDO e grupo de textura;
- `MaxTextureSize` e o limite proposto;
- VRAM e tamanho de cook estimado antes e depois do limite;
- `NeverStream` e o alerta de streaming.

Ações:

- **Apply Selected** aplica o limite proposto e as alterações de compressão
  seguras às texturas analisadas. Ele faz checkout, backup, modificação e
  salvamento de cada asset; nada é comitado.
- **Fix Streaming** limpa o `NeverStream` e define o grupo de textura sugerido nas
  texturas analisadas selecionadas que tenham alerta de streaming.
- **Pack Channels** empacota 2–3 texturas em escala de cinza selecionadas em uma
  única textura linear `TC_Masks`. Escolha as fontes R, G e B e o caminho de saída.
- **Restore Last** restaura os arquivos originais do último lote.

**Source candidates** conta as texturas cujos dados de origem não são comprimidos
ou cuja origem analisada é candidata à compressão.

## Malhas estáticas

A varredura reporta o estado do Nanite, a contagem de triângulos, a contagem de
LODs e o tamanho de cook estimado. **Apply Selected** gera LODs para malhas
elegíveis não-Nanite e de fonte única. Assets sem um plano de LOD válido
permanecem em **Review** ou **Blocked**.

## Áudio

A varredura reporta a função de áudio, o codec, a qualidade, a taxa de
amostragem, os canais e a duração. **Apply Selected** aplica o perfil seguro de
qualidade/taxa de amostragem para a função selecionada. Áudio de música e
ambiente nunca são alterados automaticamente.

## Animações

Use **Analyze Animations** nos AnimSequences selecionados para ler a taxa de
quadros, a contagem de quadros, a duração, a compressão e o estado do ACL.
**Apply Selected** atribui o preset de compressão de ossos do ACL às animações
elegíveis. Animações acima de 30 FPS são sinalizadas para revisão.

## Aplicar, restaurar e alterações

- **Apply Selected** processa apenas assets que são seguros para aplicar. Cada
  asset é reproduzido em checkout, recebe backup, é modificado e é salvo.
- **Restore Last** restaura os arquivos de pacote originais a partir do registro
  de alteração mais recente.
- **Changes** abre o histórico completo. Selecione uma entrada para inspecioná-la
  e depois restaure-a individualmente.

O Swift Pack nunca faz commit. Revise as alterações resultantes no seu cliente de
controle de versão normal.

## Build Simulator

Abra **Build Simulator** no cabeçalho. Ele resume a varredura atual:

- disco total, VRAM analisada, estimativa de cook e economia potencial;
- detalhamentos por categoria e por pasta;
- principais assets por footprint.

**Export MD + CSV** grava um relatório em `Saved/SwiftPackReports/`.
**Save Snapshot** grava um snapshot JSON em `Saved/SwiftPackSnapshots/`.
**Compare Snapshot** carrega um snapshot mais antigo e mostra o diff de disco e de
cook por pasta.

## Arquivos criados

| Caminho | Propósito |
|---|---|
| `Saved/SwiftPackChanges.json` | Histórico de alterações e registros de restauração |
| `Saved/SwiftPackChanges.json.bak` | Backup do manifesto |
| `Saved/SwiftPackBackups/<id>/` | Arquivos originais copiados antes de uma alteração |
| `Saved/SwiftPackSnapshots/` | Snapshots do Build Simulator |
| `Saved/SwiftPackReports/` | Relatórios Markdown/CSV exportados |

## Linha de comando (CI)

A auditoria roda sem interface com o commandlet `SwiftPackAudit`:

```bash
UnrealEditor-Cmd.exe <YourProject>.uproject -run=SwiftPackAudit \
  -ExportReport=Saved/SwiftPackReports/Audit.json \
  -Folders=/Game/Environment,/Game/UI \
  -AnalyzeTextures \
  -AnalyzeAnimations \
  -FailOnBlocked \
  -FailOnReview \
  -FailOnStreaming \
  -FailOnHighFps
```

| Parâmetro | Significado |
|---|---|
| `-ExportReport=<path>` | Caminho do relatório JSON; o padrão é `Saved/SwiftPackReports/SwiftPackAudit.json` |
| `-Folders=/Game/A,/Game/B` | Escopo da varredura; omitido significa todo o conteúdo |
| `-EntireContent` | Força todo o conteúdo |
| `-AnalyzeTextures` | Carrega dados de textura para checagens de streaming |
| `-AnalyzeAnimations` | Carrega dados de animação para checagens de FPS |
| `-FailOnBlocked` | Código de saída `2` quando existem assets bloqueados |
| `-FailOnReview` | Código de saída `2` quando existem assets em revisão |
| `-FailOnStreaming` | Código de saída `2` quando existem problemas de streaming |
| `-FailOnHighFps` | Código de saída `2` quando existem animações acima de 30 FPS |

Códigos de saída: `0` sucesso, `1` falha ao gravar o relatório, `2` falha de
política.

## Comportamento do controle de versão

O Swift Pack faz checkout de arquivos pelo provedor ativo quando necessário,
bloqueia arquivos em checkout por outro usuário, faz backup dos arquivos de pacote
originais e marca novos arquivos para adição. Ele nunca faz commit. Revise as
alterações antes de fazer o commit.

SVN e Perforce são os provedores validados. Outros provedores do engine podem
funcionar pela mesma API, mas não foram validados com a mesma profundidade.

## Solução de problemas

### O plugin não aparece no menu

- Habilite o **Swift Pack** em **Edit > Plugins** e reinicie o editor.
- Confirme que o projeto usa UE 5.5 e que o plugin está instalado para essa versão
  do engine.
- Verifique o Output Log para erros de `LogSwiftPack` durante a inicialização.

### A varredura não encontra nada

- Verifique o escopo da varredura: **Entire Content** ou a lista de pastas.
- Limpe a caixa de busca e o filtro de Type.
- Aguarde o Asset Registry terminar de carregar após abrir o projeto.

### Apply Selected está desabilitado

O asset pode não ter sido analisado, estar bloqueado, estar em checkout por outro
usuário, estar sujo ou não ser elegível para a otimização selecionada. Leia a
seção **Risk & Plan**.

### A aplicação ou a restauração falhou

Leia o diálogo de erro ou o Output Log (`LogSwiftPack`). Uma restauração pode
falhar se o diretório de backup estiver ausente, se outro usuário tiver o arquivo
em checkout ou se o pacote não puder ser recarregado. Corrija a condição e tente
novamente.

### O controle de versão não está conectado

Habilite o provedor em **Project Settings > Source Control** e reinicie o editor.
O Swift Pack não faz commit.

### Disco cheio

Backups e relatórios são gravados em `Saved/`. Libere espaço nessa unidade antes
de aplicar um lote grande.

### Como ver o log completo

Abra **Window > Output Log** e filtre por `LogSwiftPack`.

## Limitações

- Testado com Unreal Engine 5.5 no editor do Windows.
- A análise de texturas é limitada às 200 maiores texturas por execução.
- Áudio de música e ambiente nunca é alterado automaticamente.
- A geração de LODs de malha só se aplica a malhas elegíveis não-Nanite e de fonte
  única.
- Os valores de cook e VRAM são estimativas, não o tamanho final empacotado.
- O Swift Pack nunca faz commit; revise as alterações no controle de versão.

## Licença

O Swift Pack é distribuído sob a **Fab Standard License**. Veja `LICENSE.txt` no
plugin e os termos completos em <https://www.fab.com/legal>.

## Privacidade

O Swift Pack não coleta telemetria e não faz requisições de rede próprias. Ele roda
localmente no editor. As operações de controle de versão são executadas pelo
provedor do engine contra o servidor configurado no seu projeto.

## Suporte

Use a página do produto na Fab para reportar problemas e fazer perguntas. Inclua a
versão do Unreal Engine, o tipo de asset, o texto exato do diálogo e as linhas
relevantes de `LogSwiftPack`.

## Histórico de alterações

### 1.0

- Lançamento inicial.
- Varredura somente leitura de texturas, malhas estáticas, áudio e animações.
- Análise de texturas, aplicação segura por asset, correções de streaming e
  empacotamento de canais.
- Geração de LODs de malha, perfis de áudio e compressão de animação ACL.
- Histórico de alterações, backups e restauração por entrada.
- Build Simulator com relatórios e snapshots.
- Commandlet de CI `SwiftPackAudit`.
