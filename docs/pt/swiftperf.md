# Swift Perf

**Versão 1.0** · **Licença:** Fab Standard License (veja `LICENSE.txt`)

> **Somente leitura por padrão, com rótulos de impacto honestos.** O Swift Perf faz a varredura do mundo carregado no editor e explica os custos prováveis de GPU e CPU em linguagem clara. Ele nunca inventa promessas de "+X FPS": sempre verifique o tempo de quadro final na viewport, com `stat unit`, `ProfileGPU` ou Unreal Insights.

O Swift Perf é um profiler de cena **exclusivo do editor** para **Unreal Engine 5.5+**. Enquanto o Swift Clean remove assets não utilizados e o Swift Pack reduz os assets que você mantém, o Swift Perf audita o nível aberto para responder: *qual ator, malha, luz ou material provavelmente está custando quadros agora, e qual é a menor correção segura?*

- Tipo de plugin: Editor
- Fase de carregamento: `Default`
- Módulo: `SwiftPerf`
- UI: hub Swift Suite (`SortOrder = 3`) + `Window > Swift Perf`
- Dados: `Saved/SwiftPerfReports/` (Markdown + CSV), `EditorPerProjectUserSettings` (presets e chaves ignoradas)

---

## Requisitos

- Unreal Engine **5.5** (editor do Windows; validado com `BuildPlugin -StrictIncludes`).
- Exclusivo do editor: zero módulos de runtime são incluídos (cooked) em builds Shipping.
- O controle de versão é opcional. Quando habilitado, o Swift Perf usa o provedor ativo do engine (SVN, Perforce ou Git), opera em modo fail-closed quando offline ou bloqueado e nunca faz commit.

## Instalação

### A partir da Fab

1. Obtenha o Swift Perf na Fab e adicione-o à sua biblioteca.
2. Instale-o para Unreal Engine 5.5 pelo Epic Games Launcher, ou adicione-o ao seu projeto pelo plugin Fab dentro do editor.
3. Abra seu projeto e habilite o **Swift Perf** em **Edit > Plugins**.
4. Reinicie o editor.

### A partir do código-fonte

1. Copie a pasta `SwiftPerf` para `<YourProject>/Plugins/`.
2. Habilite o **Swift Perf** em **Edit > Plugins** e reinicie o editor.
3. Compile o target do editor se solicitado.

## Como abrir o Swift Perf

- **Window > Swift Perf**
- No hub **Swift Suite**, aba **Swift Perf**

## Início rápido

1. Abra o nível que você quer inspecionar e posicione a viewport na área de interesse.
2. Clique em **Scan Scene**. O Swift Perf varre o mundo carregado no editor em fatias de tempo (máx. 512 atores por tick dentro de `FrameBudgetMs`) sem travar o editor nem forçar a abertura de células não carregadas do World Partition.
3. Filtre os achados por **Category** (`Lighting`, `Geometry`, `Materials`, `Tick`, `Collision`), **Severity** (`Critical`, `Warning`, `Info`) ou texto de busca (ID da regra, nome do ator, da malha ou do material).
4. Selecione qualquer linha para ler **por que importa**, as evidências capturadas e os atores ou componentes alvo exatos.
5. Clique em **Focus in viewport** para selecionar e enquadrar todos os alvos, ou **Focus next** para percorrer múltiplos alvos um ator por vez.
6. Use os botões de **VIEWPORT** (`Lit`, `Shader`, `Light`, `Overdraw`) para inspecionar buffers de visualização de depuração e voltar ao sombreamento normal em um clique.
7. Aplique correções individuais ou clique em **Apply safe (N)** para aplicar todas as correções de instância seguras em lote em uma única transação desfazível (`Ctrl+Z`).
8. Execute **Deep materials** apenas quando precisar das contagens de instruções de pixel shader e de samplers de textura; essa operação pode compilar shaders e pode ser cancelada com segurança sem descartar resultados anteriores.
9. Exporte snapshots em Markdown + CSV com **Export** ou copie o Markdown diretamente com **Copy report**.

## Cabeçalho de quadro ao vivo

O banner superior amostra métricas ao vivo do editor a 5 Hz:

| Chip | Significado |
| --- | --- |
| `FRAME` | Tempo total de quadro em ms e FPS |
| `GAME` | Tempo da Game Thread em ms |
| `RENDER` | Tempo da Render Thread em ms |
| `GPU` | Tempo de quadro da GPU em ms (`N/A` quando indisponível, ex.: NullRHI) |
| `BOTTLENECK` | Provável limitador do quadro (`Game`, `Render`, `GPU` ou `Balanced`) |

Ele também exibe as flags de renderização ao vivo do projeto: **Lumen**, **Virtual Shadow Maps (VSM)** e **Nanite** (`ON` / `OFF`).

## O que ele encontra

### Iluminação, Lumen e Virtual Shadow Maps

