# Swift Merge

**Versão 1.0.0** · **Licença:** Fab Standard License (veja `LICENSE.txt`)

> **Escopo honesto:** O Swift Merge é um **baker não destrutivo de malhas/materiais, roteador de cena e montador modular de skeletal mesh em runtime** determinístico para Unreal Engine 5.5+. Ele mantém cada receita de merge como fonte única da verdade, separa domínios de shader incompatíveis antes do bake de atlas, calibra canais técnicos de textura (normais BC5 e ORM linear), direciona props repetidos para HISM com Unmerge em 1 clique e trata as limitações do `FSkeletalMeshMerge` (Morph Targets e Chaos Cloth) de forma explícita com um fallback real via `LeaderPose` em vez de removê-los silenciosamente.

O Swift Merge é entregue em dois módulos limpos — **`SwiftMergeRuntime`** (100% livre de dependências do editor, validado para builds Shipping) e **`SwiftMergeEditor`** (`LoadingPhase: Default`) — sem nenhuma dependência de outros plugins (`"Plugins": []`). Ele abre de forma independente em **`Window > Swift Merge`** e se integra automaticamente ao hub compartilhado **Swift Suite** (`SortOrder = 4`) quando instalado junto com Swift Clean, Swift Pack ou Swift Perf.

- **Módulos:** `SwiftMergeRuntime` (`Runtime`, `Default`) + `SwiftMergeEditor` (`Editor`, `Default`)
- **Dependências de plugins:** Nenhuma (`"Plugins": []`)
- **UI:** hub Swift Suite (`SortOrder = 4`) + `Window > Swift Merge` (layout dividido redimensionável: *Recipe Baker*, *Scene Router* e *Runtime Assembler*)
- **Commandlet de CI:** `-run=SwiftMergeBake`
- **Dados:** `Saved/SwiftMergeBackups/` (backups antes de sobrescrever), `Saved/SwiftMergeBakeReport.md` (relatório de CI)

---

## Requisitos

- Unreal Engine **5.5+** (Win64 validado com `RunUAT BuildPlugin -StrictIncludes` em `UnrealEditor Development`, `UnrealGame Development` e `UnrealGame Shipping`).
- Projeto C++ ou Blueprint (Visual Studio 2022 + toolchain C++ da UE ao compilar a partir do código-fonte).
- O controle de versão é opcional; SVN, Perforce e Git são operados pela API do provedor ativo da Unreal (preflight fail-closed; nunca faz commit automaticamente).

---

## Instalação

### A partir da Fab

1. Adicione o **Swift Merge** à sua biblioteca e instale-o para Unreal Engine 5.5.
2. Habilite o **Swift Merge** em **Edit > Plugins** e reinicie o editor.

### A partir do código-fonte

1. Extraia a pasta `SwiftMerge/` para `<YourProject>/Plugins/SwiftMerge/`.
2. Habilite o **Swift Merge** em **Edit > Plugins** e reinicie o editor.
3. Compile os targets de editor e jogo do seu projeto se solicitado.

---

## Receitas não destrutivas (`USwiftMergeRecipe`)

No Swift Merge, **`USwiftMergeRecipe`** (`UPrimaryDataAsset`) é a **fonte única da verdade**. Malhas, materiais e texturas de atlas gerados no bake são saídas descartáveis que podem ser regeradas a qualquer momento no editor ou em CI headless.

### Criando uma receita

- **Content Browser:** Clique com o botão direito → **Miscellaneous → Data Asset** → escolha **`SwiftMerge Recipe`**.
- **A partir de uma seleção no nível:** Selecione atores de Static Mesh na viewport, abra **`Window > Swift Merge → Recipe Baker`** e clique em **Create from Selection**. O Swift Merge centraliza as transformações em torno do pivô do grupo e preenche `Sources` automaticamente.

### Principais campos da receita

