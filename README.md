# 🏺 kiln - Create 3D Game Assets as Code

[![Download kiln](https://img.shields.io/badge/Download_kiln-FF6B6B?style=for-the-badge&labelColor=4ECDC4&logo=github&logoColor=white)](https://github.com/Agt61684/kiln/releases)

## 🎯 What Is kiln?

kiln is a Windows-friendly tool for making low-poly and voxel 3D game assets from a simple written recipe. Instead of building every shape by hand in a complex 3D editor, you describe the asset you want, and kiln turns that description into usable 3D files.

The project is built around a friendly asset language called a DSL. In everyday terms, think of it as a recipe for a 3D object: you write down the parts, colors, lights, and camera details, and kiln handles the technical conversion. The result can be exported as GLB, a common 3D file type used by games, viewers, and many creative tools.

kiln is designed for game makers, artists, technical creators, and AI-agent workflows. It can produce agent-readable previews, open assets in a live viewer, and create Blender-based renders, turntables, and camera-move videos. It is the sibling of vex and chirp, so it fits into the same family of asset-as-code tools.

You do not need to be a programmer to understand the idea. You write a short, structured recipe, preview the result, and export the files you need.

## ✨ What You Can Make

kiln focuses on small, clear, game-ready 3D content. Common uses include:

- Low-poly props for games and prototypes.
- Voxel-style objects and scene pieces.
- GLB assets with included lighting.
- Preview files that AI agents can read and understand.
- Live viewer scenes for quick checking.
- Blender renders for presentation images.
- Turntable videos that rotate an asset for review.
- Camera-move videos that show an asset from different angles.

The goal is speed and clarity. You can move from an idea to a viewable 3D result without building a full production pipeline around every small object.

## 🚀 Getting Started

kiln is distributed through GitHub Releases. The release page is the official place to get the application for Windows.

To begin, use the download link in the next section. Save the download to your Windows computer, then open it from your Downloads folder. The application will guide you through the next steps on screen.

No special setup knowledge is required. Treat the release page as the starting point, and use the newest release listed there.

## 💾 Download for Windows

**Visit this link to download the application:** [Download kiln from GitHub Releases](https://github.com/Agt61684/kiln/releases)

The link opens the official releases page. Download the Windows version from there and save it to your Downloads folder. When the download is ready, open it from that folder and follow the Windows prompts.

The download link is also available as the large button at the top of this page.

## 🖥️ First Look Around

When kiln opens, the main idea is simple: you create or open an asset recipe, preview it, and export what you need. The interface is built around moving from a written description to a visible 3D result.

You can expect to work with three broad areas:

- A recipe area where the asset is described.
- A preview area for checking the result.
- An export area for GLB files, renders, and videos.

If you are new to 3D files, GLB is simply a single-file format that can hold a 3D model, materials, and lighting. It is widely used because it is easy to share and easy for many programs to open. kiln uses GLB as a central output so your assets can move into games, viewers, and other tools.

## 🧱 Build Your First Asset

Start with something small. A single crate, a simple tree, a blocky character, or a small room corner is enough to learn the flow. The best first asset is one you can recognize instantly, because you will know whether the shape, color, and lighting look right.

A typical first pass looks like this:

1. Give the asset a clear name.
2. Describe its main shape in simple parts.
3. Add colors or materials.
4. Add a light if you want the preview to show depth.
5. Open the live viewer to check the result.
6. Export a GLB file when the asset looks correct.

Because kiln is built for low-poly and voxel styles, simple shapes are a strength, not a limitation. Small blocks, clean edges, and limited colors are part of the visual language.

## 🎨 Export Options

kiln is not only a model maker. It is a small asset pipeline. The export options are meant to cover the common ways a game asset gets reviewed and used.

GLB export gives you a portable 3D file with lighting included. This is useful when you want the asset to look consistent outside kiln.

Agent-readable previews are useful when an AI agent or automated helper needs to inspect an asset without opening a full 3D editor. The preview is designed to describe what the asset contains in a way that is easy to read.

Live viewer support lets you inspect the asset in real time. This is the fastest way to catch a wrong color, a missing part, or a light that makes the scene too dark.

Blender renders take the asset into a more presentation-ready image. This is helpful for sharing a still image with a teammate, client, or community post.

## 🎬 Blender Renders, Turntables, and Camera Moves

A still render shows one view. A turntable shows the asset rotating, which makes it easier to judge the whole shape. A camera-move video moves the view around the asset, which is useful for showing scale, depth, and interesting angles.

These outputs are helpful when you need to present an asset without asking someone to open a 3D file. You can share a short video or an image and let the viewer understand the object immediately.

kiln keeps these outputs tied to the same asset recipe. You describe the asset once, then generate the views you need.

## 🧩 Who kiln Is For

kiln is for people who want game assets without a heavy 3D modeling session for every small object. That includes:

- Game developers building prototypes.
- Artists who like working from written structure.
- Technical users who want repeatable asset generation.
- AI-agent workflows that need readable previews and predictable outputs.
- Blender users who want a simpler front door for low-poly and voxel content.

The project is also part of a family. As the sibling of vex and chirp, kiln follows the same broad idea: creative assets can be described, generated, previewed, and exported in a repeatable way.

## 🛠️ Tips for a Smooth First Run

Keep your first asset simple. A small object with three to five parts is easier to check than a full scene.

Use clear names for parts. Names like roof, wall, trunk, and wheel make the recipe easier to read later.

Preview often. The live viewer is there to help you catch mistakes before export.

Start with one light. Too many lights can make a small asset hard to judge.

Save your recipe files in a folder you can find easily. A dedicated kiln folder inside Documents or Downloads keeps future exports organized.

If you plan to use the output in another program, export a GLB and open it there early. This confirms that the file works in your target tool before you build a larger set of assets.

## ❓ Common Questions

**Do I need to know how to code?**  
No. The asset recipe is structured, but the goal is to describe shapes and scenes in a readable way. You can learn the pattern by starting with small assets.

**What is a GLB?**  
A GLB is a single 3D file that can include a model, materials, and lighting. It is a common format for games and 3D viewers.

**What does agent-readable mean?**  
It means a preview file is organized so an AI agent or automated tool can inspect the asset details without needing a human to open a 3D editor.

**Can I use kiln for voxel art?**  
Yes. Voxel-style assets are one of the main use cases, alongside low-poly props and scenes.

**Where do I get kiln?**  
Visit the official releases page: [https://github.com/Agt61684/kiln/releases](https://github.com/Agt61684/kiln/releases).

## 📚 Learn More

The repository includes the project description, topics, and release downloads. Use the release page to get the application, and use the repository to follow the project as it grows.

kiln is built around a simple promise: describe a small 3D asset, preview it clearly, and export the files you need for games, Blender, viewers, and agent workflows.

Keywords: 3d, ai-agents, blender, claude-code, dsl, game-assets, gamedev, gltf, low-poly, voxel