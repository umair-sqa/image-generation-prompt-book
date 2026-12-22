# Workflow and Iteration

Image generation is an iterative design process. A useful workflow makes each revision diagnostic rather than random.

## Recommended workflow

1. **Define the output.** Identify purpose, audience, aspect ratio, and where the image will be used.
2. **Lock the essentials.** Write the subject, important attributes, composition, and must-preserve details.
3. **Choose the visual treatment.** Specify medium, lighting, palette, and atmosphere.
4. **Generate a baseline.** Avoid overloading the first prompt with every possible detail.
5. **Evaluate against the brief.** Separate composition failures from subject, anatomy, lighting, style, or text failures.
6. **Revise one major dimension.** Make a targeted change and keep the successful parts intact.
7. **Save the result and prompt.** Record model, settings, reference image, and the exact prompt where available.

## A practical review grid

| Dimension | Review question |
|---|---|
| Brief fidelity | Does the image communicate the intended idea? |
| Subject | Are identity, shape, pose, and defining details correct? |
| Composition | Is framing and visual hierarchy working? |
| Lighting | Is light direction and contrast consistent? |
| Style | Does the image use the intended medium and finish? |
| Artifacts | Are there malformed details, unwanted objects, or distortions? |
| Delivery | Does it fit the required aspect ratio and usage? |

## Iteration language

Useful revision instructions are explicit:

- “Keep the current camera angle and subject pose. Change only the background to a misty pine forest.”
- “Reduce the glow intensity by half and keep the fur texture visible.”
- “Move the subject slightly left, leaving clean negative space on the right.”
- “Preserve the existing color palette. Remove the extra object near the lower edge.”

Avoid broad revisions such as “make it better” when you can identify the specific defect.

## Versioning

Use simple versions such as V1, V2, and V3. Keep the prompt associated with each result so improvements can be traced. A prompt change is not validated merely because one sample looks better; repeatability depends on the model and settings.
