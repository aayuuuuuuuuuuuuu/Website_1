# Rainy Café Interactive Experience — Generation Prompt

Create a **single-page interactive romantic storytelling website** using:

- HTML
- TailwindCSS CDN
- Vanilla JavaScript only
- No frameworks
- No external libraries
- GitHub Pages compatible
- All code inside one `index.html`

The site should feel like a **quiet late-night café conversation** — warm, slow, personal.

Performance and emotional pacing matter more than visual complexity.

---

## 🎵 Background Music System (Very Important)

There is a background audio file:

`assets/audio/version_1.mp3`

Rules:

1. The page must load in silence.
2. Music must ONLY start after the user clicks **Enter the café** (browser autoplay policy).
3. Music must fade in gradually over 3 seconds.
4. Maximum volume = 0.6
5. During emotional final message → lower volume to 0.2 smoothly
6. Music loops continuously
7. Never abruptly stop or restart
8. If user switches tab → music keeps playing
9. No visible audio controls

The music should feel like atmosphere, not a song.

---

## 🌧️ Scene 1 — Outside the Café (Landing)

Background image: `assets/images/cafe_outside.jpg`

Requirements:

- Full screen cover
- Dark blue gradient overlay
- Gentle rain visual effect (lightweight CSS animation)
- Centered glowing button:

> Enter the café ☕

Button style:
- rounded-xl
- warm glow
- breathing animation (scale 1 → 1.04 → 1)

On click:
- start background music (fade in)
- fade rain
- blur transition
- crossfade to inside café (2 seconds)
- no reload

---

## ☕ Scene 2 — Inside the Café

Background image: `assets/images/cafe_inside.jpg`

Add:
- warm vignette overlay
- subtle floating dust particles

Top center small text:

> 10:42 PM • Rainy Evening

Bottom center glass dialogue box:
- rounded-xl
- backdrop blur
- translucent warm dark color
- max-width 680px
- mobile responsive

---

## ⌨️ Typewriter Dialogue System

- Show one message at a time
- Character-by-character typing
- Cannot skip while typing
- Click/tap anywhere to continue
- After every 3–4 messages → 1 second pause
- Prevent spam click skipping
- Mobile compatible

---

## Story Text (Use Exactly)

```js
messages = [

"I started noticing life more after knowing you.",
"Little things stopped feeling little.",

"You never told me what to do…",
"but impossible things stopped feeling impossible.",

"Half the time I didn’t even have a point.",
"You still listened like it mattered.",

"Your voice slows my thoughts down.",
"And your laugh fixes days you didn’t know were broken.",

"You live without hesitating much.",
"Being around that made me braver too.",

"You see things clearly.",
"It made me understand myself better.",
"The growth felt natural — like it was already there.",
"You just helped me notice it.",

"You’re naturally kind to people in small ways.",
"I’ve learned a lot from watching that.",

"You made me trust people a little more again.",
"Please don’t lose that part of you.",

"I don’t know the ideal frequency for two people to talk…",
"But I know I want your presence in my world.",

"I just know meeting you was a really good thing in my life."

]
```

---

## 🌟 Final Moment

After last message:
- lower music volume to 20%
- wait 2 seconds

Show centered:

**Would you like another coffee?**

Buttons:

`Of course ☕`
`Maybe later`

---

### If Of course ☕
Screen warms slightly:

> I was hoping you'd stay a little longer.

Fade to:

> Thank you for the time we shared here.

---

### If Maybe later
Button gently shakes:

> I’ll still keep this table for you.

(No rejection tone allowed)

---

## 🎨 Effects

- Smooth fade transitions
- Hover glow
- Floating particles
- Soft animations only
- No popups, no scrolling UI
- Must run smoothly on mobile

---

## File Structure

Single file only:

`index.html`

Audio:

`assets/audio/version_1.mp3`

Images:

`assets/images/cafe_outside.jpg`
`assets/images/cafe_inside.jpg`

---

## Emotional Goal

User should feel:

**calm → curious → warm → quietly moved**

Not confession.
Not pressure.
Just a moment someone prepared for them.

---

**END OF PROMPT**

