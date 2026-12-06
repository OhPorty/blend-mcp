# MCP Server for Blender

A Blender 5.0+ extension that lets AI clients drive Blender through [MCP](https://modelcontextprotocol.io). The server runs inside Blender, so there's no separate program to run. Your client connects to it by URL.

- **Over the network:** it listens on the address and port you choose. That can be this computer only, or your local network, so a client on another machine can reach it.
- **Token protected:** clients must send a token, which is made for you. Web pages in your browser are refused, so a website can't control Blender.
- **Undo:** every change the AI makes is one undo step, so Ctrl+Z works on it.
- **No extra installs:** it uses only Blender's own Python.

## Install

1. **Allow online access.** In **Edit → Preferences → System**, turn on **Allow Online Access**. Blender needs it to download the extension and check for updates.
2. **Add this repository.** In **Preferences**, click the **Get Extensions** tab on the left (not Add-ons). At its top right, next to the search box, click **Repositories**. Click the **+** to the right of the list that opens, choose **Add Remote Repository** and paste this into the URL box:

   ```
   https://raw.githubusercontent.com/OhPorty/blend-mcp/main/index.json
   ```

3. **Install.** Search Get Extensions for **MCP Server** and click **Install**.
4. **Turn on update checks.** Open **Repositories** again, click this repository in the list and tick **Check for Updates on Startup**.

### Updating

With update checks on, Blender looks for a new version each time it starts. When it finds one, a box with a yellow icon at the top of the **MCP** sidebar tab says **Update available**, and an **Update** button appears in **Preferences → Get Extensions**. Press it, then restart Blender.

## Start the server

1. In the 3D View, press **N** to open the sidebar and click the **MCP** tab.
2. Press **Start MCP Server**.
3. Press **Copy Client Config** and paste the result into your MCP client's server list. It looks like this:

   ```json
   {
     "blender": {
       "type": "http",
       "url": "http://192.168.1.10:8770/mcp",
       "headers": { "Authorization": "Bearer <your token>" }
     }
   }
   ```

To start it automatically every time, tick **Start with Blender**.

### A client on another computer

Set **Address** to `0.0.0.0`. Blender then listens on your network, and the copied URL uses this computer's network address. The first time, Windows asks whether to let Blender through the firewall: allow it on **Private** networks. Keep **Require Token** on whenever the address isn't `127.0.0.1`.

## Settings

| Setting | Default | What it does |
|---|---|---|
| Address | `127.0.0.1` | Where it listens. `127.0.0.1` accepts this computer only; `0.0.0.0` also accepts your network |
| Port | `8770` | |
| Token | made for you | Copy it, or make a new one. Clients using the old token stop working |
| Require Token | on | |
| Allow Python Tool | on | Off hides `execute_python`, which can run any code on this computer |
| Start with Blender | off | |
| Tool Timeout | 120 s | How long a client waits for Blender. Renders and Python always get at least 10–15 minutes |
| Allowed Web Origins | empty | Only needed by browser-based clients that aren't on this computer |

## Tools

| Tool | What it does |
|---|---|
| `scene_info` | Summary of the file, scene, render settings, selection, collections and objects |
| `object_info` | One object in detail: transform, bounds, mesh counts, modifiers, materials and more |
| `list_data` | Lists materials, meshes, images, node groups, actions and other data |
| `create_object` | Adds mesh primitives, empties, cameras, lights and text |
| `set_transform` | Sets location, rotation (in degrees) and scale, absolute or relative |
| `delete_objects` | Deletes objects by name |
| `set_material` | Creates or edits a Principled BSDF material and assigns it |
| `select_objects` | Sets the selection and the active object |
| `set_frame` | Sets the current frame and the frame range |
| `undo` | Steps back through Blender's undo history |
| `save_file` | Saves the .blend, in place or to a new path |
| `viewport_screenshot` | Sends back an image of the 3D viewport as you see it |
| `render_image` | Renders through the camera and sends back the image |
| `execute_python` | Runs Python in Blender, for anything the other tools don't cover |
| `api_docs` | Looks up Blender's Python API in the running Blender, so names match your version |

## Technical details

- **Transport:** stateless Streamable HTTP at `/mcp`. Each POST gets a JSON reply, with no SSE stream or session ID.
- **Protocol versions:** 2024-11-05 to 2025-11-25.
- **Threading:** HTTP is handled on background threads, but every tool runs on Blender's main thread.
- **Compatibility:** tested on Blender 5.0 and 5.3.
