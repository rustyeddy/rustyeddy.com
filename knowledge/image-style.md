# Cover image style

How to generate cover images that look like they belong together. The
rules about when to use one are in `EDITORIAL.md` (Graphics). Diagrams
that carry meaning are not made this way: draw those in Graphviz
(`diagrams/*.dot`).

Reference image: `assets/img/ai-sdlc-four-steps.jpeg`

## How to use it

1. Attach the reference image. It fixes the style better than words do.
2. Paste the prompt below and replace only the SCENE part.
3. Check the result against the checklist.

## Prompt

```text
Use the attached image only as a style reference. Do not copy its scene.

STYLE: Hand-drawn storybook cartoon in ink and watercolor. Thin, slightly
uneven dark ink outlines with loose, transparent watercolor washes. Muted,
natural colors: warm wood brown, sandy tan, soft sage green, slate blue-gray,
with dusty brick red as the one accent. Plain white background. The scenes
fade out at the edges into loose brush marks, with no frame or border.

CHARACTERS: Robots are friendly and a bit old-fashioned: boxy gray-blue metal
heads and bodies, round eyes, ball-tipped antennas, jointed arms. The person
is an ordinary adult with messy brown hair, a dusty red long-sleeved shirt
and jeans, drawn simply. If the person appears more than once, keep the
clothes and hair the same.

TONE: Dry, understated humor that comes from posture and expression. Nothing
slapstick, cute for its own sake, or futuristic.

COMPOSITION: Wide 2:1 image, read from left to right. One to four small
scenes with open space between them. Fill most of the height, and keep
everything important away from the edges.

SCENE: [Describe what happens, left to right. Say who is there, what each
one is doing, and how they feel about it.]

Do not include any text, letters, numbers, labels, logos, screens with
writing, glowing effects, or 3D rendering.
```

## Example SCENE

The scene behind the reference image, described the same way:

```text
Four scenes along one winding dirt path. 1: a cheerful robot builds a small
machine at a workbench. 2: a second, more serious robot inspects a part
through a magnifying glass. 3: a frazzled person runs along the path with a
clipboard, dropping papers. 4: the same person, now calm, stands in front of
a closed wooden garden gate while robots work in the background behind it.
```

## Checklist

- [ ] It tells the article's point without any words in it.
- [ ] No stray letters, extra fingers or limbs, or tools joined to hands.
- [ ] The same character looks the same in every scene.
- [ ] Cropped to about 2:1, 2400px wide, under 1 MB, saved in `assets/img/`.
- [ ] `image:` and `image_alt:` are set, and the alt text says what it shows.

To crop and resize, change the last offset to move the crop up or down:

```sh
convert in.jpeg -gravity North -crop 2720x1360+0+100 +repage \
  -resize 2400x -strip -interlace Plane -quality 85 assets/img/name.jpeg
```
