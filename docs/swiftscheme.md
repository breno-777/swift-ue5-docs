# Swift Scheme

**Version 1.0** - **License:** Fab Standard License (see `LICENSE.txt`)

> **Save the nodes you keep rebuilding.** Swift Scheme captures any graph selection as a reusable, versionable scheme, previews it before insertion, and puts it back with one click or one drag.

Swift Scheme is an **editor-only** plugin for **Unreal Engine 5.6, 5.7, and 5.8** on Windows. It stores node selections as T3D payloads with metadata and a vector preview, then inserts them into Blueprint graphs through the engine's own import path.

- Plugin type: Editor
- Loading phase: `Default`
- Module: `SwiftScheme`
- UI: Swift Suite hub (`SortOrder = 7`) + `Window > Swift Scheme` + `Window > Graph Editor > Swift Scheme Palette` + node/pin context menus + Blueprint action menu
- Data: `Saved/SwiftScheme/Library/` (personal) and a configurable team folder of `.swiftscheme` ZIP containers

---

## Requirements

- Unreal Engine **5.6**, **5.7**, or **5.8** (Windows editor).
- Editor-only: nothing is cooked into shipping builds.
- Source control is optional and is not required for Lotes 1-3.

## Installation

### From Fab

1. Get Swift Scheme from Fab and add it to your library.
2. Install it for your engine version, or add it to your project from the Fab plugin inside the editor.
3. Open your project and enable **Swift Scheme** in **Edit > Plugins**.
4. Restart the editor.

### From source

1. Copy the `SwiftScheme` folder into `<YourProject>/Plugins/`.
2. Enable **Swift Scheme** in **Edit > Plugins** and restart the editor.
3. Build the editor target if prompted.

## Opening Swift Scheme

- **Window > Swift Scheme** opens the full library.
- **Window > Graph Editor > Swift Scheme Palette** opens the compact search-and-drag palette.
- Right-click a node or pin and open **Swift Scheme**.
- In a Blueprint graph, open **Actions for this Blueprint** to find one entry per saved scheme under **Swift Scheme**.

## Quick start

1. Select the nodes you want to reuse in a Blueprint graph.
2. Right-click > **Swift Scheme > Save Selected Nodes as Scheme...**.
3. Enter a name, description, tags, and author; choose **Personal** or **Team**.
4. Insert the scheme in any of these ways:
   - Select it in the library and click **Insert into Active Blueprint**.
   - Right-click a node or pin > **Swift Scheme > Insert Scheme**.
   - Drag a row from the library or palette into the graph.
   - Pick it from **Actions for this Blueprint > Swift Scheme**.
5. To change metadata, select the scheme and click **Edit...**. The ID and payload stay the same.
6. To rewrite an existing scheme, select the new nodes and use **Swift Scheme > Replace Existing Scheme...**. The name, description, tags, and author are preserved.

## The library tab

The tab uses a 70/30 layout: scheme list on the left, preview and metadata on the right.

- **KPIs:** total entries, team entries, variables, and last capture date.
- **Filters:** personal/team, graph kind, and only-with-variables.
- **Search:** name, description, tags, and source asset.
- **Actions:** capture, insert, import, export, refresh, edit, and delete.
- **Preview:** nodes, comments, pins, wires, titles, and colors painted with Unreal's graph brushes.

Team containers are read-only in the UI until Lote 4. Source Control preflight and team publishing are planned for that lote.

## The palette

**Window > Graph Editor > Swift Scheme Palette** opens a small list with a search box and nothing else. It is meant to stay docked next to a graph:

- Type to filter by name, description, tags, or source asset.
- Drag any row into an open graph panel to insert it at the drop position.
- The row tooltip shows the full description and graph kind.
- The list refreshes automatically after save, import, edit, or delete.

A floating card follows the mouse during the drag and shows the scheme name and graph kind.

## Insert behavior

Insertion is more than a text paste:

- Preflight blocks PIE, read-only graphs, invalid payloads, and incompatible schemas before any mutation.
- Variables are synthesized before the T3D import.
- Imported nodes receive unique GUIDs.
- Duplicate events are removed; an enabled existing event is kept.
- Boundary pins are auto-wired only when the match is unambiguous and the target input is free.
- The whole operation is one undo transaction.
- Only Blueprint graphs support direct insertion. Material, Animation, Niagara, Sound Cue, Behavior Tree, PCG, and (5.8+) State Tree graphs use **Copy T3D Payload** plus the editor's own paste command.

## Storage and containers

A personal scheme is a folder under `Saved/SwiftScheme/Library/<guid>/` with:

- `entry.json` - metadata, variables, checksum, and summary.
- `payload.t3d` - the captured graph text.
- `preview.json` - node rectangles, titles, colors, pins, and wires.

A team scheme is a `.swiftscheme` ZIP with exactly those three root files. Containers reject traversal paths, duplicate entries, more than three entries, and files over 8 MB.

The team folder is configured in **Project Settings > Plugins > Swift Scheme**. It can be project-relative or absolute.

## Preview

The preview is **schematic**, not a live graph render. It is built once at capture time and painted with no UObject access:

- Node bodies, title spills, gloss, and pin sockets use Unreal's own graph brushes.
- Fonts scale with the preview zoom.
- Wires have a dark backing stroke and a colored core.
- Comments, titles, and a subtle graph grid are included.

Node sizes and pin rows are approximated when the engine has not measured them yet.

## Limits

- Empty-canvas right-click cannot be extended by the engine. Use the Blueprint action menu, node/pin menus, the library tab, the palette, or drag-and-drop.
- Direct insertion is Blueprint-only. Other graph kinds use the clipboard path described above.
- Source Control preflight and team publishing are not wired yet (Lote 4).
- Preview paint budget is a manual validation target, not a CI gate.

## Supported engines and packaging

- Source builds and `RunUAT BuildPlugin -StrictIncludes -Rocket` pass on UE **5.5**, **5.6**, **5.7**, and **5.8**.
- Fab source packages are produced for the latest three: **5.6**, **5.7**, and **5.8**, each with its own `EngineVersion`.

| Engine | Fab source package |
| --- | --- |
| 5.6 | `SwiftScheme_1.0.0_UE5.6_Fab.zip` |
| 5.7 | `SwiftScheme_1.0.0_UE5.7_Fab.zip` |
| 5.8 | `SwiftScheme_1.0.0_UE5.8_Fab.zip` |
- Each ZIP contains `Source/`, `Config/FilterPlugin.ini`, `Resources/`, `Docs/`, `README.md`, `CHANGELOG.md`, `LICENSE.txt`, and `SwiftScheme.uplugin`.
- No `Binaries`, `Intermediate`, or `Saved` folders are shipped.

## Support

- Documentation and issues: [github.com/breno-777/swift-ue5-docs](https://github.com/breno-777/swift-ue5-docs)
- Fab seller page: [fab.com/sellers/Breno Amarante](https://www.fab.com/sellers/Breno%20Amarante)
- Publisher: [amarante.dev](https://www.amarante.dev/)
