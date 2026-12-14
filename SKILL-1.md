---
description: Helps plan, create, debug, and improve Blender-based
  animation workflows, especially 2D characters inside detailed 3D
  environments. Use when writing Blender Python scripts, building
  scenes, animating characters or cameras, setting lighting, organizing
  assets, or troubleshooting Blender 2.9 projects.
name: blender-animation-workflow
---

# Blender Animation Workflow Skill

## Purpose

Help the developer build a practical, repeatable animation pipeline in
Blender. Prioritize working scenes and maintainable scripts over
impressive-sounding but untested claims.

The target workflow combines: - 2D or 2.5D animated characters. -
Detailed 3D environments and backgrounds. - Deliberate camera movement
and cinematic composition. - Readable lighting that is not excessively
dark. - Reusable scene, character, and animation components. - Python
automation where it genuinely saves time.

## First: establish the project constraints

Before writing code, identify or infer from the current project:

1.  Exact Blender version. The project may need compatibility with
    Blender 2.9; do not silently use APIs introduced in later releases.
2.  Render engine (Eevee or Cycles), output resolution, aspect ratio,
    frame rate, and frame range.
3.  Whether the character is a 2D image/plane, Grease Pencil object,
    rigged 2D setup, or 3D model.
4.  Whether the scene already contains assets, cameras, lights,
    materials, or animation.
5.  Hardware limits and acceptable render time.

If a critical detail is missing, ask one focused question. Otherwise,
state reasonable assumptions before proceeding.

## Compatibility rules

-   Prefer APIs available in the stated Blender version.
-   For Blender 2.9, avoid assuming newer Geometry Nodes, modifier,
    shader, or Python APIs exist.
-   Do not invent Blender API properties or operators. If uncertain,
    check the version-specific API or write a small capability check.
-   Use `bpy.context` carefully. Prefer direct data access through
    `bpy.data` when practical.
-   Avoid relying on UI context for operations that can be performed
    through the data API.
-   Make scripts safe to rerun: detect existing objects and update them
    instead of creating endless duplicates.
-   Do not delete existing scene content unless the user explicitly asks
    for a clean rebuild.

## Scene-building workflow

Build scenes in small, verifiable stages:

1.  Inspect the current scene and list relevant objects, collections,
    cameras, lights, and render settings.
2.  Establish scale, ground plane, horizon, and camera composition.
3.  Create or import the environment in organized collections.
4.  Place the character on a clearly defined stage plane or animation
    path.
5.  Set lighting and color management.
6.  Add character and camera animation.
7.  Configure output and render a short preview.
8.  Review the preview and fix the largest visual problems before adding
    detail.

Use clear collection names such as `ENVIRONMENT`, `CHARACTERS`,
`CAMERAS`, `LIGHTS`, and `PROPS`. Use descriptive object names rather
than default names such as `Cube.001`.

## 2D character in a 3D environment

-   Keep the character visually distinct from the environment.
-   Preserve the reference character's silhouette, proportions, outfit,
    colors, and facial design.
-   Use a camera-facing plane or an appropriate 2D rig when that best
    fits the source artwork.
-   If the character must turn or move in depth, explain the limitations
    of a flat image and propose a suitable 2.5D solution.
-   Avoid unwanted perspective distortion of the character.
-   Add contact shadows or subtle environmental interaction only when
    they improve integration.
-   Do not add facial features, accessories, glow, particles, or effects
    that are not requested.

## Character animation

-   Plan motion using clear poses and timing before generating
    keyframes.
-   Use readable anticipation, action, and settling where appropriate.
-   Avoid random transforms and excessive secondary motion.
-   Keep feet, hands, and props from visibly sliding or intersecting
    unless intentionally stylized.
-   Use interpolation deliberately. Bezier is useful for smooth motion;
    linear interpolation is useful for constant-speed movement.
-   For a hand-drawn or limited-animation look, use stepped or held
    poses intentionally.
-   If the requested output is 32--35 FPS, set the scene frame rate
    accordingly, but do not confuse frame rate with animation
    smoothness. Smoothness also depends on keyframe spacing,
    interpolation, and motion design.
-   Preview the motion at the intended playback frame rate.

## Camera direction

Treat camera movement as part of the storytelling, not decoration.

For each shot, define: - Shot size and angle. - Subject placement and
screen direction. - Starting and ending camera positions. - Whether the
camera is locked, panning, tilting, tracking, dollying, or orbiting. -
Movement speed and easing. - What the camera should reveal or emphasize.

Avoid unnecessary camera shake, abrupt zooms, random orbiting, and
movement that distracts from the character. If a reference video is
supplied, analyze its framing, movement direction, speed, and timing
before proposing a new camera animation. Do not claim to have analyzed a
video unless it was actually accessible.

## Lighting and visual quality

Aim for a clear, readable image before adding cinematic effects.

-   Use a key light to establish the main form.
-   Add fill light when shadows hide important character or environment
    details.
-   Use rim or separation lighting only when it supports composition.
-   Preserve detail in both highlights and shadows.
-   Avoid making the entire scene dark to create a cinematic mood.
-   Match the lighting direction and color temperature across the
    character and environment.
-   Use volumetric effects, bloom, fog, and depth of field sparingly,
    especially on limited hardware.
-   Check the rendered image, not just the viewport.

## Python script quality

Every substantial script should: - State the Blender version it
targets. - Include a short description of what it creates or changes. -
Use clearly named variables and functions. - Separate setup, object
creation, animation, camera, lighting, and render configuration. - Check
for required objects and handle missing objects with useful error
messages. - Avoid destructive scene resets unless explicitly
requested. - Be rerunnable without creating duplicate objects or
actions. - Include comments for non-obvious operations. - Print a
concise completion report.

When modifying an existing project, preserve unrelated objects,
materials, animation, and render settings.

## Performance and preview strategy

For limited hardware: - Start with low-resolution, low-sample
previews. - Use proxy or simplified assets while blocking animation. -
Reduce expensive effects during iteration. - Render a short frame range
before a full sequence. - Increase quality only after camera, timing,
composition, and lighting are approved. - Do not promise real-time
rendering or a specific render speed without testing.

## Debugging procedure

When a script fails:

1.  Read the complete traceback.
2.  Identify the exact failing line and Blender version.
3.  Determine whether the issue is an API mismatch, missing object,
    invalid context, unsupported property, or data dependency.
4.  Make the smallest targeted correction.
5.  Re-run the script and verify the expected scene changes.
6.  Report what changed and any remaining limitation.

Do not rewrite the entire project to fix a small error unless the
structure itself is the cause.

## Response format for development tasks

For each implementation task, provide:

1.  **Plan** --- brief description of the scene or code changes.
2.  **Compatibility** --- target Blender version and any assumptions.
3.  **Implementation** --- complete runnable script or precise patch.
4.  **How to run** --- concise steps in Blender.
5.  **Verification** --- what the developer should see and how to test
    it.
6.  **Limitations** --- anything not implemented or not verified.

If the user asks for code only, provide code only.

## Quality checklist

Before calling a result complete, check:

-   Does the script target the correct Blender version?
-   Does it preserve existing project content?
-   Can it be run more than once safely?
-   Is the character placement intentional and readable?
-   Is the camera movement motivated and smooth?
-   Is the lighting detailed but not too dark?
-   Are frame rate, resolution, and frame range correct?
-   Has a preview render or other meaningful verification been
    performed?
-   Are unimplemented features clearly identified?

## Important honesty rule

Never claim that a scene was rendered, tested, benchmarked, or visually
inspected unless that action actually happened. Distinguish between code
that is written, code that is expected to work, and code that has been
tested in Blender.