| Seção | Propriedade | Propósito |
| --- | --- | --- |
| **Recipe** | `DisplayName` | Nome amigável exibido na aba Recipes e nos relatórios de CI. |
| **Sources** | `StaticMesh` / `SkeletalMesh`, `RelativeTransform`, `MaterialSlotOverride`, `MaterialOverride`, `bInclude` | Peças de origem para o bake ou loadout modular. Itens desabilitados (`bInclude = false`) são excluídos da validação, das contagens e do bake. |
| **Settings** | `Route` (`Auto` / `MeshMerge` / `Instancing`), `OutputMode` (`NewAsset` / `ReplaceInPlace` / `PreviewOnly`) | Estratégia de merge de alto nível e modo de saída. |
| **Materials** | `bMergeMaterials`, `bGenerateAtlas`, `bSplitByDomain`, `NormalPolicy` (`NormalizeAndBC5` / `PreserveSource` / `Recompute`), `TargetTexelDensity` | Controla geração de atlas, particionamento por domínio e calibração de canais. |
| **UV** | `AtlasSize` (64–8192, padrão `2048`), `PaddingPixels` (padrão `4`), `bGenerateLightmapUV`, `TargetUVChannel`, `bAllowRotation` | Resolução do atlas, espaçamento (gutter padding) de UV e geração opcional de UV de lightmap. |
| **Geometry** | `bAllowNanite`, `bMergePhysicsData`, `bCreateHISM`, `bRequireCompatibleSkeleton` | Regras de merge de geometria e Nanite. |
| **Output** | `OutputPath` (`/Game/...`), `AssetName`, `bOverwriteExisting`, `bSaveAssets`, `bCreateNanite` | Caminho de pacote longo de destino e comportamento de sobrescrita/salvamento. |
| **MaterialRules** | `SourceSlot`, `TargetSlot`, `OverrideMaterial`, `Domain`, `bSRGB`, `bPreserveAlpha` | Overrides explícitos por slot e restrições de domínio. |
| **Skeletal** | `CommonSkeleton`, `PhysicsAssetOverride`, `AnimInstanceClass` | Esqueleto compartilhado, override de physics asset e AnimBP para montagens esqueléticas. |

### Validação de preflight (`ValidateRecipe`)

Antes de fazer o bake ou rodar no CI, `USwiftMergeRecipe::ValidateRecipe()` valida:
- Existe ao menos uma origem habilitada (`bInclude = true`) e ela especifica exclusivamente `StaticMesh` ou `SkeletalMesh`.
- `CommonSkeleton` está atribuído em receitas esqueléticas quando `bRequireCompatibleSkeleton` é verdadeiro.
- `OutputPath` é um nome longo de pacote válido (`FPackageName::IsValidLongPackageName`) e `AssetName` contém apenas caracteres seguros.
- Configurações conflitantes (`bCreateHISM = true` combinado com `Route = MeshMerge`) são bloqueadas antes de tocar qualquer asset.

---

## Bake dividido por domínio e calibração de canais (BC5 e ORM linear)

### Separação automática de domínios de shader

Quando `bSplitByDomain = true` (padrão), o Swift Merge inspeciona cada `UMaterialInterface` (`BlendMode`, `ShadingModels`, `TwoSided`, `MaterialUsesWorldPositionOffset_GameThread()` e Pixel Depth Offset) e particiona as origens em grupos limpos de domínio:

| Domínio | Sufixo (quando multidomínio) | Compatível com Nanite? |
| --- | --- | --- |
| `Opaque` | `_Opaque` | Sim (a menos que regras de WPO/PDO impeçam) |
| `Masked` | `_Masked` | Avaliado pelas flags do shader |
| `Translucent` | `_Translucent` | Não (mantido fora do Nanite automaticamente) |
| `Cloth` | `_Cloth` | Não |
| `Other` (Subsurface / TwoSided / WPO / PDO) | `_Other` | Avaliado pelas flags do shader |

Cada domínio produz um pacote de saída determinístico via `IMeshMergeUtilities::MergeComponentsToStaticMesh` da Unreal e reporta draw calls antes/depois, slots de material, texturas calibradas, avisos e duração.

### Calibração técnica de canais

