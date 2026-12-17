# Excalidraw library for software architecture

Shapes for architecture drawings that [Excalidraw](https://excalidraw.com) doesn't
have by default. Each one has its own outline, so a drawing can be read without
knowing the technical terms.

The library is one file: `software-architecture.excalidrawlib`.

## Shapes

| Shape | Looks like | Use it for |
|---|---|---|
| Actor | A person with a rectangular body | A user or a role |
| Document | A page | One document |
| Documents | A stack of pages | Several documents |
| Database | A cylinder | A database |
| Microservice | A hexagon | A service in your own system |
| External system | A gear | A system someone else runs |
| Cache | A memory chip | A cache |
| Queue | A horizontal tube | A message queue |
| Event bus | A wide double arrow | Events that several services listen to |

For a frontend, web or mobile, use a plain rectangle.

## Where it works

The file uses Excalidraw's own library format, so it can be used in any version of
Excalidraw that can open a library file, for example:

- VS Code, with the [Excalidraw extension](https://marketplace.visualstudio.com/items?itemName=pomdtr.excalidraw-editor)
- Obsidian on desktop, with the [Excalidraw plugin](https://github.com/zsviczian/obsidian-excalidraw-plugin)
- [excalidraw.com](https://excalidraw.com) in the browser

## Install

1. Download `software-architecture.excalidrawlib`.
2. Open the library panel in Excalidraw.
3. Choose **Open** in the panel's menu and select the file.

Excalidraw keeps its own copy of the library. To get a newer version of the file,
choose **Reset library** and open the file again. Resetting removes everything in
your library, so export any other shapes you want to keep first.

## Use

- Click a shape in the library, or drag it onto the canvas.
- Double-click the label to change it.
- Resizing a shape also scales its label, because the shape is a group. To set the
  font size back, select the shape and pick a size under **Font size**.

## How the shapes are made

The shapes are drawn in Excalidraw with its ordinary tools, in the same hand-drawn
style as the built-in shapes. Each one has three parts:

1. **The drawing:** lines, and for some shapes ellipses, that make up the figure.
2. **A rectangle for the text.** In most shapes it is transparent and lies inside
   the figure. In the actor and the cache it is visible, as the body and the chip.
3. **The label,** bound to the rectangle, so it stays centred and wraps inside it.

The parts are grouped, so the shape moves as one.

### Add a shape

1. Draw the figure.
2. Draw a rectangle over the area where the text should be.
3. Make the rectangle's stroke and background transparent, unless it is part of the
   figure.
4. Select the rectangle, press Enter and type a placeholder name.
5. Centre the text horizontally and vertically.
6. Select everything and group it with Cmd+G (Ctrl+G on Windows and Linux).
7. Add the group to the library, then export the library to
   `software-architecture.excalidrawlib`.
