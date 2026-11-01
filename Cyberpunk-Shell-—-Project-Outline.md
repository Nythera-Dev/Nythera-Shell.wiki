# Cyberpunk Shell: Project Outline

> Working title only. The final name is undecided.

## Goal

Explore a fork of Noctalia v5 that gives Umbriel a distinctive cyberpunk visual identity while retaining Noctalia's efficient native shell foundation and the parts of its existing behavior that remain useful.

The attached concept image is a visual reference for mood and treatment, not a specification. It does not require its exact layout, particular widgets, desktop widgets, panels, or applications to be recreated.

## North star

Make the shell feel like one coherent cyberpunk interface: intentional visual hierarchy, expressive color and materials, purposeful motion, and a consistent treatment across the shell surfaces that are actually used.

## Design direction to define

- **Visual language:** palette, typography, iconography, geometry, borders, translucency, glow, highlights, and depth.
- **Motion:** transitions, reveals, workspace changes, and feedback; motion should clarify state and feel deliberate.
- **Surface coverage:** decide which existing Noctalia surfaces matter for this setup instead of assuming every surface needs a redesign.
- **Readability:** maintain clear contrast, legible text, predictable focus, and usable controls within the visual treatment.

## Project goals

- Build a cohesive visual system rather than a collection of unrelated effects.
- Make animations and effects feel integrated with the interface and responsive to interaction.
- Preserve multi-monitor behavior and Umbriel integration.
- Keep resource use measurable and appropriate for a four-monitor desktop; track system RAM, VRAM, and rendering behavior as the design evolves.
- Keep the project name, exact palette, and final surface list open until the direction is better defined.

## Non-goals

- Recreate the reference image literally.
- Assume desktop widgets or any specific set of widgets are part of the design.
- Replace Umbriel's compositor responsibilities or recreate standalone applications inside the shell.

## Technical direction to investigate

- Start from Noctalia v5's native Wayland, scene-graph, UI-control, and rendering architecture.
- Use configuration, palettes, and plugins where they can produce the desired result cleanly.
- Change Noctalia-owned UI controls, surfaces, animation behavior, or rendering where the plugin API cannot express the visual design.
- Keep upstream history available so future upstream changes can be evaluated and merged selectively.

## Initial exploration sequence

1. Define the visual principles and a small set of reference details that matter most.
2. Map those principles to Noctalia's shared style, controls, surfaces, animation system, and render backend.
3. Choose one representative shell surface to establish the visual language.
4. Evaluate the result on the four-monitor Umbriel setup, including resource use and motion behavior.
5. Expand to other surfaces only where the visual system and workflow benefit.

## Open decisions

- Final project name.
- Palette and overall mood.
- Which shell surfaces should carry the new visual identity first.
- Which effects are essential and how they should behave when reduced motion is preferred.
- Resource and animation-performance targets.
- How closely to follow upstream Noctalia as the fork develops.
