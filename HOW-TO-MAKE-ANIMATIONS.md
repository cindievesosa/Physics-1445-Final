# How to make animated presentations with Claude

This is how the Labs 19 & 20 presentation in this repo was made. You don't need to know how to code. You describe what you want, Claude builds it, and you keep giving feedback until it looks right.

## What you get

- One HTML file that opens in any web browser and works like a slide deck (arrow keys or ‹ › buttons).
- Drawings of the lab equipment made in code (SVG), so they stay sharp at any size.
- Animations that play when you reach a slide: light rays moving, the ray table turning, data points landing on a graph, an image going from blurry to sharp.

## Use Figma for the look, Claude for the motion

[Figma](https://www.figma.com) is a great place to get clip art and icons, or to design your slides in general. Think of Claude as the part that animates them.

A good way to split the work:

1. **Design in Figma.** Lay out your slides, pick fonts and colors, and find or draw clip art of your equipment (lasers, lenses, mirrors, screens).
2. **Export what you made.** Select a drawing or frame and use **Export → SVG** (best for animating, because each shape stays separate) or **PNG** for photos and screenshots.
3. **Give it to Claude to animate.** Attach the files and say what should move. For example: "Use this lens and laser from my Figma file. Make the laser beam travel to the lens and bend as it goes through."

Claude can also draw everything from scratch, like this presentation, but starting from Figma gives you more control over how it looks.

## Step 1 · Give Claude your material

Start a chat with Claude and share:

- your lab manual or instructions (PDF or photos)
- your data (data sheet photo, spreadsheet, or typed numbers)
- what the presentation is for and who is presenting

Then describe the look you want in one message. The prompt that started this project:

> Ok i need to make a presentation for lab 19 and 20 together. Make the slides minimal and make it so the experiment parts have animations as HTML. I want you to set up the experiment as a beautiful drawings and show the collection of data as it moves. White background and black text no extra unnecessary text or legends. Ask questions with cards

Asking Claude to "ask questions with cards" makes it ask clarifying questions as multiple-choice buttons, which is faster than typing answers.

## Step 2 · Add the content slides

Ask for the parts your class needs, one at a time:

- "Do goal of experiment and experiment set up and 3 main points for all 3 of my group mates to present"
- "Have 1 slide that gives 1 example of the goal of the experiment"
- "Do a slide that goes over Snell's law"
- "Add a final slide that shows us why this info is important, like glasses design"
- "Make steps for each experiment and limit it to 3 steps. Like step 1, align the acrylic perpendicular to the laser"
- "Include the data sheet, but format it nicely like it's the real data sheet"

## Step 3 · Make the drawings match your real lab

Claude can't see your lab, so tell it what was different. This is what makes the animations look real:

- "The plate was a lot smaller"
- "The laser light was green when we were in lab"
- "Simulate it as if the lights got dim and there were only red lights in the back and the light of the laser"
- "Make the different pieces more distinct. No beige plates"
- "For the spheres there should've been a 2D plane that shows on that white piece" (the image on the screen)
- "The slit plate doesn't look accurate, does the laser go through a dark plate like that?"

## Step 4 · Use drawing styles

Some words that changed the drawings:

- **Axonometric (or "axon") view:** a 3D-looking view from above at an angle, like a technical drawing. Good for setup slides.
- **Conceptual image:** a simple, clean drawing instead of a detailed one. Good for the title slide.
- **Static:** no animation, for slides you want to stay still.
- **Make the formulas pop up:** formula cards appear next to the drawing at the moment they're used.

## Step 5 · Fix things slide by slide

Refer to slides by number or title and say exactly what to change:

- "Remove slides 3, 9, 16 and 21"
- "Move slide 11 to after 4"
- "On step 1 lab 19, center the graphic"
- "Put 2 bullet points for Snell's law"
- "Remove all annotation tabs"
- "Don't let there be any redundant slides"

You can also leave a comment directly on a part of the slide in Claude's viewer (for example "Remove this" on a line), or edit it yourself there.

## Step 6 · Do the research and check it

Ask Claude to work out every number from your data and explain where it came from, then compare it to your data sheet. All the research for this project is in [RESEARCH.md](RESEARCH.md).

## Step 7 · Practice what to say

Ask Claude to explain each slide and write what to say:

- "Explain Snell's law in chat, how do I present the slide?"
- "What does the 1 and 1.5 mean?"
- "Only show me how to present it from all the slides I asked you to go through"

## Step 8 · Save and share

1. Ask Claude to save the presentation as a standalone HTML file.
2. Make a GitHub repository and connect it to Claude (or ask Claude to push the file to it).
3. Ask for "a link that I can just click on in the GitHub" and "make it so I only have to refresh."

This repo uses `present.html`, which always loads the newest version of `deck.html` from GitHub. Edit `deck.html`, push, and refresh the link.

## Tips

- **Change one thing per message.** Small requests are easier to check and undo.
- **Use the words you'd use in class.** "Ray table," "slit plate," "normal line": Claude matches the drawing to them.
- **Check the numbers.** Make sure every value on a slide matches your data sheet. If data is missing, say so, and Claude will leave the numbers out instead of making them up.
- **Present from a laptop browser in full screen** (F11 on Windows, Ctrl+Cmd+F on Mac). Animations restart each time you come to a slide.

## How the file works (for anyone curious)

- Each slide is a `<section>` in `deck.html`. Slides with drawings have an `<svg data-anim="name">`.
- The script at the bottom has one function per drawing, for example `A.snell` or `A.st19a`. Each one draws the equipment with small helper functions (ray table, laser, lens, screen) and returns an `update(t)` that moves things over time.
- Only the slide you're on is animated, so the page stays smooth.
- Lab data is kept in arrays near the top of the script (`TI`, `REFL`, `ACR`, `GLS`), so changing a number updates the animation and the graph together.
