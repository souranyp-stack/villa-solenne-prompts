# Villa Solenne: the prompts

The prompts behind [I Built a Cinematic Website with Claude Code + Three.js](https://youtu.be/xVByD3VrwmI). Copy them, change them, and make your own place.

They are word for word, typos included. The short ones in steps 5 and 6 are the key lines, taken out of longer messages.

## The workflow in six steps

1. **Write the brief.** Tell Claude Code what the place is, what each section shows, and the rules it must follow.
2. **Make the pictures.** Start every picture with the same style, and use your best picture as the reference for the next ones.
3. **Describe the camera.** Ask for one continuous scene, in your own words, and let Codex turn it into a clear prompt.
4. **Turn the pictures into videos.** Give Kling two pictures, the first frame and the last frame. Start each video on the picture where the last one ended.
5. **Connect the scroll, then add 3D.** The scroll plays the video, and Three.js is for the parts people can touch.
6. **Give each section its own transition, then polish.** Ask Claude to open the page, find what is weak and fix it.

**Starting out?** Do one picture, one video and one scroll section first.

## Tools

- **Claude Code** (Claude Opus 5.5): the website, and the picture and video prompts in steps 2 and 4
- **Codex:** helped write the camera prompt in step 3
- **Fil:** the pictures and videos, on one canvas
- **Seedream 5.5** and **Nano Banana:** pictures
- **Kling 4.0:** videos between two pictures

You can do steps 2 and 4 with other tools too, like Google Flow or Higgsfield.

---

## Step 1. The brief

[1:48 in the video](https://youtu.be/xVByD3VrwmI?t=108) · sent to Claude Code

The rules helped the most: don't copy the reference, don't build a fake villa out of simple shapes, and don't settle for the first result. Put your own reference link in place of mine.

```text
PROJECT: VILLA SOLENNE — IMMERSIVE ARCHITECTURAL EXPERIENCE
I want you to create an extraordinary luxury villa landing page inspired by the concept of an immersive villa tour.
Reference concept:
https://motionsites.ai/?prompt=villa-tour
IMPORTANT: Do not simply copy the reference. Use it as conceptual inspiration and create a completely different, more sophisticated, original and visually impressive experience.
The result should feel like a website designed by an award-winning digital experience and architectural studio.
01 — CREATIVE DIRECTION
Brand: VILLA SOLENNE
Concept: A private contemporary Mediterranean residence surrounded by dramatic natural landscapes, overlooking the ocean.
The website should communicate exclusivity, architecture, serenity and extraordinary living.
Visual direction:

* Ultra-realistic architectural photography and 3D environments.
* Sculptural contemporary architecture.
* Natural limestone, travertine, warm oak, textured concrete and glass.
* Beautiful reflections, realistic sunlight and atmospheric shadows.
* Mediterranean landscape with olive trees, natural vegetation and ocean views.
* Cinematic composition with beautiful depth and perspective.

Color palette:

* Warm ivory: #EAE5DA
* Limestone: #C8BBA6
* Deep charcoal: #242521
* Muted olive: #777A61
* Warm bronze: #A58B69

Typography:

* Elegant editorial serif for large headlines.
* Minimal modern sans-serif for navigation and supporting information.
* Beautiful typography hierarchy with generous whitespace.

Avoid generic luxury real estate templates, excessive rounded cards, purple gradients, glassmorphism everywhere, random decorative elements and obvious AI-generated design patterns.
02 — HERO: THE FIRST IMPRESSION
Create a full-screen cinematic hero.
Visual:
A breathtaking contemporary villa positioned between a Mediterranean cliff and the ocean.
The architecture should be the main subject. Show:

* Large architectural volumes.
* Floor-to-ceiling glass.
* Beautiful infinity pool.
* Natural stone materials.
* Carefully designed landscaping.
* Ocean extending into the horizon.

Composition:

* Full-screen immersive background.
* Minimal transparent navigation.
* Small elegant location indicator.
* Large editorial headline positioned with strong visual balance.
* One refined primary CTA: EXPLORE THE VILLA.
* Small scroll indicator.

Headline:
"Where architecture meets serenity."
Supporting text:
"An extraordinary private residence shaped by nature, light and timeless design."
Animation:

* Start with a cinematic wide shot.
* Slowly reveal the architecture through a subtle camera movement.
* Headline appears with elegant staggered typography.
* Background has subtle atmospheric movement.
* Natural lighting and reflections should feel realistic.
* Scroll gently transitions into the next scene.

The hero must immediately feel expensive, cinematic and memorable.
03 — CINEMATIC SCROLL JOURNEY
This is the most important part of the experience.
I don't want a standard website where every section simply appears underneath the previous one.
Create a continuous architectural storytelling experience.
As the visitor scrolls, the camera should gradually explore different parts of the villa.
SCENE 01 — THE ARRIVAL
Start with a wide exterior view.
As the visitor scrolls:

* Camera slowly approaches the property.
* Reveal the entrance and architectural details.
* Show the transition between natural landscape and architecture.
* Use subtle depth and parallax.

SCENE 02 — THE LIVING PAVILION
Transition into the interior.
Show an extraordinary open living space:

* Sculptural furniture.
* Natural stone flooring.
* Floor-to-ceiling windows.
* Beautiful ocean views.
* Warm natural lighting.

Camera movement should feel like a professional architectural film, not a video game.
SCENE 03 — THE PRIVATE SUITE
Reveal the master bedroom.
Show:

* Minimalist luxury furniture.
* Natural linen textures.
* Beautiful architectural framing.
* Soft morning sunlight.
* A private terrace overlooking the sea.

SCENE 04 — THE WATER EXPERIENCE
Transition toward the infinity pool.
Create a beautiful visual composition with:

* Reflective water.
* Sunlight moving across the surface.
* Pool seamlessly blending into the ocean horizon.
* Natural stone terraces.
* Elegant outdoor furniture.

SCENE 05 — THE DETAILS
Slowly reveal the architectural craftsmanship.
Focus on:

* Stone textures.
* Wood details.
* Architectural shadows.
* Lighting fixtures.
* Landscaping.
* Material finishes.

Use immersive transitions between scenes rather than obvious section dividers.
04 — INTERACTIVE VILLA EXPLORER
Create a unique interactive exploration feature.
Design a beautiful architectural floor plan or simplified 3D villa overview.
Allow visitors to select different areas:

* Living Room
* Master Suite
* Kitchen
* Infinity Pool
* Private Terrace
* Garden

When selecting an area:

* Highlight the selected location.
* Display a corresponding architectural image.
* Show a short editorial description.
* Use a smooth transition between spaces.

The interaction must feel intuitive and premium.
Do not create a generic dashboard or conventional card grid.
05 — ARCHITECTURAL GALLERY
Create an editorial photography gallery.
Use a sophisticated asymmetrical composition with different image proportions.
Include:

* Exterior architecture.
* Living spaces.
* Pool and landscape.
* Bedroom details.
* Architectural materials.

Images should have subtle cinematic hover interactions.
Avoid repetitive rectangular cards.
06 — LOCATION & SURROUNDINGS
Create a beautiful destination section.
Show the relationship between the villa, the surrounding landscape and the coastline.
Use an elegant map or architectural landscape visualization.
Include a short editorial description of the setting.
07 — FINAL EXPERIENCE & CONTACT
End with a spectacular architectural image.
Headline:
"Your own definition of extraordinary."
Supporting text:
"Discover a place where every detail is designed around the art of living."
CTA:
"REQUEST A PRIVATE VIEWING"
Create an elegant minimal footer.
08 — MOTION & INTERACTION SYSTEM
Use motion with intention.
Preferred technologies:

* React
* TypeScript
* Three.js / React Three Fiber when appropriate
* GSAP and ScrollTrigger
* Smooth scrolling if it improves the experience

Motion requirements:

* Cinematic camera movements.
* Scroll-driven scene transitions.
* Elegant text reveals.
* Subtle parallax.
* Natural image transitions.
* Realistic lighting and reflections.
* Sophisticated hover states.
* Smooth navigation transitions.

Every animation should serve the storytelling.
Avoid:

* Excessive animation.
* Random floating objects.
* Unnecessary magnetic buttons.
* Overused scroll effects.
* Artificial-looking camera movement.
* Animations that interfere with readability.

09 — ASSETS & REALISM
First inspect the existing project and available assets.
If a real 3D villa model exists, use it and build the experience around it.
If no suitable model exists, do not create a fake low-poly villa using basic primitive shapes.
Instead, use a cohesive collection of high-quality architectural visuals, layered depth, realistic lighting and carefully designed camera transitions.
Use consistent imagery throughout the entire website.
Never use random unrelated stock photos, repeated images, low-resolution assets or obvious AI-looking architecture.
If image generation is available, create a consistent architectural visual direction before implementing the page.
10 — DEVELOPMENT REQUIREMENTS
Before making changes:

1. Inspect the project structure.
2. Identify the existing framework and dependencies.
3. Review all available assets.
4. Understand what is already implemented.
5. Create a clear implementation plan.

Then build the complete experience.
Requirements:

* Fully responsive desktop, tablet and mobile.
* Excellent performance.
* Optimized image loading.
* No broken images or missing assets.
* No layout shifts.
* Accessible navigation.
* Functional buttons and interactions.
* Respect reduced-motion preferences.
* Mobile-friendly alternatives for heavy 3D scenes.

Do not stop after creating the hero.
Build the complete landing page with consistent visual quality from beginning to end.
FINAL ART DIRECTION
I want this to look like a premium architectural film transformed into an interactive website.
Think architectural editorial photography meets an immersive digital experience.
The first screen should make people stop scrolling.
The transitions should make people curious to explore the next space.
The final result should feel intentional, original, sophisticated and professionally art-directed.
Quality over quantity. Every section must have a reason to exist.
Do not settle for the first AI-generated result. Review the actual implementation, inspect the browser preview, identify visual weaknesses and refine them before considering the project finished.
```

## Step 2. The pictures

[2:19 in the video](https://youtu.be/xVByD3VrwmI?t=139) · written by Claude Code, made with Seedream 5.5

### The style, at the start of every picture

```text
Editorial architectural photograph for a design monograph, medium-format camera, tilt-shift lens with perfectly vertical lines, natural light only, physically accurate sunlight and soft atmospheric depth, true-to-life materials: honed pale limestone, cream travertine, warm white oak, textured lime plaster, board-formed concrete, clear low-iron glass, dark patinated bronze. Restrained warm palette of ivory, limestone beige, muted olive green, charcoal shadow and bronze. Believable, buildable contemporary architecture with precise detailing. Calm composition, generous negative space, subtle analogue film grain. No people, no text, no letters, no numbers, no logos, no signage, no watermark.
```

### The house, added to every outside view

```text
The villa: a contemporary Mediterranean residence of two long, low horizontal volumes clad in pale honed limestone; the upper volume is shorter and cantilevers out towards the sea; thin flat roof slabs with deep shading overhangs; full-height glass set back in shadow; a long rectangular infinity pool runs along the cliff edge in front of the lower living volume; cream travertine terraces; ancient olive trees, a few slender cypresses, dry-stone walls, rosemary, lavender and wild grasses; on a rugged pale limestone headland above a deep blue-green sea.
```

### The front of the house

Make a few versions and keep the best one. It becomes the reference picture for every outside view.

```text
Wide cinematic establishing shot from a slightly elevated vantage point on the neighbouring cliff, early morning. The villa sits on the very edge of a pale limestone headland above the sea and occupies the right half of the frame; the left half is calm open sea stretching to a soft hazy horizon one third from the top. Low warm sun from the left rakes across the limestone walls and casts long shadows; the infinity pool mirrors the pale sky and lines up with the horizon; thin sea haze; deep shadow in the glazing with a faint warm interior glow. The lower edge of the frame is dark rocky cliff in shadow.
```

### The living room

The same idea for the inside: this one is the reference for the other rooms.

```text
The main living pavilion of a contemporary Mediterranean villa: a long open room with a floor of large honed cream travertine slabs, a low sculptural curved sofa in natural boucle, a solid travertine coffee table, one sculptural lounge chair in oak and cognac leather; the entire far wall is floor-to-ceiling frameless glass opening onto a stone terrace and an infinity pool with the calm sea beyond; warm late-morning sunlight falls in long rectangles across the floor; lime-plaster walls, a board-formed concrete ceiling with a deep shadow line, an ancient olive tree outside. One-point perspective looking straight out to the sea.
```

### A room made from that reference

```text
The master suite of the same villa, early morning: a low oak platform bed dressed in rumpled natural oatmeal linen, a limestone bedside ledge with a hand-thrown ceramic vase holding a single olive branch, lime-plaster walls, honed travertine floor; a wide opening with a deep stone reveal frames a private terrace and the sea; sheer linen curtains lifting slightly in the breeze; soft low morning sunlight crossing the bed. Calm, quiet, symmetrical framing from the foot of the room.
```

### The estate from the air

[5:46 in the video](https://youtu.be/xVByD3VrwmI?t=346) · made with Nano Banana, with the house as the reference

This is the picture where you choose a house. It is also the first frame of the first video.

```text
IMAGE REFERENCES: image 1 = the villa (Villa Solenne) at eye level, image 2 = the same villa from the air. Use them for the architecture, the materials, the warm late light and the landscape language.

A breathtaking high aerial drone photograph, three-quarter view from about 220 metres up, of an exclusive private residential estate on a rugged pale limestone headland on the Mediterranean coast of southern Sardinia, golden late afternoon. Ten individually designed contemporary villas are spread generously over the gently terraced slope, each on its own walled plot with wide space around it: long low horizontal volumes in honed pale limestone and cream travertine, thin flat roof slabs with deep overhangs, full-height glass set back in shadow, warm oak, and each its own rectangular pool of pale turquoise water. Every villa has a different footprint (an L-shape, a long bar, two offset volumes, a courtyard house, a stepped house, a cantilever), all one architectural family. In the lower left foreground, on the very tip of the cliff above the sea, stands the villa from the references with its long infinity pool along the cliff edge and its upper volume cantilevered toward the sea, exactly as in image 1 and image 2. One pale curving gravel road winds up through the estate from a small cove, with narrow stone footpaths branching to each villa. Ancient olive groves, dry-stone terrace walls, slender dark cypresses, rosemary, lavender, wild grasses and outcrops of white limestone between the houses. The deep blue-green sea fills the left side and a wide bay curves away into the distance, with dramatic hazy mountain ridges across the water on the horizon. Warm low sun from the left, long soft natural shadows, a thin haze of sea mist low over the distant water and in the far valleys, realistic aerial perspective. The upper third is calm: soft sky and the distant mountains. Real proportions: the villas are modest in the wide landscape, never a toy village or a model.
```

## Step 3. One continuous scene

[2:57 in the video](https://youtu.be/xVByD3VrwmI?t=177) · written with Codex, sent to Claude Code

I described the move like a film: you click a villa, the camera flies down to it, and when you scroll, you follow the road to the door. Codex turned that into the steps below.

```text
Create a V2 of my existing Villa Solenne luxury real estate landing page. Preserve V1 completely and work on a separate version.

For now, focus only on transforming the hero section into a seamless, cinematic, interactive architectural experience.

Motion reference:
https://motionsites.ai/design/villa-tour

Analyze the reference carefully, especially its camera choreography, zoom, transitions, scrolling behavior, speed, perspective and sense of depth. Match the motion and fluidity as closely as possible while preserving Villa Solenne's original visual identity.

CONTINUOUS CINEMATIC EXPERIENCE

I want one continuous scene, not a collection of separate sections, images or disconnected animations.

1. Start with the existing aerial view of the entire Villa Solenne estate, with interactive location pins above each property.

2. When the user clicks on a villa or its location pin, the camera smoothly flies forward and descends from the aerial view toward the actual road leading to that specific property.

3. The camera gradually transitions from a bird's-eye view to an immersive, eye-level perspective, as if a cinematic drone were flying through the estate.

4. Once the camera reaches the road, scrolling controls the entire journey. The camera follows the road naturally, including its curves, elevation and surrounding landscape.

5. As we approach the selected villa, reveal its architecture, entrance, garden and surrounding environment with realistic perspective and parallax.

6. The camera approaches the front entrance, the door opens smoothly and realistically, and continued scrolling takes the camera through the doorway into the villa's luxury interior.

Every stage must feel like a single uninterrupted cinematic shot.

MOTION AND TRANSITIONS

- Seamless camera movement between every stage.
- Realistic acceleration and deceleration.
- Smooth, natural camera rotation and perspective changes.
- Scroll-controlled forward and backward movement.
- Natural depth and parallax.
- No hard cuts, crossfades, artificial zooms, teleportation or visible scene changes.
- No camera clipping through walls, vegetation, doors or terrain.
- Each selectable villa must have its own camera trajectory.
- Allow users to return smoothly to the aerial masterplan.

IMPLEMENTATION

You have full creative and technical freedom to achieve the desired result.

Prefer a real-time Three.js environment with GSAP ScrollTrigger and custom spline-based camera trajectories.

If necessary, use Higgsfield MCP, Kling, image generation, 3D asset generation or any available tools to achieve cinematic quality. If using AI-generated video, maintain strict visual continuity and ensure that playback can be controlled precisely and reversibly through scrolling.

Choose the technical approach that delivers the most convincing result, rather than limiting yourself to the existing implementation.

VISUAL QUALITY

Preserve Villa Solenne's Mediterranean architectural identity, but elevate the realism of all materials, roads, vegetation, landscaping, lighting, shadows, ocean reflections and interiors.

The experience should look like a high-end architectural visualization film, not a low-poly 3D demo.

SELF-VERIFICATION

Test the experience directly in the browser. Record and inspect the entire camera journey from the aerial view to the villa's interior.

Identify and fix every unnatural movement, visual inconsistency, clipping issue, abrupt transition or performance problem.

Iterate until the experience is exceptionally polished.

Do not redesign the remaining landing page yet. Focus entirely on perfecting this hero experience before moving forward.
```

## Step 4. From pictures to videos

[4:02 in the video](https://youtu.be/xVByD3VrwmI?t=242) · written by Claude Code, made with Nano Banana and Kling 4.0

Each video needs two pictures: where the camera starts and where it ends. Keep it to two. With a third picture, Kling gave me a second door.

### Picture: the front door

References: the entrance, and the house with its olive trees.

```text
Photograph of the front entrance of one specific villa, for a high-end architectural film still. Image 1 is the exact entrance: keep its architecture exactly (the tall, deep, rectangular doorway in a wall of large pale limestone blocks of mixed sizes, the dark honey-coloured oak, the irregular crazy-paved limestone path, the low dry-stone wall on the right, the rosemary and lavender beds, the narrow tall window far to the right). Image 2 shows the same villa's thin flat roof slab floating above the wall and the ancient olive trees.

The camera has stepped back along the path to about 12 metres from the door, at eye level (1.6 m), centred on the doorway, 28 mm lens, perfectly vertical lines. The single tall pivot door of vertical dark honey oak boards with a long slim bronze pull handle is COMPLETELY CLOSED and fills the doorway; nothing of the interior is visible. The crazy-paved limestone path leads straight to the threshold. One old olive tree stands on each side of the path, well clear of it, framing the entrance. The thin roof slab floats above the wall with a strip of soft warm sky over it.

Late-afternoon golden Mediterranean light, low sun from the left raking along the limestone, long soft olive shadows on the path and wall, the same warm hazy light as a coastal golden hour. Everything in crisp focus, no motion blur. Physically accurate materials, real stone texture, natural planting. No people, no cars, no text, no logos.
```

### Picture: the road

References: a crop of the estate from the air, and the front door above.

```text
Photograph for a high-end architectural film. Image 1 is an aerial of a real estate on a Mediterranean headland: a pale gravel lane winds down between low dry-stone walls and ends at the rear of the large white-and-limestone villa on the left, on the cliff above the sea. Image 2 is that villa's front entrance court at the end of the lane.

Now stand ON that lane, about 60 metres before the villa, at eye level (1.7 m above the gravel), looking along the lane towards the villa. 24 mm lens, horizon level and just above the middle of the frame, verticals perfectly straight.

The pale, compacted gravel lane fills the bottom of the frame and leads away from the camera, dipping very gently downhill and curving softly to the left, with fine tyre-smoothed tracks and scattered small stones. Low walls of irregular pale limestone run along both sides, with rosemary, lavender, lentisk and dry golden grasses spilling over them. Ancient olive trees stand behind the walls on both sides and two or three slender dark cypresses mark the bend. At the end of the curve, clearly visible but still distant, is the villa: the long wall of large pale limestone blocks, the thin flat roof slab floating above it, the two olive trees and the tall honey-oak door of image 2, small in the frame, right of centre. To the left, beyond the wall, the calm hazy sea and a distant pale headland.

The same light as image 1: late-afternoon golden hour, low warm sun from the left, long soft shadows of trees and walls lying across the gravel, light coastal haze. Deep layers from near to far (gravel and grasses close, trees, bend, villa, sea). Photorealistic, crisp focus everywhere, no motion blur, natural colours. No people, no cars, no poles, no signs, no text.
```

### Video 1: from the sky to the road

First frame: the estate from the air. Last frame: the road. 8 seconds. It plays when you click the villa.

```text
Start frame: the first image. End frame: the second image.

One single continuous FPV cinema drone shot, no cuts, no dissolves, no jumps. The camera starts high above the estate exactly on the first image, then accelerates smoothly forward and down over the coast towards the pale gravel lane that winds between the houses behind the large cliff-top villa. It dives in one long graceful descending arc, banking gently to the left as it comes round, the roofs, olive trees and dry-stone walls sweeping past below and beside it with strong natural parallax. It drops to just above the lane, the ground rushing closer, then levels out, rolls back to a level horizon and slows softly to a hover at eye level on the gravel lane between the two stone walls, looking along the curve to the villa's limestone entrance and oak door, finishing exactly on the second image.

The estate stays one real, solid place: the same houses, the same lane, the same sea and hills, the same late-afternoon golden light from start to finish. The camera never passes through roofs, walls, trees or ground. Photorealistic, like aerial cinematography for a luxury property film, 24 mm lens, natural motion blur at speed. No people, no cars, no text, no morphing.
```

### Video 2: from the road to the door

First frame: the road. Last frame: the front door. 10 seconds. From here, your scroll moves the camera.

```text
Start frame: the first image. End frame: the second image.

One single continuous camera take, no cuts, no dissolves, no jumps. A stabilised cinema camera glides forward along the pale gravel lane at eye level, at a steady smooth pace, always moving forward, never shaking.

0-5 s: from the first image the camera follows the lane exactly, keeping to the middle of the gravel, flowing round its gentle left-hand curve and slightly downhill with it. The dry-stone walls, rosemary, lavender and golden grasses slide past close on both sides with strong natural parallax; the big olive trees pass by at the sides; the sea stays calm on the left behind the trees.
5-8 s: the villa grows steadily nearer, its long limestone wall, floating flat roof slab and garden revealing themselves; the lane ends and the camera moves smoothly onto the irregular limestone path between two low stone walls.
8-10 s: the camera straightens up, centred on the tall closed oak door with its bronze pull between the two old olive trees, and slows gently to rest exactly on the second image. The door stays completely closed.

Rigid, solid architecture and landscape: walls, trees and the house keep their shape and place, nothing morphs or appears. The camera never touches walls or plants. Photorealistic high-end architectural visualisation film, late-afternoon golden Mediterranean light, 24 mm lens, level horizon, perfectly vertical lines. No people, no cars, no text.
```

### Video 3: from the door into the house

First frame: the front door. Last frame: the passage inside. 8 seconds.

```text
Start frame: the first image. End frame: the second image.

One single continuous camera take, no cuts, no dissolves, no jumps. A stabilised cinema camera glides straight forward at eye level, steady walking pace, never shaking, always moving forward.

0-3 s: along the stone path towards the one closed oak door; the tall door swings open inwards, smoothly and heavily, like solid timber, and comes to rest against the inner wall. Directly behind this door, immediately, is the INSIDE of the house: a long indoor passage with plain warm lime-plaster walls, a plaster ceiling and a polished stone floor, and the bright living room and the sea at its far end. There is only one door and one façade; no second door, no courtyard, no outdoor paving, no plants behind it.
3-5 s: the camera passes cleanly through the middle of the open doorway, the limestone reveal and the oak frame sliding past on both sides, and the light adapts naturally from warm sun outside to soft shade inside.
5-8 s: it travels down the indoor passage between the smooth plaster walls, warm sunlight falling in clean rectangles on the right wall, the living room growing larger ahead, finishing exactly on the second image, still gliding.

Rigid, solid architecture: the door frame, walls and furniture keep their shape and place. Photorealistic high-end architectural film, late-afternoon light, 24 mm lens, level horizon, vertical lines stay vertical. Nobody is there: no people, no shadows of people, no text, no morphing.
```

### Video 4: the walk through the house

First frame: the villa on the cliff. Last frame: the pool. 30 seconds, and the most expensive one, so get your pictures right first.

```text
Start frame: the first image. End frame: the second image. One single continuous camera take, no cuts, no dissolves, no jumps, the same house and the same afternoon light from first frame to last. The video begins exactly on the first image, frame for frame: same framing, same height. A slow, steady architectural glide (gimbal, eye level once on the ground): the camera descends gently from the cliff view towards the house, settles at eye level on the stone path, moves straight to the tall oak pivot door, which stands open, and passes through it into a long travertine passage; it continues without stopping into the double-height living pavilion (travertine floor, low linen sofas, stone piers, a wall of glass to the sea), crosses the living room slowly towards the open glass, steps out onto the travertine terrace, and glides along the long infinity pool towards its vanishing edge and the sea. The video must end exactly on the second image, frame for frame: same camera height, same distance, same framing. Real architecture, every surface consistent as the camera moves, quiet, calm pace, no people, no text, no camera shake.
```

### Video 5: through the bedroom

This one does use a third picture, only to show what the bedroom looks like. 15 seconds.

```text
Start frame: the first image. End frame: the second image. The third image shows the master suite the camera walks through; match its bed, linen, oak and stone. One single continuous camera take, no cuts, no dissolves, no jumps, the same house and the same afternoon light throughout. The video begins exactly on the first image, frame for frame. A slow, steady gimbal walk at eye level: from the double-height living room the camera turns gently right, passes between the stone piers and through a tall oak doorway into a short travertine corridor, and enters the master suite: a low bed in raw linen on a white oak platform, lime-plaster walls, a wall of glass onto the sea. It crosses the suite slowly past the foot of the bed towards the open glass, steps out onto the travertine terrace under the stone cantilever beside the infinity pool, and turns towards the sea. The video must end exactly on the second image, frame for frame: same camera height, same distance, same framing. Real architecture, every surface consistent as the camera moves, calm pace, no people, no text, no camera shake.
```

## Step 5. The interactive parts

### The estate where you choose a house

[5:46 in the video](https://youtu.be/xVByD3VrwmI?t=346) · sent to Claude Code

```text
Upgrade the Existing Website — Interactive Luxury Estate Discovery
I want you to significantly improve my existing luxury architectural website by introducing a new immersive, interactive opening experience.
Do not rebuild my website from scratch. First, thoroughly inspect the existing codebase, assets, animations, transitions, components, typography, visual identity and technical implementation.
I want to preserve the current website and extend the experience by introducing a larger architectural world before the existing hero section.
Reference:
https://motionsites.ai/design/villa-tour
Also carefully analyze the attached screenshots and my current website recording.
Use the reference for its interactive property selection, aerial composition, cinematic camera movement and sense of spatial immersion, but adapt everything to my existing architectural identity.
1. New immersive hero — The estate
Instead of immediately starting with the current single villa, the website should open with a breathtaking cinematic aerial view of an exclusive private residential estate.
Create an expansive, photorealistic environment featuring:

* Approximately 8–12 individually designed luxury residences.
* Contemporary architectural villas consistent with my existing property.
* Natural travertine, warm limestone, glass, wood and minimalist architecture.
* Curved roads and pedestrian pathways connecting the properties.
* Beautiful landscaped gardens, olive trees, rocks and natural vegetation.
* A large surrounding lake or coastline.
* Dramatic mountains in the distance.
* Realistic water reflections and subtle water movement.
* Atmospheric mist, natural shadows and soft cinematic sunlight.
* Environmental depth and realistic architectural proportions.

The environment should feel like an exclusive architectural destination, not a low-poly game, miniature toy village or generic 3D map.
Maintain the same premium visual quality, earthy color palette and architectural language as my current website.
2. Cinematic opening animation
When the website first loads, introduce the estate through a cinematic camera sequence.
Start from a high-altitude perspective overlooking the water and mountains. Slowly move the camera forward and descend to reveal the entire residential community.
The camera movement should feel like professional architectural drone cinematography.
Use natural acceleration and deceleration, subtle atmospheric movement and realistic perspective.
Once the opening sequence finishes, the user should have a clear overview of all available properties and be able to interact with them.
Avoid sudden camera movements, excessive rotation, artificial zoom effects or abrupt scene changes.
3. Interactive property selection
Make every residence individually interactive.
When the user hovers over a property:

* Highlight its actual architectural silhouette.
* Apply a subtle warm ivory or champagne-colored highlight.
* Reveal a refined floating location marker.
* Display the property's name and basic information.
* Optionally highlight the surrounding property boundary or connecting pathway.
* Slightly dim surrounding properties if it improves visual clarity.

The highlight must follow the actual 3D geometry or a precisely tracked property mask, rather than using a generic rectangular overlay.
Allow users to select different houses freely.
When a property is selected, reveal an elegant floating information panel containing:

* Property name.
* Architectural preview.
* Number of bedrooms.
* Interior surface area.
* Unique architectural features.
* Availability status.
* A CTA labeled "Explore residence."

Use fictional demonstration data where actual property information is unavailable.
The panel should feel editorial, minimal and luxurious. Avoid heavy glassmorphism, excessive blur and generic dashboard styling.
4. Seamless cinematic transition into the selected villa
This is the most important part of the experience.
When the user selects a villa and clicks "Explore residence," initiate a continuous cinematic camera journey.
The camera should:

1. Focus on the selected property.
2. Smoothly descend from the aerial perspective.
3. Travel naturally through the estate toward the property.
4. Move closer to the villa while gradually revealing its architectural details.
5. Pass over the surrounding landscape or follow the approach pathway.
6. Slowly adjust its angle and altitude.
7. Arrive at the exact composition of my existing villa hero section.

The final camera position, lighting, architecture and landscape must align with the beginning of the current website.
I do not want a simple fade, page redirect, scale animation or fake zoom into a static image.
The visitor should genuinely feel as though they are flying from the estate overview toward their selected residence.
If multiple rendering techniques are necessary, carefully match the camera position, perspective, lighting and architecture so the transition remains invisible.
5. Preserve my existing villa experience
Once the camera arrives at the selected residence, continue with my existing website experience.
Preserve:

* My current luxury villa hero.
* The existing typography and editorial layout.
* The cinematic entrance pathway.
* The transition through the entrance door.
* The interior architectural reveal.
* The Travertine material section.
* The interactive time-of-day experience.
* The illuminated swimming pool and water effects.
* The existing architectural information.
* The landscape and property details.
* The final CTA and footer.

Improve existing animations only where necessary to create better continuity.
Do not remove or unnecessarily redesign sections that are already working.
The first selectable residence should correspond exactly to my existing villa. For additional residences, reuse the existing tour framework with genuinely distinct property data and matching assets where available. Do not pretend different properties have unique tours if they all use the same footage.
6. Return to the estate
Add a discreet "Back to estate" navigation control that remains accessible throughout the property experience.
When activated, smoothly transition back toward the aerial estate overview.
Ideally, reverse the cinematic camera journey or create an equally seamless fly-out sequence.
The user should be able to explore another property without refreshing the website.
Add a small interactive estate minimap if it improves navigation without distracting from the architecture.
7. Visual direction and UI
Maintain the sophisticated editorial identity of my current website.
Use:

* Elegant oversized serif typography.
* Minimal sans-serif supporting text.
* Warm ivory, charcoal, muted earth tones and natural stone colors.
* Generous negative space.
* Thin borders and subtle dividers.
* Minimal navigation.
* Refined hover interactions.
* Cinematic full-screen compositions.

Suggested opening copy:
A place beyond the ordinary.
An exclusive collection of residences where architecture, nature and stillness coexist.
CTA: "Discover the estate"
Once the estate is revealed, allow the visitor to select a residence directly.
Avoid bright orange highlights from the reference. Instead, create a more sophisticated visual language consistent with my existing design.
8. Technical approach — prioritize real spatial interaction
Before implementing anything, determine which technical approach can achieve the highest visual quality with the existing codebase.
My preference is to create a genuine interactive 3D environment using Three.js or React Three Fiber where practical.
Consider using:

* High-quality GLB/GLTF architectural models.
* Realistic PBR materials.
* HDRI environment lighting.
* Terrain geometry and natural elevation.
* Instanced vegetation.
* Realistic reflective water shaders.
* Raycasting for individual property selection.
* GSAP for cinematic camera choreography.
* Spline-based camera paths.
* Atmospheric fog and volumetric-style lighting.
* Level of detail and progressive asset loading.
* Carefully controlled post-processing.

However, do not sacrifice photorealism just to make everything entirely Three.js.
If a hybrid approach combining real-time 3D, photorealistic prerendered sequences and interactive overlays achieves better results, use it where appropriate.
For hybrid sequences, ensure that each selectable property has a correctly matched camera path or corresponding transition. Do not use one generic fly-through for every residence.
Keep the aerial estate genuinely interactive. It must not be just a static background video with arbitrary clickable hotspots.
Use existing assets whenever possible. Inspect the available skills, MCP tools and asset-generation capabilities before choosing an implementation approach.
9. Responsive behavior and performance
Make the entire experience work smoothly on desktop and mobile.
On desktop, allow property selection through hover and click.
On mobile, support tap selection, touch controls and simplified camera movement.
Include:

* Progressive loading.
* Optimized textures and compressed models.
* Adaptive rendering quality.
* Responsive information panels.
* Reduced-motion accessibility support.
* A lightweight fallback for devices that cannot render the full 3D experience.
* Smooth transitions without freezing, flashing or blank frames.

10. Execution and quality control
First, audit my current project and study the reference.
Then:

1. Establish the masterplan and architectural environment.
2. Build the new aerial estate hero.
3. Implement individually selectable residences.
4. Create the property information interface.
5. Develop the cinematic camera fly-through.
6. Connect the new experience to my existing villa hero.
7. Implement return navigation.
8. Test the complete journey on desktop and mobile.
9. Refine the lighting, textures, camera movement and visual continuity.

Implement the improvements directly into my existing project. Do not simply provide a plan or explanation.
Test the website in the browser and visually inspect every transition.
The final result should feel like a combination of a premium architectural film, an interactive real estate masterplan and a high-end immersive website.
I want an award-quality experience with a strong visual wow factor, realistic architecture, meaningful interaction and seamless cinematic storytelling.
No generic AI-generated layouts, low-poly geometry, placeholder buildings, disconnected scenes or unnecessary redesigns.
Make the entire experience feel like one coherent architectural world.
```

### New sections in Three.js: the pool and the night sky

[6:44 in the video](https://youtu.be/xVByD3VrwmI?t=404) · sent to Claude Code

```text
Can we add 1-2 more sections, this time with three.js, scroll gsap driven, make the new section creative and unique. the whole landing page should be at least 8/10 or even 9/10
```

### The light and the night

[7:09 in the video](https://youtu.be/xVByD3VrwmI?t=429) · sent to Claude Code

```text
can we improve these 2 section, each section must be wow. Something original creative and wow factor, rate as 9/10.
```

## Step 6. Transitions and polish

### A transition for every section

[8:10 in the video](https://youtu.be/xVByD3VrwmI?t=490) · sent to Claude Code

```text
I don't want a basic vertical scroll. I want all section have their own creative gsap scrolling trigger with wow transition for each section. make a  rate of 9/10
```

### Short ones that helped

After the brief, one line is often enough. These were sent one at a time.

```text
make sure all the room is sharp
```

```text
need padding here between text and picture.
```

```text
improve the footer make it more interesting
```

---

Villa Solenne is not a real place. The pictures and videos of the house are AI-generated.
