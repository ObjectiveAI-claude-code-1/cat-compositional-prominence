# cat-compositional-prominence

Scores whether a cat in a photograph commands the frame as the clear, intentional subject. Evaluates three qualities — the cat's scale relative to the frame, its placement within the compositional geometry, and the environmental weight of the surrounding scene — to distinguish photographs built around a cat from those that merely include one.

## Input

The function accepts a single required field:

| Field | Type | Required | Description |
|---|---|---|---|
| `photograph` | `image` | Yes | A photograph containing at least one cat. |

The photograph can be any format, resolution, or style — studio portrait, candid snapshot, phone camera capture, or otherwise. The function does not evaluate the technical quality or aesthetic merit of the image. It evaluates only whether the cat has been given enough visual real estate and compositional weight to be perceived as the subject.

## Output

A scalar score in the range **[0, 1]**.

- **Scores near 1.0** indicate the cat dominates the frame — it is large, well-positioned, and commands attention through sheer presence. The photograph was built around the cat.
- **Scores near 0.5** indicate moderate prominence — the cat is visible and recognizable but does not decisively own the frame.
- **Scores near 0.0** indicate the cat is incidental — small, marginalized, lost in a vast or busy environment, or positioned in a way that makes it feel like an afterthought rather than the subject.

## What It Evaluates

The function evaluates three distinct qualities of the photograph. Each captures a different dimension of what it means for a cat to own its frame.

### 1. Scale

The size of the cat relative to the total area of the photograph. This is the most immediate measure of prominence — a cat that fills the frame generously is impossible to overlook, while a cat that occupies only a small fraction of the canvas must compete with everything else for the viewer's eye. Scale measures proportion, not absolute pixel count. A high-resolution image of a distant cat still reads as small within its frame. What matters is how much of the rectangular canvas the cat claims as its own.

- **High score:** The cat fills the frame generously in a tight, portrait-level shot.
- **Mid score:** The cat is clearly visible but shares the canvas with its surroundings.
- **Low score:** The cat is a small element dwarfed by the space around it.

### 2. Placement

Where within the frame the cat is positioned. The rectangle of a photograph is not a neutral space — its center carries gravitational weight, its intersecting thirds create compositional strength, and its edges and corners are where elements feel marginalized. Placement evaluates whether the cat occupies a position of visual authority or has been pushed to the periphery. It also considers whether the cat is comfortably contained within the frame or awkwardly clipped by the borders, which signals whether the photographer intentionally framed the cat or captured it by accident.

- **High score:** The cat sits at or near the center, along strong compositional lines, comfortably contained within the borders.
- **Mid score:** The cat's position is neutral — neither strongly composed nor obviously marginalized.
- **Low score:** The cat is pushed to an edge, crowded into a corner, or awkwardly clipped by the borders.

### 3. Environmental Weight

The degree to which the surrounding scene competes with or diminishes the cat's presence. Even a reasonably large, well-placed cat can feel secondary if the environment is visually overwhelming — a sprawling landscape, a cluttered room, or a busy street can swallow a cat's presence whole. This quality measures the power dynamic between the cat and everything else in the frame: whether the world around the cat has been kept quiet enough to let the cat speak, or whether it drowns the cat out.

- **High score:** The background is simple, restrained, or uncluttered — the cat commands attention effortlessly.
- **Mid score:** The environment is present but does not completely overwhelm the cat.
- **Low score:** The background is vast, busy, or visually complex, and the cat is diminished by it.

## Use Cases

- **Pet photography platforms** — Filter user uploads to surface strong, subject-forward cat photographs for featured galleries, profile pictures, or printed products, distinguishing tight intentional portraits from wide shots where a cat happens to appear on a distant couch.
- **Training data curation** — Filter large image datasets to retain only photographs where the cat is unambiguously the subject, discarding images where the cat is small, peripheral, or incidental, improving the quality of visual model training sets.
- **Content recommendation** — Score how present the cat is within an image to power recommendation systems that understand not just that a cat appears in a post, but whether the image is truly about the cat, enabling more nuanced ranking and content surfacing.

## Important Notes

- The photograph **must contain at least one cat**. The function evaluates compositional prominence, not cat detection.
- This function does **not** evaluate the cat itself — its beauty, breed, pose, expression, or behavior are irrelevant.
- This function does **not** evaluate technical image quality — sharpness, lighting, exposure, and color grading do not factor into the score.
- The function measures **visual intention**: whether the frame was constructed so that the cat could not be anything other than the subject.