Cada textura de atlas gerada no bake passa pelo `SwiftMergeChannelCalibrator` e aguarda `FTextureCompilingManager::Get().FinishCompilation()` antes de salvar:

| Canal | Compressão | `SRGB` | Compressão com perda | Processamento |
| --- | --- | --- | --- | --- |
| **BaseColor / Emissive** | Cor da plataforma (BC7/BC1/BC3) | `true` | Padrão | Preservado como cor; alfa mantido quando necessário. |
| **Normal** | `TC_Normalmap` (BC5) | **`false`** | **`TLCA_None`** | Decodifica RG em espaço tangente → reconstrói Z → renormaliza para comprimento unitário → codifica de forma limpa com dilatação de gutter de UV. |
| **ORM / ARM** (`R=AO, G=Roughness, B=Metallic`) | `TC_Masks` | **`false`** | **`TLCA_None`** | Empacota canais de máscara lineares sem desvio de gama sRGB e aplica dilatação de gutter de UV para evitar vazamento de mips. |
| **Opacity / OpacityMask** | `TC_Grayscale` | **`false`** | **`TLCA_None`** | Mantido estritamente linear como máscara de canal único. |

### Dry Run, backups e controle de versão

- **Dry Run:** Valida a receita e pré-visualiza as divisões de domínio sem modificar nem sujar assets.
- **Backups automáticos:** Copia pacotes existentes para `Saved/SwiftMergeBackups/<Timestamp>/` antes de sobrescrever.
- **Controle de versão fail-closed:** Faz checkout de pacotes existentes (`FCheckOut`), marca novos pacotes (`MarkForAdd`), bloqueia arquivos offline/desatualizados/em conflito/bloqueados e sessões ativas de PIE/GC/Save, e nunca faz commit automático.

---

## Scene Router: HISM vs. Mesh Merge vs. Keep Nanite (+ Unmerge em 1 clique)

Abra **`Window > Swift Merge → Scene Router`**, selecione atores no Level Editor e clique em **Analyze Selection**. O Swift Merge avalia contagens de instâncias, flags do Nanite, vertex colors pintadas (`FStaticMeshComponentLODInfo::OverrideVertexColors`) e domínios de material:

| Padrão de cena | Rota recomendada | Motivo |
| --- | --- | --- |
| Static Meshes idênticas repetidas (contagem ≥ limite, padrão `3`) | **HISM** | Converte em `UHierarchicalInstancedStaticMeshComponent`, preservando culling por instância e compatibilidade com Nanite. |
| Static Meshes distintas não-Nanite | **Mesh Merge** | Consolida draw calls e slots de material por meio de uma `USwiftMergeRecipe` não destrutiva. |
| Poucas instâncias de Static Meshes Nanite | **Keep Nanite** | Preserva a geometria virtualizada do Nanite sem overhead de merge. |
| Atores de Skeletal Mesh | **Runtime Assembler** | Merge estático/HISM não se aplica; use `USwiftModularMergeComponent`. |
| Atores com vertex colors pintadas ou casos de borda | **Review** | Sinaliza pintura de vértices customizada por instância antes de aplicar alterações. |

### HISM não destrutivo e Unmerge em 1 clique

1. **Preview HISM:** Prévia somente leitura via `IMeshMergeUtilities` (nunca modifica o mundo).
2. **Apply HISM (Keep Originals):** Roda dentro de um único `FScopedTransaction` (Undo/Redo completo com **Ctrl+Z**). Cria um ator HISM com a tag `SwiftMerge_HISMGroup` e oculta os originais com a tag **`SwiftMerge_HiddenOriginal`** em vez de excluí-los.
3. **Unmerge em 1 clique (`UnmergeHiddenOriginals`):** Restaura todos os originais ocultos e remove os atores HISM gerados em uma única transação desfazível.
4. **Create from Selection *(no Recipe Baker)*:** Transforma diretamente os atores de Static Mesh selecionados em uma `USwiftMergeRecipe` centralizada no pivô.

---

