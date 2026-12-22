# Image-to-Image Prompting

Image-to-image workflows use one or more images as visual inputs and a prompt to guide transformation. The exact behavior depends on the model and tool.

## Specify the relationship to the reference

Be explicit about whether the input is:

- A composition reference.
- A subject or identity reference.
- A color and lighting reference.
- A style reference.
- A layout or product reference.
- The base image to edit.

Do not assume the model knows which parts of a reference matter.

## Template

```text
Use the supplied image as [reference role].
Preserve [specific attributes from the reference].
Transform [specific attributes].
The result should show [desired visual outcome].
Keep [composition, palette, identity, or other invariants].
Avoid [unwanted drift].
```

## Example: style transfer while preserving composition

```text
Use the supplied image as the composition and subject reference. Preserve the
subject's position, pose, silhouette, and the overall arrangement of foreground
and background elements. Transform the rendering into a refined hand-painted
gouache illustration, with visible brush texture, simplified shadow shapes, and
a restrained warm palette. Do not add objects or change the camera viewpoint.
```

## Important distinction

Reference strength, image guidance, denoising, and other controls are tool-specific. Prompt wording does not replace those controls. Record the settings used with successful outputs.
