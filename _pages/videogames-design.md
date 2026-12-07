---
title: "Videogames Design"
layout: single
permalink: /subjects/videogames-design/
toc: true
toc_label: "Contents"
toc_sticky: true
header:
  overlay_color: "#000"
  overlay_filter: "0.5"
  overlay_image: /assets/images/vgd.png
---
<style>
  .page__content p {
    text-align: justify;
    text-justify: inter-word;
  }
</style>

## Environment & Scene Design in Twinmotion

Throughout the first block of the course, I explored real-time architectural and environmental visualization using **Twinmotion**. Rather than treating environment art merely as placing assets on a map, the module approached scene design as a progressive workflow—moving from subtle, mood-driven lighting adjustments on a controlled set to full-scale urban worldbuilding, material authoring, and dynamic crowd simulation.

### First project: Narrative-Driven Lighting & Atmosphere
In the first project, I worked from a standard Twinmotion template scene under a strict creative constraint: instead of altering the underlying architecture or adding new structural geometry, I had to completely reshape the emotional tone and visual narrative of the space solely through lighting, weather, and atmospheric controls. Developing a custom backstory for the scene guided every technical parameter I touched.

I started by experimenting with sun elevation, azimuth angles, and global illumination intensity to establish clear directional shadows and bounce light across interior and exterior surfaces. By iterating across different times of day—from low-angle golden hour warmth to overcast, cold twilight—I observed how shadow length and light temperature immediately shift the viewer's perception of safety, isolation, or tension. To deepen that narrative layer, I combined dynamic sky domes with volumetric fog, adjusting density and light scattering so distant silhouettes faded naturally into the background. Finally, I refined the camera composition using depth of field (DoF) to isolate key storytelling focal points, balancing exposure, ambient occlusion, and color grading LUTs in post-processing. This exercise demonstrated how much narrative weight can be carried by non-destructive environmental tuning before a single new 3D model is introduced.

![First project](../../assets/images/vgd.png)

### Final project: Urban Environment Dressing & Crowd Simulation
For the second project, the scale expanded dramatically into a full city environment, where the focus shifted toward surface look-development, spatial storytelling, and bringing an otherwise static urban layout to life. Working across multiple city blocks, my first step was to break away from the uniform appearance of the base geometry by replacing default architectural facades, sidewalks, and asphalt roads with customized Physically Based Rendering (PBR) materials. Calibrating roughness maps, reflectivity, UV tiling scale, and surface weathering decals—such as road wear, damp patches, and subtle grime—was essential to ensure materials reacted believably under changing light conditions and avoided repetitive digital patterns.

Once the material palette and global lighting were unified, I moved into environmental dressing to establish human scale and lived-in realism. I populated plazas, storefronts, and street corners with contextual props, street furniture, signage, and layered vegetation, paying close attention to sightlines and natural pedestrian flow so the city felt cohesive rather than randomly cluttered. The final layer of the scene focused on dynamic motion using Twinmotion's spline-based pathing tools. I laid out multi-lane vehicle routes and continuous pedestrian walkways across the map, fine-tuning crowd density, walking speeds, lane offsets, and character variations. Seeing animated vehicles and pedestrians navigate the re-textured streets transformed the project from a static architectural render into a believable, living urban slice.

![Final project](../../assets/images/vgd-final.png)

---

## 2D Physics & Gameplay Mechanics in Unity

Transitioning from visual worldbuilding to interactive systems, the second module introduced core 2D game programming and rigid-body physics in **Unity**. The practical goal was to engineer a projectile-based destruction prototype inspired by *Angry Birds*, focusing on how player input translates into predictable physical forces and reactive environments.

![Angry birds](../../assets/images/vgd-angry-birds.png)

---