| Regra | Achado | Correção sugerida |
| --- | --- | --- |
| `LGT-001` | Luzes locais sobrepostas projetando sombras (grupos diretos de sobreposição local sem encadeamento transitivo de postes; seleção segura por unidade da luz mais fraca entre diferentes `ELightUnits`) | Desabilitar sombras na luz mais fraca |
| `LGT-002` | Luzes locais pequenas (`< SmallLightRadiusCm`) projetando sombras dinâmicas | Desabilitar sombra |
| `LGT-003` | Luzes Stationary projetando sombras dinâmicas quando iluminação estática está habilitada | Revisar mobilidade da luz |
| `LGT-004` | Primitivas `UStaticMeshComponent` grandes e visíveis alimentando o Lumen Surface Cache (apenas quando Lumen GI está habilitado) | Desabilitar iluminação indireta dinâmica |
| `LGT-005` | Luzes locais projetando sombras de Volumetric Fog (`bCastVolumetricShadow`) | Desabilitar sombra volumétrica |

### Geometria e Nanite

| Regra | Achado | Correção sugerida |
| --- | --- | --- |
| `GEO-001` | Malhas high-poly sem Nanite ou LODs | Habilitar Nanite (quando compatível e gravável) ou Abrir editor de malha |
| `GEO-002` | Malhas pequenas ou altamente instanciadas sem Cull Distance (avaliado por componente sem culling nos limites em world-space) | Definir Cull Distance (suporta ISM/HISM) |
| `GEO-003` | Nanite bloqueado por blend mode, domínio ou modelo de sombreamento de material incompatível (`Nanite::IsSupported*` da UE 5.5) | Revisar material / manter LODs |
| `GEO-004` | Nanite habilitado em malhas muito pequenas | Revisar uso do Nanite |
| `GEO-005` | Componentes travados em um LOD fixo (`ForcedLodModel > 0`; não sinaliza falsamente `MinLOD`) | Revisar LOD forçado |
| `GEO-006` | World Position Offset avaliado em todas as distâncias (`MaterialUsesWorldPositionOffset_GameThread()` ao vivo) | Definir distância de desativação do WPO |
| `GEO-007` | Nanite em conflito com iluminação estática + Shadow Maps | Revisar pipeline de iluminação |

### Materiais e shaders

| Regra | Achado | Modo |
| --- | --- | --- |
| `MAT-001` | Alta contagem de instruções de pixel shader | Opt-in **Deep materials** |
| `MAT-002` | Alta contagem de samplers de textura | Opt-in **Deep materials** |
| `MAT-003` | Materiais translúcidos sobrepostos (detecção de sobreposição limitada) | Varredura rápida |
| `MAT-004` | Uso de Pixel Depth Offset (PDO) | Varredura rápida |
| `MAT-005` | Uso de sombreamento Subsurface | Varredura rápida |

**Deep materials** executa `UMaterialEditingLibrary::GetStatistics` com barra de progresso por material e suporte a cancelamento. Cancelar mantém intactos os achados anteriores de materiais.

### Tick ocioso e colisão

| Regra | Achado | Correção sugerida |
| --- | --- | --- |
| `CPU-001` | Classes Blueprint herdando diretamente de `AActor` cuja hierarquia Blueprint inteira não tem lógica conectada a `ReceiveTick` (classes críticas de gameplay como `APawn`, `APlayerController` e `AGameModeBase` nunca são desabilitadas em lote) | Desabilitar Tick (`bSafeForBatch` em atores não críticos) |
| `CPU-002` | Atores Blueprint não críticos de gameplay com `TickInterval == 0` | Definir Tick Interval |
| `CPU-003` | Malhas pesadas usando colisão `CTF_UseComplexAsSimple` com componentes colidentes ativos (ignora componentes `NoCollision`) | Abrir editor de malha |
| `CPU-004` | `GenerateOverlapEvents` habilitado com `NoCollision` ou em componentes HISM com >100 instâncias | Desabilitar eventos de overlap |

## Filtragem, foco na viewport e modos de visualização

- **Barra de categorias:** `All`, `Lighting`, `Geometry`, `Materials`, `Tick`, `Collision` com contadores em cache `O(1)` excluindo achados ignorados.
- **Filtro de severidade:** `Any severity`, `Critical`, `Warning`, `Info`.
- **Linhas de prévia (Preview):** Achados de exemplo para inspeção da UI — desativar Preview restaura automaticamente os resultados reais da sua varredura.
- **Focus in viewport / Focus next:** Enquadre todos os atores de um achado de uma vez, ou percorra-os um a um.
- **Modos de visualização:** Resolve com segurança o `FLevelEditorViewportClient` ativo via `GEditor->GetLevelViewportClients()` para alternar entre **Lit**, **Shader**, **Light** e **Overdraw**.

## Correções, presets e segurança

