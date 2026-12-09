<p align="center"><img src="images/logo.png" width="96" alt="Step to SVG logo"></p>

# Step to SVG MCP server

Turn STEP and IGES CAD models into SVG, PDF and DXF line drawings with hidden lines removed, from Claude,
Cursor or any other MCP client.

The server ships inside the [Step to SVG Pro](https://steptosvg.com/pro.html) desktop app (Windows; Mac beta).
This repository holds the documentation and setup examples only. The server's source code is not public.

![Drawings made by the MCP server from the sample models](images/drawings.png)

## What it does

- **Exact line drawings.** Hidden lines are removed from the CAD geometry itself (OpenCascade), not from a mesh.
  Tangent edges get their own style, and hidden edges can be shown dashed.
- **SVG, PDF and DXF.** PDF and DXF are at true scale in millimetres.
- **Whole folders at once.** Front, top, right and iso views of every model, or one sheet per model with every view.
- **Choose the parts.** Draw just the housing, or leave out the screws.
- **Rearranged assemblies.** Move or turn parts and save the result as a new STEP file.
- **App mode.** While the Step to SVG app is open, the assistant can move and snap parts, set the view and export
  with the app's own styles.
- **Private.** Everything runs on your computer, and your CAD files are never uploaded.

## Example prompts

- "Make SVG drawings, front and iso, of every STEP file in this folder."
- "Export the pump assembly as a DXF at true scale, without the screws."
- "Explode the lid upwards in the app and export the view as a PDF."

## Tools

| Tool | What it does |
| --- | --- |
| `model_info` | Reads a STEP or IGES file and lists its parts: names, counts, sizes and colours. |
| `export_drawing` | One standard view, or a `sheet` with front, top, right and iso, as SVG, PDF or DXF. Returns a PNG preview. |
| `export_views` | Batch export: several views of every model in the given files or folders. |
| `save_step` | Writes a new STEP file with parts moved or turned, or several files combined into one assembly. |
| `pro_status` | Shows whether this computer has a valid Step to SVG Pro key. |
| `app_state` | Lists the files and parts open in the app. *App open.* |
| `app_move_parts` | Moves or turns parts in the app, like its Move tool. Undo works. *App open.* |
| `app_snap_parts` | Slides parts along a direction until they touch another part. *App open.* |
| `app_reset_parts` | Puts parts back where the file has them. *App open.* |
| `app_view` | Sets a standard, saved or exploded view, and what is shown. *App open.* |
| `app_actions` | Runs the app's own actions, the same ones its AI panel uses. *App open.* |
| `app_export` | Exports what the app shows, with the app's own styles. *App open.* |
| `app_save_step` | Saves the arranged assembly from the app as a new STEP file. *App open.* |

Transport: stdio, local.

## Setup

1. Install the Step to SVG desktop app from [steptosvg.com/pro.html](https://steptosvg.com/pro.html) and sign in
   with a Pro account. There is a 7-day free trial.
2. In the app, open **Settings > AI assistants (MCP)**.
3. Choose one:
   - **Copy terminal command** for Claude Code and other terminal assistants. Paste it in a terminal and press Enter.
   - **Copy MCP config (JSON)** for Claude Desktop (Settings > Developer > Edit Config), Cursor (Settings > MCP) and
     other apps. Paste it into the app's MCP settings and restart the app.

The copied setup always has the right paths for your computer. For reference, the files in [examples/](examples/)
show the shape:

- Windows: [claude-desktop-windows.json](examples/claude-desktop-windows.json). The app rewrites
  `%LOCALAPPDATA%\StepToSVG\step-to-svg-mcp.cmd` at every start, so the setup keeps working after updates.
- Mac beta: [claude-desktop-mac.json](examples/claude-desktop-mac.json), if the app is in Applications.

Claude Code, in one line (Windows):

```
claude mcp add --scope user step-to-svg -- cmd /c "%LOCALAPPDATA%\StepToSVG\step-to-svg-mcp.cmd"
```

Drawings are saved where you ask. Without a folder, they go to the **Drawings folder** set in the app, or next to
the model.

## Pricing

The MCP server needs Step to SVG Pro: €9.99 a month, €80 a year, or a €100 licence paid once (US prices in
dollars). 7-day free trial. See [steptosvg.com/pro.html](https://steptosvg.com/pro.html) for current prices and
offers.

## Links

- Website: https://steptosvg.com/
- Help: https://steptosvg.com/help.html#mcp
- Announcement: https://steptosvg.com/blog/step-to-svg-1-9.html
- Compare with other tools: https://steptosvg.com/compare.html
- Contact: info@project-timeline.com

![Step to SVG Pro page about the MCP server](images/pro-page.png)

Step to SVG is made by LineForge.
