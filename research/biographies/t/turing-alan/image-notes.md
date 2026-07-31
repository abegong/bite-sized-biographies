---
kind: image-notes
---

# Alan Turing - Image Notes

## Reference Images

- **Alan Turing in the 1930s (garden photograph), Wikimedia Commons**
  https://upload.wikimedia.org/wikipedia/commons/7/79/Alan_Turing_az_1930-as_%C3%A9vekben.jpg
  Use for: adult facial structure, side-parted dark hair, tweed suit and tie, era context
  Notes: Widely reproduced photograph of the adult Turing seated in a garden; public-domain hosting on Wikimedia Commons. Accessed 2026-07-31.

- **Alan Turing aged 16 (school portrait, c. 1928), Wikimedia Commons**
  https://upload.wikimedia.org/wikipedia/commons/a/a1/Alan_Turing_Aged_16.jpg
  Use for: eyes, brow, nose, and mouth detail at higher resolution than the garden photo
  Notes: The canonical school portrait, public domain. Younger than the depicted era; prompt instructed the model to age this face up to the adult in the garden photograph. Accessed 2026-07-31.

- Era depicted: Turing in his thirties — the Bletchley Park and early computing years, matching the biography's central arc.

## Generation Prompt

```text
Create a square, high-contrast black-and-white ink-cut portrait of Alan Turing, the British mathematician, as an adult in his thirties: short dark hair neatly side-parted, clean-shaven, strong jaw, slightly heavy brow, wearing a 1940s tweed jacket, shirt, and dark tie.

Use the attached reference images only to understand facial structure, hair, clothing, and historical appearance (age the younger reference up to the adult in the garden photograph). Make the final image an original editorial biography illustration, not a photorealistic copy.

Style: bold black ink shapes on a light warm-gray background, clean vector-like edges, minimal shading, strong silhouette, similar to a linocut or stencil portrait.

Composition: centered head-and-shoulders bust portrait, square crop, face clearly readable at thumbnail size, generous margin around the head.

Avoid: text, captions, signatures, watermarks, frames, props, dramatic scenery, color, painterly brushwork, soft photorealism, busy background.
```

Style references passed alongside the subject references (visual style only, per the script's standard instruction): `verne-jules.png`, `churchill-winston.png`, `nash-john.png`.

## Selected Output

- File: `site/static/img/biographies/turing-alan.png`
- Model: `gpt-image-2`, size 1024x1024, quality medium, generated 2026-07-31 via `research/scripts/create_bio_image.py` (edits endpoint)
- Rationale: First generation was accepted — the side part, brow, and jaw read clearly as Turing at thumbnail size, the tweed texture places the era, and the contrast and background match the existing portrait set.
- Caveats: Depicts the wartime/postwar adult; composite likeness informed partly by the age-16 portrait, so it slightly favors the younger face.