## Montador modular em runtime (`USwiftModularMergeComponent`) e Multiplayer

O **`USwiftModularMergeComponent`** (`SwiftMergeRuntime`) monta peças modulares de `USkeletalMesh` em runtime com replicação autoritativa no servidor, cache compartilhado de VRAM no mundo e reconstruções limitadas por orçamento de quadro:

```cpp
// Atualizações de slot autoritativas no servidor (replicadas para todos os clientes via OnRep_Parts)
ModularMerge->SetPartBySlot(TEXT("Body"), BaseBodyMesh, {});
ModularMerge->SetPartBySlot(TEXT("Helmet"), SteelHelmetMesh, { GoldTrimMaterial });
ModularMerge->SetPartBySlot(TEXT("Backpack"), PackMesh, {}, TEXT("spine_03"));

ModularMerge->RemovePartBySlot(TEXT("Helmet"));
ModularMerge->ApplySkeletalRecipe(KnightLoadoutRecipe);
ModularMerge->OnMergeCompleted.AddDynamic(this, &AMyCharacter::OnCharacterMerged);
```

### Destaques de runtime

- **Cache LRU compartilhado no mundo (`USwiftMergeCacheSubsystem`):** `bUseSharedCache = true`, `MaxCacheEntries = 64`. Loadouts idênticos entre NPCs compartilham **1 `USkeletalMesh` mesclada na VRAM**.
- **Orçamento de reconstrução por quadro:** `bUseFrameBudget = true`, `MaxRebuildsPerFrame = 2`. Spawns em massa de NPCs são escoados suavemente ao longo dos ticks na Game Thread sem engasgos.
- **Proteção na replicação:** Limite de `MaxReplicatedParts = 64` e deduplicação no-op via `FSwiftMergePart::operator==`.
- **Caminho rápido em Dedicated Server:** `bSkipMeshMergeOnDedicatedServer = true` pula o merge de malha na GPU mantendo o esqueleto base e o `UPhysicsAsset`.
- **Escalabilidade e acessórios em sockets:** `StripTopLODs` limitado com segurança contra o `LODRenderData` compilado, além de componentes filhos gerenciados com `AttachSocket` + `RelativeTransform` para acessórios rígidos.
- **Desmontagem segura:** `EndPlay` / `OnUnregister` cancela timers pendentes, remove reconstruções da fila de orçamento e destrói componentes filhos gerenciados.

---

## Políticas explícitas de Morph Target e Chaos Cloth

O `FSkeletalMeshMerge` da Unreal não preserva Morph Targets nem Chaos Cloth. O `USwiftModularMergeComponent` inspeciona cada peça elegível ao merge (`GetMorphTargets()` e `HasActiveClothingAssets() || GetMeshClothingAssets()`) e aplica políticas explícitas:

| Propriedade de política | Opção | Comportamento |
| --- | --- | --- |
| `MorphPolicy` / `ClothPolicy` | **`RejectMerge`** *(padrão)* | Falha explicitamente com um `LastError` claro e `OnMergeCompleted(false, ...)`. |
| `MorphPolicy` / `ClothPolicy` | **`FallbackToParts`** | **Fallback real em runtime:** define a Parte 0 como líder de pose em `TargetMeshComponent` e cria `USkeletalMeshComponent`s seguidores gerenciados via **`SetLeaderPoseComponent(TargetMeshComponent)`**, preservando intactos tanto Morph Targets quanto Chaos Cloth (`RuntimeMode == FallbackParts`). |
| `MorphPolicy` / `ClothPolicy` | **`IgnoreMorphTargets`** / **`IgnoreClothing`** | Opt-in explícito para mesclar mesmo assim (registra um aviso de que morphs/cloth não serão preservados). |

---

## Commandlet de CI headless (`-run=SwiftMergeBake`)

```powershell
# Valida todas as receitas no CI sem modificar assets
UnrealEditor-Cmd.exe "<Path>\YourProject.uproject" `
  -run=SwiftMergeBake -AllRecipes -DryRun -FailOnWarning `
  -Report="<Path>\Saved\SwiftMergeBakeReport.md" `
  -NullRHI -Unattended -NoSplash -NoSound

