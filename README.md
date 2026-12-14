# Vulkan Renderer

A real-time 3D renderer built from scratch in modern **C++23** on the **Vulkan 1.4** API. It is a **deferred renderer** with **physically based (PBR) lighting**: a geometry pass writes a G-buffer, and a full-screen lighting pass shades it with a Cook-Torrance BRDF. Scenes are loaded from **glTF** files with cooked **KTX2** textures and listed in a JSON config. A live debug UI lets you adjust the lights and view each G-buffer channel.

> A graphics-programming passion project. The goal is to understand the API end to end (explicit synchronization, memory management, descriptor layouts and the shading math) without relying on an engine.

## Screenshot

![Screenshot](docs/img2.png)

## Features

**Deferred rendering**
- A **geometry pass** writes to a G-buffer with three render targets:
  - world-space position (`RGBA16F`)
  - normal + metallic in the alpha channel (`RGBA16F`)
  - albedo + roughness in the alpha channel (`RGBA8`)
- A **lighting pass** draws one full-screen triangle (no vertex buffer) and reads the G-buffer
- The G-buffer is rebuilt automatically when the window is resized
- Built on **dynamic rendering** and **synchronization2**, so there are no render pass or framebuffer objects

**PBR lighting**
- Metallic/roughness workflow using a **Cook-Torrance BRDF**:
  - GGX normal distribution
  - Smith/Schlick-GGX geometry term
  - Fresnel-Schlick
- Up to 4 coloured point lights with inverse-square falloff, plus a constant ambient term
- **Reinhard** tone mapping
- The earlier **Blinn-Phong** model is kept as a selectable mode for comparison
- Point lights are drawn as camera-facing **billboard gizmos** (one instanced draw), tinted with the light's colour and intensity

**Materials & assets**
- **glTF 2.0** loading through **tinygltf**:
  - walks the full node hierarchy and keeps each node's transform
  - draws per primitive
  - one material descriptor set per material
- glTF material inputs:
  - base colour texture and factor
  - normal map with normal scale
  - metallic/roughness texture and factors
  - occlusion and emissive textures are bound but not yet used in shading
- Built-in 1×1 fallback textures (white, black, flat normal) for materials without textures, plus a default material for primitives that have none
- **MikkTSpace** tangent generation when a mesh has UVs but no tangents
- **KTX2** textures with mipmaps, uploaded through KTX-Software
- Models and scene objects are listed in `config/models.json`

**Engine architecture**
- Uses the **Vulkan-Hpp RAII** bindings, so resources are released automatically
- **vk-bootstrap** sets up the instance, device and swapchain
- **Vulkan Memory Allocator (VMA)** handles every buffer and image allocation
- Utility code is split into namespaces: `vkutil` (images, buffers, textures, one-off commands) and `mikkutil` (tangents)
- Each `Model` owns its own vertex/index buffers, textures, materials and draw list
- Descriptor sets, each with its own layout:
  - global (camera)
  - material (5 PBR texture slots)
  - G-buffer + lighting
  - billboard
- A descriptor allocator that grows its pool on demand, with `DescriptorSetLayoutBuilder` and `DescriptorWriter` helpers
- Push constants carry the model matrix, normal matrix and material factors for each draw, and the debug view mode
- Two frames in flight, with explicit semaphore/fence synchronization
- Camera movement uses delta time, so its speed does not depend on frame rate
- **SDL3** for the window and input
- **Dear ImGui** for the debug UI

**Shaders**
- Written in **Slang** and compiled to SPIR-V as part of the CMake build
- Split into `geometry`, `lighting` and `billboard`, with shared structs and BRDF functions in `common.slang`

**Tooling**
- `utils/gltf_to_ktx2.py` converts every texture referenced by a `.gltf` to KTX2:
  - generates mipmaps
  - uses the correct sRGB or linear transfer function for each texture
  - rewrites the glTF to reference the new files through `KHR_texture_basisu`

## Tech stack

| Area | Library |
|------|---------|
| Graphics API | Vulkan 1.4 (Vulkan-Hpp RAII, dynamic rendering, synchronization2) |
| Device/swapchain setup | vk-bootstrap |
| GPU memory | VulkanMemoryAllocator (VMA) |
| Windowing & input | SDL3 |
| UI | Dear ImGui |
| Shaders | Slang → SPIR-V |
| Textures | KTX-Software (KTX2), stb |
| Model loading | tinygltf |
| Scene config | nlohmann/json (bundled with tinygltf) |
| Tangents | MikkTSpace |
| Math | GLM |

## Building

