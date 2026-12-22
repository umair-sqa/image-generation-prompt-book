# Consistency and Reference Images

Maintaining a consistent character, product, or visual identity across several images requires more than repeating a name.

## Build a reference specification

Record stable attributes:

- Silhouette and proportions.
- Face, markings, colors, and distinctive features.
- Clothing, accessories, and materials.
- Relative scale and recurring props.
- Palette and rendering style.
- Attributes that may change from scene to scene.

## Separate invariants from scene variables

**Invariants** should remain stable: identity, key markings, signature outfit, or product geometry.

**Scene variables** may change: pose, expression, camera angle, environment, weather, and lighting.

## Character reference template

```text
Character identity: [name or neutral identifier].
Fixed appearance: [face, hair/fur, eyes, body shape, markings, clothing].
Distinctive identifiers: [features that must be consistent].
Rendering style: [medium, line quality, texture, palette].
Scene for this image: [pose, expression, action, environment, camera].
Preserve the fixed appearance while changing only the scene-specific elements.
```

## Product consistency

For products, describe the exact silhouette, proportions, finish, material, color, controls, labels, and visible construction. Use clean reference images from multiple angles when available. Verify generated product details against the real product before publication.

## Limitations

A text description cannot guarantee exact identity across generations. Prefer dedicated character references, image conditioning, seed controls, or compositing workflows when available.
