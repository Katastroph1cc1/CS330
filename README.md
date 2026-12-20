# CS 330: Computational Graphics and Visualization Portfolio

## Included Artifacts
- **3D Scene ZIP Folder** — Retro Computer Desk Scene (C++ / OpenGL)
- **Design Decisions Document**

---

## Portfolio Reflection

### 1. How do I approach designing software?
- **New design skills crafted:** Building the retro computer desk scene sharpened my spatial planning, composition, and lighting design skills. I learned how to break complex hardware—including a PC tower, CRT monitor, keyboard, joysticks, Game Boy, and connector box—down into six core primitives (planes, boxes, cylinders, tapered cylinders, spheres, and toruses). I also learned to balance seamless `1024x1024` textures (rustic wood and textured white drywall), custom Phong materials, and colored lighting so mood and contrast stay crisp without washing out geometry.
- **Design process followed:** I started by simplifying a real reference scene into basic geometric shapes and laying out each object's proportions, coordinates, and materials before building out shaders. From there, I designed the scene in layers—blocking out meshes, adding interactive camera controls, applying textures and materials, tuning custom lighting, and recording my choices in the Design Decisions document 
- **Applying these tactics in future work:** Simplifying complex visuals into modular building blocks, anchoring designs to concrete references early, and documenting decisions as I go carry straight into both general software architecture and 3D game development—especially when planning assets, environments, and feature systems before full implementation.

### 2. How do I approach developing programs?
- **New development strategies:** Working in C++ and OpenGL in Visual Studio pushed me to separate concerns cleanly: isolating scene assembly, `shaderManager.cpp` and `Utilities\shaders` GLSL pipelines (`fragmentShader.glsl`), and `ViewManager` (`viewmanager.h` / `viewmanager.cpp`) camera/input controls (WASD movement, mouse look, and `Escape` to exit), while troubleshooting runtime details like `bin/Debug` structure and `glew32.dll`. Leaning on *LearnOpenGL* also kept lighting math and texturing grounded in proven fundamentals rather than guesswork.
- **Role of iteration:** Iteration drove every visual improvement in this scene. Each milestone isolated a layer of the rendering pipeline, and during final polish—building on 60/60 Milestone Five feedback—I added the remaining reference objects, straightened the Game Boy and connector box alignments, and dialed in the final lighting pass (pairing a cool teal-blue left light, crimson-red right light, and dimmed neutral white front fill light across the drywall backdrop, then slightly darkening the overall scene to prevent washout).
- **How my code development evolved:** Early on, aligning basic shapes felt like the main hurdle—such as iterating on `scaleXYZ`, rotations, and positions for two `DrawPyramid4Mesh()` pyramids in `2-2_Assignment` and adjusting scaling on a 2K monitor in Module Three. By the time I wired up `ViewManager` in `4-2`, multi-light Phong shaders with four `LightSource` entries in `6-2_Assignment`, and the final desk scene, my process had shifted into structured build–inspect–refine cycles that keep code organized and documentation synced with the rendered result.

### 3. How can computer science help me in reaching my goals?
- **Educational pathway:** Computational graphics brings together 3D math, coordinate transformations, shader pipelines, lighting models, and C++ fundamentals. Those skills directly strengthen my foundation for upper-level Computer Science coursework at SNHU by proving I can debug and build systems below high-level framework abstractions.
- **Professional pathway:** I'm pursuing a career in software development and game development, and building a 3D scene from scratch in OpenGL gives me real insight into what engines like Unreal Engine handle under the hood. Understanding primitives, transforms, texture mapping, Phong reflectance, and GLSL fragment shaders translates directly to optimizing 3D assets, debugging rendering issues, crafting lighting in my own projects, and showing employers solid C++ engineering fundamentals.