**Requirements**
- A C++23 compiler
- CMake ≥ 4.0
- The [Vulkan SDK](https://vulkan.lunarg.com/), with the `VULKAN_SDK` environment variable set. CMake looks for `slangc` in `$VULKAN_SDK/Bin`.

**Clone with submodules.** All third-party dependencies are git submodules:

```bash
git clone --recurse-submodules https://github.com/archead/modern-vulkan-renderer
cd modern-vulkan-renderer
```

If you already cloned without `--recurse-submodules`:

```bash
git submodule update --init --recursive
```

**Configure and build:**

```bash
cmake -B build
cmake --build build
```

The build compiles the Slang shaders to SPIR-V automatically (`shaders/*.spv`).

> **Note:** This is an active learning project. The project root and the path to `config/models.json` are hardcoded to the author's machine in `Renderer::createGameObjects` (`src/Renderer.cpp`). Change them to match your checkout before running.

## Loading models

Add models to the scene in `config/models.json`. Each entry in `models` is a `.gltf` path relative to the project root. Each entry in `objects` creates one instance of a model:

```json
{
  "models": [
    "models\\fish\\BarramundiFish.gltf",
    "models\\sponza\\Sponza.gltf"
  ],
  "objects": [
    { "model": 0 },
    { "model": 1 }
  ]
}
```

The renderer loads **KTX2** textures only. For each image in the glTF it looks for a `.ktx2` file with the same name next to the source image. To create those files, run the converter script once per model (it needs KTX-Software ≥ 4.3 and Pillow):

```bash
python utils/gltf_to_ktx2.py models/fish/BarramundiFish.gltf -j 4
```

Options: `-o` sets the output path, `--resize none|mult4|pot`, `--keep-fallback` keeps the original images as a fallback, and `--ktx` points to the `ktx` executable.

## Controls

| Input | Action |
|-------|--------|
| `W` `A` `S` `D` | Move the camera |
| `Space` / `Left Ctrl` | Move up / down |
| Arrow keys | Look around (pitch / yaw) |
| `Q` | Quit |

**Debug menu (ImGui)**
- Colour, position and intensity for each of the 4 point lights
- Rotation for each scene object
- View mode: **Lit** (PBR), **Albedo**, **Normal**, **FragPos**, **Metallic**, **Roughness**, or **Blinn-Phong**

## Project layout

```
main.cpp                 Entry point
config/models.json       Scene config: models to load and objects to place
include/                 Headers (Renderer, Model, Camera, Types, Config,
                         DescriptorSets, DescriptorWriter, VkUtil, MikkUtil)
src/
  Renderer.cpp           Vulkan bootstrap, pipelines, G-buffer, lights, ImGui, main loop
  CommandBuffers.cpp     Deferred frame recording: geometry → lighting → gizmos → UI
  DescriptorSets.cpp     Descriptor layouts, pool, global/material/G-buffer sets
  DescriptorWriter.cpp   Helper for writing descriptor sets
  Model.cpp              glTF loading, node traversal, materials, vertex/index buffers
  Camera.cpp             Fly camera (view/projection, movement, rotation)
  VkUtil.cpp             vkutil:: image, buffer, texture and command helpers
  MikkUtil.cpp           mikkutil:: tangent generation
  Textures.cpp           Texture sampler
  UniformBuffers.cpp     Uniform buffer creation
  Allocator.cpp          VMA setup
  TODO.md                Working task list
shaders/
  common.slang           Shared structs + PBR BRDF functions
  geometry.slang         G-buffer pass
  lighting.slang         Full-screen PBR / debug-view lighting pass
  billboard.slang        Light gizmo billboards
utils/gltf_to_ktx2.py    glTF texture → KTX2 converter
models/, textures/       Sample assets (Sponza, DamagedHelmet, BarramundiFish, …)
thirdparty/              Dependencies (git submodules + MikkTSpace)
```

## Roadmap

- [x] Textured, lit meshes with normal mapping
- [x] Multi-light Blinn-Phong shading
- [x] Deferred rendering (G-buffer)
- [x] glTF node hierarchy + per-primitive materials
- [x] KTX2 texture pipeline + converter script
- [x] Load scenes from JSON config
- [x] PBR (Cook-Torrance) lighting with metallic/roughness in the G-buffer
- [ ] Occlusion + emissive maps
- [ ] RAII ownership for VMA buffers/images
- [ ] `.glb` and Basis Universal (`KHR_texture_basisu` transcoding) support
- [ ] Frustum culling and sorting draws by material
- [ ] Screen-space effects (SSAO, SSR)
- [ ] Shadow mapping

## Acknowledgements

Built on the open-source libraries listed above.
