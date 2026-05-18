# UGC Production Standards


## Video Quality Requirements


### Resolution & Format

- Aspect ratio: 9:16 (vertical, mobile-optimized)

- Minimum resolution: 1080x1920

- Frame rate: 24-30 fps

- Duration: 15-60 seconds (sweet spot: 30-45 seconds)


### Lighting Standards


**Natural Light:**

- Soft, diffused window light

- Golden hour quality for warm authenticity

- Avoid harsh shadows

- Face should be evenly lit


**Artificial Light:**

- Ring light: 18" minimum, positioned eye-level

- Softbox: 24"x24" for professional look

- 3-point lighting for high-end UGC

- Color temperature: 5000-5600K (daylight balanced)


### Camera Work


**Shot Types:**

- Close-up: Face fills 70% of frame

- Medium close-up: Head and shoulders

- Medium: Waist up

- Wide: Full body (rare in UGC)


**Camera Movement:**

- Static: 60% of winning UGC

- Subtle handheld: 30% (adds authenticity)

- Slow push-in: 10% (builds intensity)

- Avoid: Fast movements, shaky footage, zooms


**Angles:**

- Eye-level: 70% (most authentic)

- Slightly above: 20% (flattering)

- Slightly below: 10% (authoritative)

- Avoid: Extreme angles


### Setting Standards


**Background Requirements:**

- Real environments (bedroom, kitchen, living room, car, outdoors)

- Avoid: Plain walls, obvious studios

- Depth: Slight blur for focus on subject

- Props: Natural, not staged

- Lighting: Consistent with environment


**Popular Settings by Product Type:**

- Beauty/Skincare: Bathroom, bedroom, natural light

- Health/Supplements: Kitchen, morning light

- Tech/Gadgets: Desk setup, modern interior

- Fashion: Bedroom, natural light, closet

- Food/Beverage: Kitchen, dining area


### Performance Standards


**Energy Levels (1-10 scale):**

- High Energy (8-10): Fitness, beauty, excitement-driven

- Medium Energy (5-7): Problem-solution, testimonials

- Low Energy (2-4): Intimate, vulnerable, serious topics


**Authenticity Markers:**

- Natural speech patterns (um, uh, you know)

- Genuine emotional expressions

- Casual gestures and movement

- Direct eye contact with camera

- Conversational tone (talking to a friend)


**What to Avoid:**

- Over-scripted delivery

- Unnatural enthusiasm

- Stiff body language

- Reading from script

- Professional acting quality (paradoxically worse)


## Script Standards


### Structure (30-45 second video)


**0-3 seconds: HOOK**

- Grab attention immediately

- Promise value or solution

- Create curiosity or urgency


**3-10 seconds: PROBLEM/RELATE**

- Identify with viewer's pain point

- Show you understand their struggle

- Build connection


**10-35 seconds: SOLUTION/DEMO**

- Introduce the product naturally

- Show it in use (if applicable)

- Explain key benefits (2-3 max)

- Include social proof or personal result


**35-45 seconds: CALL-TO-ACTION**

- Clear next step

- Create urgency

- Make it easy to act


### Script Tone


**Conversational Words:**

- "You know what?"

- "Here's the thing..."

- "I'm telling you..."

- "Literally"

- "Honestly"

- "So basically"


**Avoid:**

- Corporate jargon

- Overly formal language

- Marketing speak

- Superlatives without proof


### Script Length

- 100-130 words for 30 seconds

- 150-180 words for 45 seconds

- 200-230 words for 60 seconds


## Sora 2 Prompt Best Practices


### Prompt Structure Priority


1. **Character First** (most important for consistency)

2. **Setting** (establishes context)

3. **Action** (what's happening)

4. **Camera work** (how it's captured)

5. **Lighting** (mood and quality)

6. **Script** (what's being said)

7. **Technical specs** (format requirements)


### Specific vs. Generic


**DON'T:**

"An attractive woman in her 20s talks about a product in a nice room"


**DO:**

"A 26-year-old woman with an oval face, warm brown almond-shaped eyes, a straight nose with a slightly rounded tip, full lips with a defined cupid's bow, light olive skin with a few freckles across the bridge of her nose, and shoulder-length wavy brown hair with caramel highlights. She sits in a bright, minimalist bedroom with white walls, a plant in the background, and soft morning light from a window to her left..."


### Character Consistency Keywords


**Include these in every prompt:**

- Exact age appearance (not range)

- Precise face shape

- Detailed eye description (shape, color, spacing)

- Nose structure specifics

- Lip fullness and mouth proportions

- Skin tone with undertone

- Distinctive features (freckles, moles, smile lines)

- Hair color, texture, and style


### Environmental Details


**Bedroom UGC:**

"Modern minimalist bedroom, white walls, natural wood furniture, green plants on nightstand, sheer white curtains with morning sunlight filtering through, unmade bed in soft focus in background, creating authentic 'just woke up' vibe"


**Kitchen UGC:**

"Bright modern kitchen, white subway tile backsplash, marble countertops, stainless steel appliances slightly out of focus, morning sunlight from window to the right casting soft shadows, coffee maker and fruit bowl visible in background"


### Lighting Descriptions


**Natural Light:**

"Soft, diffused natural light from a large window camera-left, creating gentle shadows that define facial features, warm color temperature suggesting late morning, no harsh highlights"


**Ring Light:**

"Circular catch lights in eyes from 18-inch ring light positioned slightly above eye level, even illumination across face, soft shadow falloff, creating professional yet authentic look"


## Quality Control Checklist


Before finalizing any prompt:


**Character Consistency:**

- [ ] All 9 character pillars documented

- [ ] Specific measurements and proportions

- [ ] Distinctive features noted

- [ ] Age appearance is precise


**Production Quality:**

- [ ] Lighting source and quality described

- [ ] Camera angle and movement specified

- [ ] Background/setting detailed

- [ ] Aspect ratio noted (9:16)


**Authenticity:**

- [ ] Setting feels real, not staged

- [ ] Performance energy appropriate for product

- [ ] Script sounds conversational

- [ ] No marketing jargon


**Technical:**

- [ ] Duration specified

- [ ] Format requirements included

- [ ] All prompt sections completed

- [ ] No placeholder text


## Output Organization


Save all assets to:

/mnt/user-data/outputs/ugc-library/ ├── prompts/ │ ├── [Character]-[Setting]-[Type]-[Date].txt ├── analysis/ │ ├── [Product]-[HookType]-[Date].md ├── hooks/ │ ├── [Product]-[Variation]-[Date].txt ├── characters/ │ ├── [Character]-Profile.md └── reference-videos/ ├── [Product]-[Date].mp4 (if uploaded)