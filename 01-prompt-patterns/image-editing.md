# Image Editing Prompts

An image-edit prompt should define the edit boundary: what changes, what stays, and how the new content should integrate.

## The edit contract

Use four sections:

1. **Source:** Identify the supplied image as the base.
2. **Change:** State the exact addition, removal, replacement, or adjustment.
3. **Preserve:** List the features that must remain unchanged.
4. **Integration:** Explain lighting, perspective, texture, scale, and edge blending.

## Template

```text
Edit the supplied image. [Exact change to make.]

Preserve: [subject identity, pose, expression, camera angle, framing, existing
objects, colors, and other details that must remain unchanged].

Integration: [match perspective, lighting direction, shadows, texture, focus,
and image style].

Do not: [explicitly list unwanted changes].
```

## Example: remove an unwanted object

```text
Edit the supplied image. Remove the small red bag on the floor beside the chair.
Reconstruct the floor and background naturally where the bag was, matching the
existing surface texture, perspective, lighting, and shadows.

Preserve the chair, person, clothing, pose, facial features, camera angle, crop,
and every other object exactly as they are. Do not add new objects, alter colors,
reframe the image, or apply a new artistic style.
```

## Example: change the background

```text
Edit the supplied portrait. Replace only the plain studio background with a
softly blurred botanical greenhouse. Match the original depth of field and
lighting so the subject remains naturally integrated.

Preserve the person's identity, facial features, expression, hair, clothing,
pose, body proportions, and position in the frame. Do not retouch the face,
change the outfit, or crop the image.
```

## Common failure and correction

| Failure | Better instruction |
|---|---|
| The whole image changes | Explicitly list what must remain unchanged. |
| New object looks pasted in | Specify perspective, light direction, contact shadows, and texture. |
| Removed area looks blurred | Request reconstruction consistent with surrounding texture. |
| Subject identity drifts | State identity preservation as the highest priority; use supported reference or edit controls. |
| Unrequested details appear | Name the prohibited additions and simplify the prompt. |

Text alone cannot guarantee pixel-perfect preservation. Use masks, inpainting, layer-based editing, or stronger reference controls when the tool supports them and exact preservation is important.