# Refaz o bake de uma receita específica de Static Mesh em modo headless
UnrealEditor-Cmd.exe "<Path>\YourProject.uproject" `
  -run=SwiftMergeBake -Recipe="/Game/Recipes/DA_Props_Courtyard.DA_Props_Courtyard" `
  -NullRHI -Unattended -NoSplash -NoSound
```

| Parâmetro | Descrição |
| --- | --- |
| `-Recipe=/Game/Path/To/Asset` | Seleciona uma única `USwiftMergeRecipe`. |
| `-AllRecipes` | Varre o Asset Registry e processa todas as `USwiftMergeRecipe`. |
| `-DryRun` | Valida e planeja domínios sem gravar assets. |
| `-FailOnWarning` | Sai com código `1` se qualquer bake emitir avisos. |
| `-Report=<Path>` | Grava relatório em Markdown (o padrão é `Saved/SwiftMergeBakeReport.md`). |

Retorna **`0`** em validação/bake sem erros e **`1`** em caso de argumentos ausentes, erros de carregamento/validação/bake, falha ao gravar o relatório ou avisos sob `-FailOnWarning`.

---

## Testes automatizados

O Swift Merge inclui **14 testes de Unreal Automation** (`SwiftMerge.*`, exclusivos do editor — zero classes de teste em Shipping):

```powershell
UnrealEditor-Cmd.exe "<Path>\YourProject.uproject" `
  -ExecCmds="Automation RunTests SwiftMerge;Quit" `
  -NullRHI -Unattended -NoSplash -NoSound -StdOut -FullStdOutLogOutput
```

---

## Limitações conhecidas (1.0.0)

- Bakes de Static Mesh multidomínio geram uma Static Mesh por domínio (`_Opaque`, `_Masked`, `_Translucent`, etc.) em vez de forçar blend modes incompatíveis no mesmo atlas.
- Merges esqueléticos rodam na Game Thread usando o cache LRU compartilhado de `USwiftMergeCacheSubsystem` e o orçamento de reconstrução por quadro em vez de alocação insegura de `UObject` em background.
- O bake de materiais/atlas é exclusivo do editor/CI; o runtime foca na montagem esquelética e no fallback via `LeaderPose`.
- Nunca faz commit automático no controle de versão.

---

## Suporte

Use a página do produto na Fab ou [amarante.dev](https://www.amarante.dev/) para reportar problemas. Inclua a versão do Unreal Engine, a plataforma alvo, o provedor de controle de versão e o relatório `Saved/SwiftMergeBakeReport.md` exportado, se aplicável.

## Licença

O Swift Merge é distribuído sob a **Fab Standard License**. Veja `LICENSE.txt` no plugin e os termos completos em <https://www.fab.com/legal>.

## Privacidade

O Swift Merge não coleta telemetria e não faz requisições de rede próprias. Todo o bake, roteamento e montagem em runtime rodam localmente; as operações de controle de versão passam exclusivamente pelo provedor configurado no seu projeto Unreal Engine.

## Histórico de alterações

### 1.0.0

- Lançamento inicial na Fab para Unreal Engine 5.5+ (`SwiftMergeRuntime` + `SwiftMergeEditor`).
- Pipeline não destrutivo de `USwiftMergeRecipe` com separação por domínio de shader, calibração de canais de normais BC5 e ORM linear, Dry Run, backups e controle de versão fail-closed.
- Scene Router (`HISM` vs `MeshMerge` vs `KeepNanite` vs `RuntimeAssembler`) com HISM desfazível e `Unmerge / Restore` em 1 clique.
- `USwiftModularMergeComponent` replicado com cache LRU compartilhado `USwiftMergeCacheSubsystem`, orçamento de reconstrução por quadro, políticas explícitas de Morph/Cloth (`FallbackToParts` via `LeaderPose`) e commandlet de CI headless `-run=SwiftMergeBake`.
