# Coffee Personality Quiz - Requirements Document

## Project Overview
Interactive web-based quiz that helps Basecamp Coffee members discover their coffee personality and receive personalized recommendations. This is the foundation for turning around the failing loyalty program from a transactional points system to a personality-based community experience.

---

## Quiz Flow

### Entry
- Members land on quiz
- See friendly welcome with emoji icon
- Progress indicator (Question X of 5)
- Clear, inviting question with answer options

### Questions
- 5 total questions
- Mix of styles: pop culture, lifestyle, and abstract questions
- Each question has 4 answer options
- Progress indicator updates with each question

### Results
- Single result card format: "You're a [Personality Type]! Your coffee: [Recommended Drink]"
- Shows their personality with accompanying coffee recommendation
- Clear, celebratory presentation
- Invitation to explore more or share

---

## Personality Types & Coffee Recommendations

| Personality Type | Coffee Recommendation | Key Traits |
|---|---|---|
| **Cozy Classic** | Medium Roast Drip | Comfortable, traditional, reliable, values simplicity |
| **Health Nut** | Oat Milk Americano | Conscious, wellness-focused, ethical, mindful |
| **Indulgent Treat** | Mocha with Whip | Luxurious, pleasure-seeking, fun-loving, celebratory |
| **Sweet Enthusiast** | Caramel Latte | Social, cheerful, playful, loves comfort with a twist |

---

## Question Style

**Format:** Mix of everything
- Pop culture references and relatable scenarios
- Lifestyle choices and habits
- Abstract/personality-based questions
- All questions map clearly to personality types

**Question Count:** 5 questions
**Answer Options:** 4 per question (one for each personality)

---

## Visual Design

### Style: Warm & Cozy (Style 4)

**Color Palette:**
- Background Gradient: Milk chocolate browns (#a08968 → #8b6f47)
- Container: Warm cream (#f9f4ed)
- Button Gradient: Caramel/latte browns (#c9a97a → #b89968)
- Text (Dark): #4a3f35, #5d4f42
- Text (Light): #9d8b7a, #6b5742

**Typography:**
- Primary Font: Trebuchet MS / Arial Rounded MT Bold / Century Gothic / Avenir (very rounded, friendly)
- Sizes: H1 32px (bold), Question 19px (medium weight), Options 15px (medium weight)

**Components:**
- Container: Rounded corners (20px radius), warm cream background
- Buttons: Nested/inset style (pressed-in look), rounded corners (14px), coffee brown gradients
- Button Hover: Shadows shift, darker gradient, Y-translate down 1px
- Button Active: Even deeper inset effect, Y-translate down 2px
- Overall feel: Warm, inviting, tactile, cozy

**Emoji:** Coffee cup emoji (☕) in title

---

## Display Logic

### Result Format
**Single Recommendation (Option A):**
```
You're a [Personality]!
Your coffee: [Coffee Drink]
```

Example: "You're a Cozy Classic! Your coffee: Medium Roast Drip"

### No Percentages
- Clean, simple result
- No "80% Cozy" breakdown
- Single identity feels more meaningful and shareable

---

## Technical Specifications

### Platform
- Web-based (responsive, mobile-friendly)
- Single HTML/JavaScript file or simple Next.js component
- Works on all devices

### Data Structure
- 5 questions, each with 4 answer options
- Each answer maps to one of 4 personality types
- Result determined by counting which personality got the most votes

### Required Assets
- Quiz questions (5)
- Answer options (20 total: 5 questions × 4 answers)
- Personality type names (4)
- Coffee drink recommendations (4)

---

## Metrics to Track

- Quiz completion rate
- Personality type distribution (which types are most common)
- Time to complete quiz
- Result sharing intent (if "share" feature added)
- Members who return after taking quiz

---

## Success Criteria

- Clear, inviting interface that feels like Basecamp
- All 4 personality types receive equal distribution (roughly 25% each)
- Quiz takes 2-3 minutes to complete
- Result feels personal and shareable
- Members want to know their "type"

---

## Not Included (Phase 2+)

- Recommendations engine (personalized drink suggestions based on type)
- Community features (seeing what type others are)
- Retake quiz functionality
- Social sharing buttons
- Rewards tied to personality types

These are valuable additions but belong in future phases after validating the core concept.

---

## Brand Voice

- Warm, authentic, community-focused
- Playful but not over-the-top
- Welcoming and genuine
- Respectful of member's time
- Coffee-knowledgeable without being pretentious

**Examples of good voice:**
- "Hey there! Let's find your coffee personality"
- "See you soon!"
- Emoji use that feels natural

---

## Timeline & Next Steps

1. ✅ Finalize specifications (COMPLETE)
2. → Generate quiz questions
3. → Create interactive quiz (Next.js or HTML/JS)
4. → Test with beta group
5. → Launch to full member base
6. → Measure retention metrics

---

## Links & References

- [Comprehensive Research Synthesis](../analysis/comprehensive-research-synthesis.md) - Why this approach works
- [Campaign Salvage Report](../analysis/campaign-salvage-report.md) - What didn't work
- [Synthesis Feedback](../reviews/synthesis-feedback.md) - Perspectives that informed this solution
- [Style Preview](./style-preview-4.html) - Visual design reference
