---
kind: image-notes
---

# Jules Verne - Image Notes

## Reference Images

- **Félix Nadar, portrait of Jules Verne (c. 1878, restored scan)**
  https://upload.wikimedia.org/wikipedia/commons/d/d1/F%C3%A9lix_Nadar_1820-1910_portraits_Jules_Verne_%28restoration%29.jpg
  Use for: facial structure, curly gray-white hair, full beard, dark coat and bow tie, frontal pose
  Notes: Photograph by Félix Nadar, public domain (Wikimedia Commons restoration of the canonical portrait). Accessed 2026-07-28.

- **Face detail crop of the same Nadar restoration**
  https://upload.wikimedia.org/wikipedia/commons/b/b0/Face_detail%2C_F%C3%A9lix_Nadar_1820-1910_portraits_Jules_Verne_%28restoration%29_%28cropped%29.jpg
  Use for: eyes, brow, and beard detail at higher effective resolution
  Notes: Same source photograph, cropped. Public domain. Accessed 2026-07-28.

- Era depicted: Verne in his early fifties at the height of the Voyages extraordinaires — the canonical public image of the author, matching the biography's central arc.

## Selected Output

- File: `site/static/img/biographies/verne-jules.png`
- Rationale: The Nadar photograph is the most widely recognized likeness of Verne, with unimpeachable provenance; the mane of curly hair and full beard read clearly at thumbnail size in the ink-cut style.
- Caveats: Depicts the mature Verne of the fame years, not the young playwright or the elderly Amiens councilman.

## Generation Run — 2026-07-28 07:50 UTC

- Model: `gpt-image-2`
- Size: `1024x1024`
- Quality: `medium`
- Output format: `png`
- Output file: `site/static/img/biographies/verne-jules.png`

### Reference Files

- `/tmp/claude-0/-home-user-bite-size-bios/9d52fab7-4ccf-5ddd-9437-7fe6b3af0ee2/scratchpad/verne-nadar-restoration.jpg`
- `/tmp/claude-0/-home-user-bite-size-bios/9d52fab7-4ccf-5ddd-9437-7fe6b3af0ee2/scratchpad/verne-nadar-face.jpg`

### Style Reference Files

- `site/static/img/biographies/hugo-victor.png`
- `site/static/img/biographies/pasteur-louis.png`
- `site/static/img/biographies/foucault-leon.png`

### Generation Prompt

```text
Create a square, high-contrast black-and-white ink-cut portrait of Jules Verne.

Use the attached reference images only to understand facial structure, hair,
clothing, and historical appearance. Make the final image an original
editorial biography illustration, not a photorealistic copy.

Style: bold black ink shapes on a light warm-gray background, clean
vector-like edges, minimal shading, strong silhouette, similar to a linocut
or stencil portrait.

Composition: centered head-and-shoulders bust portrait, square crop, face
clearly readable at thumbnail size, generous margin around the head, simple
clothing appropriate to the subject's era and context.

Avoid: text, captions, signatures, watermarks, frames, props, dramatic
scenery, color, painterly brushwork, soft photorealism, busy background.

Additional style guidance: the final attached image(s) are style references from
existing Bite-Size Bios portraits. Use them only for black-and-white ink-cut
visual style, crop, plain light background, margin, contrast, and graphic
treatment. Do not borrow their faces, clothing, era, or identity.
```
