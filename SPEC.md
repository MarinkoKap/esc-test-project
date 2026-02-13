# Eurovision Artist Manager - Game Specification

## 1. Project Overview

**Project Name:** Eurovision Artist Manager  
**Project Type:** Browser-based management simulation game  
**Core Functionality:** Players manage a fictional Eurovision artist through the competition season, making strategic decisions about song selection, staging, marketing, and rehearsals to maximize their chances of winning.  
**Target Users:** Casual gamers, Eurovision fans, music enthusiasts

---

## 2. UI/UX Specification

### Layout Structure

**Screen Layout (Single Page Application):**
- **Header** - Game title, current round indicator, player stats bar
- **Main Content Area** - Split into two columns:
  - Left (60%): Current action/decisions panel
  - Right (40%): Artist status dashboard
- **Footer** - Action buttons, navigation

**Responsive Breakpoints:**
- Desktop: 1200px+ (two-column layout)
- Tablet: 768px-1199px (stacked layout)
- Mobile: <768px (single column, collapsible panels)

### Visual Design

**Color Palette:**
- Background: `#0a0a1a` (deep space navy)
- Primary: `#e10098` (Eurovision pink/magenta)
- Secondary: `#1e3a5f` (stage blue)
- Accent Gold: `#ffd700` (winner gold)
- Accent Cyan: `#00d4ff` (neon highlight)
- Text Primary: `#ffffff`
- Text Secondary: `#b8c5d6`
- Success: `#00ff88`
- Warning: `#ffaa00`
- Danger: `#ff4757`

**Typography:**
- Headings: "Orbitron", sans-serif (futuristic Eurovision feel)
- Body: "Exo 2", sans-serif
- Stats/Numbers: "Share Tech Mono", monospace
- Title size: 2.5rem
- Section headers: 1.5rem
- Body text: 1rem
- Small text: 0.85rem

**Spacing System:**
- Base unit: 8px
- Small: 8px
- Medium: 16px
- Large: 24px
- XL: 32px

**Visual Effects:**
- Neon glow on primary elements (box-shadow with pink/cyan)
- Gradient overlays on backgrounds
- Pulsing animation on important buttons
- Stage light effects in header (CSS animated)
- Particle effects for celebrations

### Components

**Stats Bar:**
- Fan Count (heart icon)
- Talent Level (star icon)
- Money Budget (coin icon)
- Energy (lightning icon)
- Press Rating (newspaper icon)

**Artist Dashboard:**
- Artist avatar/photo area (stylized silhouette)
- Current song info
- Stats with animated progress bars
- Mood indicator

**Decision Cards:**
- Card style with glow border on hover
- Choice buttons with icon + text
- Risk/reward indicators

**Event Notifications:**
- Slide-in from right
- Color-coded by type (success/warning/danger)
- Auto-dismiss after 5 seconds

**Results Screen:**
- Full-screen overlay
- Animated score reveal
- Country rankings table
- Winner celebration animation

---

## 3. Functionality Specification

### Core Game Loop

The game spans 6 rounds representing the Eurovision season:
1. **Audition** - Select your artist and country
2. **Song Selection** - Choose song style and theme
3. **Rehearsal** - Practice and improve performance
4. **Promotion** - Marketing and fan engagement
5. **Semi-Final** - The competition begins
6. **Grand Final** - Final showdown

### Player Stats (5核心属性)

| Stat | Description | Range |
|------|-------------|-------|
| Fan Count | Number of supporters | 0-1,000,000 |
| Talent | Performance skill | 0-100 |
| Money | Budget available | €0-€500,000 |
| Energy | Artist stamina | 0-100 |
| Press Rating | Media perception | 0-100 |

### Game Actions Per Round

**Round 1 - Audition:**
- Choose artist name (custom input)
- Select country from 10 options (with different odds)
- Countries: UK, Sweden, Ukraine, Italy, France, Spain, Germany, Norway, Netherlands, Australia

**Round 2 - Song Selection:**
- 4 song styles: Pop Banger, Ballad, Dance Track, Folk/Traditional
- Each style has different stat requirements and risk levels
- Name your song

**Round 3 - Rehearsal:**
- 3 training options: Vocal Training (+Talent), Choreography (+Energy efficiency), Stage Presence (+Press)
- Each costs Money and Energy

**Round 4 - Promotion:**
- 3 marketing options: Social Media Campaign, TV Interview, Fan Meet & Greet
- Each affects different stats

**Round 5 - Semi-Final:**
- Automated performance based on stats
- Need Press + Talent threshold to qualify
- Viewer votes determine advancement

**Round 6 - Grand Final:**
- Final performance
- Points from: Jury (Talent), Public (Fan Count), Press (Press Rating)
- Random event can boost or hurt final score

### Random Events

- Viral social media post (+Fans, +Press)
- Vocal strain (-Energy, -Talent temporarily)
- Stunning performance rehearsal (+Talent, +Press)
- Bad press scandal (-Press)
- Fan donation (+Money)

### Win Conditions

- **Victory:** Place 1st in Grand Final
- **Podium:** Place 2nd or 3rd
- **Qualified:** Make it to Grand Final
- **Eliminated:** Fail to qualify from Semi-Final

### User Interactions

- Click/tap on decision cards
- Hover effects on all interactive elements
- Keyboard navigation support (Tab, Enter)
- Sound toggle button

---

## 4. Acceptance Criteria

### Visual Checkpoints
- [ ] Neon glow effects visible on primary buttons
- [ ] Stats display with animated progress bars
- [ ] Stage light animation in header area
- [ ] Smooth transitions between rounds
- [ ] Responsive layout works on mobile

### Functional Checkpoints
- [ ] Can complete full game through all 6 rounds
- [ ] Stats update correctly after each action
- [ ] Random events trigger appropriately
- [ ] Semi-final and final results calculated correctly
- [ ] Game over screen shows with final ranking
- [ ] Can restart game after completion

### Edge Cases
- [ ] Handle 0 money scenario
- [ ] Handle max stats scenario
- [ ] Prevent negative values
- [ ] Handle rapid clicking

---

## 5. Technical Implementation

**Stack:** Single HTML file with embedded CSS and JavaScript  
**External Resources:**
- Google Fonts: Orbitron, Exo 2, Share Tech Mono
- No external JS libraries required

**Game State:**
- Stored in JavaScript object
- No persistence (refresh restarts)