- **Correções de instância:** Usam `FScopedTransaction` + `Modify()` para sombras dinâmicas, sombras volumétricas, Tick de ator, intervalo de Tick, Cull Distance, eventos de overlap, iluminação indireta dinâmica do Lumen e distância de desativação do WPO.
- **Aplicação em lote em transação única:** **Apply safe (N)** pula achados ignorados, executa um preflight em lote no controle de versão e envolve todas as correções elegíveis em um único `FScopedTransaction`, de modo que um único `Ctrl+Z` reverte o lote inteiro.
- **Verificação de compatibilidade do Nanite (nível de asset):** Verifica `Renderer->bNanite`, bloqueia assets somente leitura de `/Engine/`, `/Script/` e transientes, verifica as regras de material `Nanite::IsSupported*` da UE 5.5 e verifica iluminação estática + Shadow Maps **antes** de solicitar checkout no controle de versão. Exibe um aviso explícito de confirmação informando que todas as instâncias serão afetadas.
- **Inspeção não destrutiva:** `OpenMeshEditor` abre o Static Mesh Editor para achados de colisão ou de malhas somente leitura sem alterar assets nem descartar o achado.
- **Proteções de segurança do editor:** Varreduras, varreduras profundas de materiais e correções são bloqueadas automaticamente durante PIE/SIE, salvamento de pacotes ou garbage collection. Abrir um novo nível ou entrar em PIE cancela varreduras ativas e invalida automaticamente referências antigas de cena.
- **Controle de versão:** Fail-closed na Game Thread com caminhos completos normalizados (`FPackageName::DoesPackageExist`). Bloqueia provedores offline, estados desconhecidos ou desatualizados, conflitos, checkouts de outros usuários e arquivos somente leitura. Nunca faz commit.
- **Presets:** Alterne entre os conjuntos de limites **Conservative**, **Balanced** e **Aggressive** na barra de ferramentas ou personalize cada limite em **Project Settings > Plugins > SwiftPerf**.

## Relatórios e achados ignorados

- **Ignore / Clear ignored (N):** Chaves de diagnóstico ignoradas persistem em `EditorPerProjectUserSettings` e são excluídas das contagens, filtros, relatórios e de **Apply safe**. Clique em **Clear ignored (N)** a qualquer momento para restaurar imediatamente as linhas ocultas sem varrer novamente.
- **Copy report / Export:** Copia o relatório em Markdown para a área de transferência ou exporta arquivos correspondentes `.md` e `.csv` em `Saved/SwiftPerfReports/`.

## Arquivos criados

| Caminho | Propósito |
| --- | --- |
| `Saved/SwiftPerfReports/SwiftPerf_<timestamp>.md` | Relatório de cena exportado em Markdown |
| `Saved/SwiftPerfReports/SwiftPerf_<timestamp>.csv` | Tabela CSV exportada para planilhas e triagem |

## Solução de problemas

### A varredura ou a correção informa que o editor está ocupado

Pare o Play In Editor / Simulate In Editor e aguarde o término do salvamento de pacotes ou do garbage collection antes de varrer ou aplicar correções.

### Enable Nanite mostra "Open mesh editor" no lugar

O Nanite está desabilitado em **Project Settings > Rendering**, ou a malha alvo é um asset somente leitura em `/Engine/` que não pode ser modificado no local. Duplique a malha para `/Game/` ou configure LODs padrão no Static Mesh Editor.

### Deep materials demora muito tempo

Ler estatísticas de shader pode acionar compilação de shaders para materiais que não estão em cache. Clique em **Cancel** no diálogo de progresso a qualquer momento; os resultados anteriores permanecem intactos.

## O que o Swift Perf não faz

- Não garante ganhos de FPS nem inventa economias em milissegundos.
- Não faz parse de arquivos `.utrace` do Unreal Insights na versão 1.0.
- Não mede tempos de GPU ou CPU por ator.
- Não força o carregamento de células descarregadas do World Partition.
- Não reescreve materiais, assets de colisão ou malhas de `/Engine/` automaticamente.
- Não substitui Unreal Insights, `stat unit` ou `ProfileGPU`.

## Suporte

Use a página do produto na Fab ou [amarante.dev](https://www.amarante.dev/) para reportar problemas. Inclua a versão do Unreal Engine, o nome do mapa, o provedor de controle de versão e o relatório Markdown/CSV exportado.

## Licença

O Swift Perf é distribuído sob a **Fab Standard License**. Veja `LICENSE.txt` no plugin e os termos completos em <https://www.fab.com/legal>.

## Privacidade

O Swift Perf não coleta telemetria e não faz requisições de rede próprias. Toda a análise roda localmente; as operações de controle de versão passam exclusivamente pelo provedor configurado no seu projeto Unreal Engine.

## Histórico de alterações

### 1.0

- Lançamento inicial na Fab para Unreal Engine 5.5+.
- Cabeçalho ao vivo de Frame/Game/Render/GPU com gargalo (`BOTTLENECK`) e flags de projeto Lumen/VSM/Nanite.
- Scanner de cena fatiado no tempo e seguro para GC com 21 regras cobrindo iluminação (`LGT-001..005`), geometria/Nanite (`GEO-001..007`), materiais (`MAT-001..005`) e CPU Tick/colisão (`CPU-001..004`).
- Filtragem por categoria, severidade e texto, `Focus in viewport` + `Focus next`, modos de visualização seguros `Lit`/`Shader`/`Light`/`Overdraw`, `Clear ignored`, presets e exportações em Markdown/CSV.
- Correções transacionais por instância, **Apply safe** em lote de transação única, matriz de compatibilidade do Nanite para UE 5.5 e preflight fail-closed no controle de versão.
