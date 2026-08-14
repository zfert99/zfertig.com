# zfertig.com — full text archive

Captured 2026-08-11 from the live rendered DOM (not the served HTML source), desktop viewport,
after full scroll so lazy-loaded sections were present.

Site title pattern: every page uses `<TITLE> | My Site` — the Wix default site name was never
changed. Footer on every page: `© 2023 BY ZACK FERTIG`.

---

## Site structure

**Main nav (present on all 12 pages):**

| Label | URL |
|---|---|
| ZF (logo) | / |
| ABOUT | /about |
| PORTFOLIO | /portfolio |
| OTHER WORK | /other |
| CONTACT | /about ← **same destination as ABOUT** |
| EXPLORABLES | /blank |

Note: CONTACT and ABOUT both point at `/about`. There is no separate contact page and no contact
form anywhere on the site — "LET'S PLAY! / FEEL FREE TO CONTACT ME" on /about is the entire
contact affordance, with no email address or form attached to it.

**Footer (all pages):** GAMES → /portfolio · ABOUT & CONTACT → /about · © 2023 BY ZACK FERTIG · BACK TO TOP
**Footer social:** github-02 → github.com/zfert514 · codepen-02 → codepen.io/zfert514 · LinkedIn → linkedin.com/in/zacharyfertig/

**Game prev/next chain** (the only way to reach several pages):

```
shout → trees → avocadad → jobzilla → quick → security → shout
```

`/quick` and `/security` are reachable *only* through this chain — nothing on the home page or
portfolio page links to them. `/general-8` ("Is it the top 250") has no inbound link at all.

---

## / — HOME

- **Logo:** ZF
- **H1:** GAME DESIGNER | SOFTWARE DEVELOPER
- ZACK FERTIG
- Bringing life and games together

### Graduate Capstone
Shout! | iOS | 2022
→ *Follow My Journey* links to /shout

### MY PORTFOLIO

**01 — THIRD-PERSON SIMULATOR**
**JOBZILLA SIMULATOR** · INDEPENDENT

> A simulator of being a little too big for your office space. Play as a monster trying to get through his day. Try to complete all the tasks to go home early!

*View Game* → /jobzilla

**02 — QUEST**
**WHERE THE TREES LOOK LIKE MONSTERS** · PROGRAMMER

> Made across a semester, this game demo is the product of collaboration across several majors. Though unfinished, the process of making this game was very rewarding.

*View Game* → /trees

**03 — CASUAL GAME**
**AVOCADAD**

> Combining 2D and 3D assets, this 2 level game is a fun little adventure about an avocado retrieving his children from the forest.

*View Game* → /avocadad

*VIEW ALL GAMES* → /portfolio

### OTHER WORK
*VIEW OTHER WORK* → /other

---

## /about — ABOUT

- **H1:** ZACK FERTIG
- GAME DESIGNER

### ABOUT ME

> Passionate and motivated. I am continually striving to expand my knowledge base, improve my techniques, and broaden my skill set. Every new experience is an opportunity to grow. Each of my projects, both solo and collaborative, have been instrumental in this growth. Providing me the skills, work ethic and creativity necessary to compete in my field. I hope you enjoy my portfolio. Please feel free to get in touch with any questions or to discuss anything further.

### RESUME
*FULL RESUME* → https://www.zfertig.com/_files/ugd/adf027_029d6a640366456da1638c0f95498587.pdf

### EDUCATION

- **2021** — BA Computer Science & Mathematics, Elon University
- **2022** — MA Interactive Media, Elon University

### SKILLS

**Advanced:** Adobe Suite, Unity 3D, Unreal Engine, Swift, Agile, Scrum, Full Stack Web Development
**Proficient:** Maya, VR/AR Development, SQL, Database Management, Java, Python, Android Development

### PROFESSIONAL EXPERIENCE AND INTERNSHIPS

**Epic Games** — August 2022 to Present
*QA Tester – Epic Online Services, Cary, NC*
Perform tests and problem solved to find and communicate issues in the Epic Online Services SDK.

- Execute test cases with attention to detail to help ensure the quality of the product
- Perform both functional and subjective testing and separate the two properly
- Thoroughly investigate and analyze issues to find root causes

**Center for Design Thinking** — September 2021 to July 2022
*Web Developer and Graphic Designer, Elon, NC*
Manage all aspects of the website, including creating new pages and inserting multimedia content.

- Create graphics and promotional material for workshops and events which are posted online and printed for display on campus
- Design and create promotional objects using a laser engraver and 3D printers
- Automated the organization, tracking, and registration process for workshops

**Niños de Nueva Esperanza** — Fall 2021
*Web Developer and Social Media Specialist, Toa Baja, Puerto Rico*

> Collaborated with a team of seven graduate students assisting at Niños de Nueva Esperanza, a nonprofit that bridges academic, psychosocial, and extracurricular support gaps to children and youth in the Sabana Seca area of Toa Baja, Puerto Rico. In this graduate-level work simulation, the team created a new website and managed all Social Media accounts.

- Created mockups and wireframes for an online platform
- Built a new website and organized web content with video clips and pictures
- Developed a social media messaging strategy and created messages that were consistent in tone and design; designed graphics for use on the website and social media platforms

**Biobeat Technologies** — Spring/Summer 2021
*iOS Developer Intern, Petah Tikvah, Israel*

> Biobeat's monitoring platform measures vital signs in real-time using wireless, non-invasive, medical-grade technology. During the pandemic, the need for remote viewing of a patient's vital signs was essential to the safety of hospital staff, and Biobeat grew exponentially.

- Identified issues and optimized opportunities in the iOS platform, fixed bugs for new features and Bluetooth connectivity, and managed communication between the application and web platforms

### VOLUNTEERING

**Elon Esports** — Fall 2019 to Spring 2022
*Event Chair, Elon, NC*
Led a team of volunteers to complete specific tasks related to various charitable events. Manage social media accounts, including Twitter and Instagram. Create marketing materials to advertise events—liaison for collaboration with clubs and sponsors.

- Organize weekly, monthly, and annual social events
- Host charity events such as the Extra LifeStream for a children's hospital

**North Carolina Congressional Applications Development Competition** — Fall 2020
*Co-Judge, Elon, NC*
Selected to work alongside a highly-regarded professor to analyze the submitted applications and choose a competition winner.

**Positive Attitude Youth Center** — Fall 2018 & Spring 2019
*Volunteer Leader, Elon, NC*
Managed groups of volunteers and worked one-on-one with students at the Western Alamance High School and the Harvey R. Newlin Elementary School.

- Helped students with one-on-one tutoring and coaching for specific needs or areas identified as needing improvement
- Shadowed and assisted teachers who graciously allowed me to teach math lessons and facilitate experiential activities with the students

**Elon University Crime Studies Club** — Fall 2017 & Spring 2018
*Treasurer, Elon, NC*

- Worked collaboratively with club leaders to plan budgets and resources needed for events
- Maintained budget and securely managed club funds

### LET'S PLAY!
FEEL FREE TO CONTACT ME FOR FUTURE WORK AND PARTNERSHIPS

---

## /portfolio — PORTFOLIO

- **H1:** PORTFOLIO

No body copy. The entire page is an image grid — 6 project tiles rendered as images with no
alt text and no link text. **This page carries zero recoverable writing**; if you rebuild it,
the project titles have to come from the individual game pages below.

---

## /shout — SHOUT!

- **H1:** SHOUT!
- **ROLE:** Independent
- **YEAR:** 2022
- **GENRE:** Card Game
- **PLATFORM:** iOS

### DESCRIPTION

> Shout! is a fast-paced game of speed recall for 3 to 8 players. When your symbol appears on the phone, shout an example before anyone else to win. Play Shout Classic for the traditional game experience or switch to Shout Learn and use custom flashcards to level up your studying!

*BETA LINK* → https://testflight.apple.com/join/xwV3IaFn

### The Making of Shout!

Created by Zack Fertig
Art by Patrick Hanrahan → https://patrickhanrahandesign.com/

Section headings (each is an image-heavy block with no body copy):
**RESEARCH · DESIGN · PROTOTYPE · TESTING · PRODUCT · GAMEPLAY**

> Note: this is the richest page on the site — 41 distinct source images against 140 served
> transform variants. The process story is told entirely in pictures; there is no prose under
> any of those six headings.

*NEXT GAME* → /trees

---

## /trees — WHERE THE TREES LOOK LIKE MONSTERS

- **H1:** WHERE THE TREES LOOK LIKE MONSTERS
- **ROLE:** Programmer
- **YEAR:** 2021
- **GENRE:** Quest
- **PLATFORM:** WebGL

### DESCRIPTION

> Developed in a team using scrum and agile practices, Where the Trees Look Like Monsters is a single player, bullet hell type of game that utilizes a third person point of view, isometric camera that smoothly follows the player as they move. Where the Trees Look Like Monsters, is set in the Black Forest in Germany in the late 19th century. The player will navigate through various randomly selected levels where they will fight various enemy types, and build up their arsenal of weapons and accessories. These in which will grant the player added abilities, passives, and buffs to bring with them as they go. On death, players will lose all their items and be reset back to the first level, causing players to constantly weigh the cause and effect of their actions as they progress.

Section headings: **LEVEL DESIGN · ITEMS**

*PREVIOUS GAME* → /shout · *NEXT GAME* → /avocadad

---

## /avocadad — AVOCADAD

- **H1:** AVOCADAD
- **ROLE:** Independent
- **YEAR:** 2020
- **GENRE:** Casual Game
- **PLATFORM:** PC

### DESCRIPTION

> Avocadad's children have run off into the forest! His task in this game is to find them and bring them back home safely. He must do this before dark fall. It will not be easy. The forest holds many dangerous predators for the worried and anxious avocado. He must be careful, avoiding the danger so that he may bring them home and not lose his children again.

Section headings: **LEVEL DESIGN · CHARACTERS**

*PREVIOUS GAME* → /trees · *NEXT GAME* → /jobzilla

---

## /jobzilla — JOBZILLA SIMULATOR

- **H1:** JOBZILLA SIMULATOR
- **ROLE:** Independent
- **YEAR:** 2019
- **GENRE:** 3rd Person Simulator
- **PLATFORM:** PC

### DESCRIPTION

> Imagine having to do a job that you really are not equipped to do. This game takes that idea to a fun level. You are an exceptionally large monster that is working an office job. You are too big, too clumsy and you scare your co-workers. Despite this, you have a job to do. This game is all about player freedom. The monster is able to interact with everything in the office space. There are tasks to complete however they can be completed in novel, fun and creative ways. It is all up to the player.

Section headings: **GAMEPLAY**

*PREVIOUS GAME* → /avocadad · *NEXT GAME* → /quick

---

## /quick — QUICK 16

- **H1:** QUICK 16
- **ROLE:** Independent
- **YEAR:** 2021
- **GENRE:** Endurance
- **PLATFORM:** iOS

### DESCRIPTION

> Based on the flash game Grid16 by jmtb01, Quick 16 sends you through a menagerie of simple minigames. Every few seconds, the game pauses and sends you into a random other minigame. You only have one life in each game so when you run out of games, the run is over. See how long you can last!

Section headings: **LEVEL DESIGN · CHARACTERS**

Then: **In Progress** — *Check in later for updates on this project!*

> Note: the media on this page uses the `c837a6_` account prefix, not `adf027_` like the rest
> of the site. Different upload source — worth checking it's still in your Media Manager.

*PREVIOUS GAME* → /jobzilla · *NEXT GAME* → /security

---

## /security — SECURITY

- **H1:** SECURITY
- **ROLE:** Independent
- **YEAR:** 2020
- **GENRE:** Strategy
- **PLATFORM:** Board Game

### DESCRIPTION

> Security is a unilateral game wherein a one-person security team must try and stop sensitive information from being stolen from the facility. The odds are against them as they can control up to four pieces and they are up against a team of up to four spies in control of up to 40 pieces. They will have to use everything available to them as only one team can win.

Section headings: **BOARD DESIGN · RULES**

*PREVIOUS GAME* → /quick · *NEXT GAME* → /shout

---

## /other — OTHER WORK

- **H1:** OTHER WORK

Three sections: **VIDEO · DESIGN · DEVELOPMENT**

Only the DEVELOPMENT section has copy:

> I built this website as part of an 8 person team over the course of several weeks. We traveled to Puerto Rico to gather content, create videos, and understand the organization and then provided NNE with this website for free.

> ⚠️ The VIDEO section rendered with no `<iframe>`, `<video>`, or Wix video element in the DOM
> at capture time. Either the embeds failed to load, or they are click-to-load. **Check this
> page manually before you tear the site down** — if there are videos, they are not in this
> archive and they are not in the media manifest.

---

## /blank — EXPLORABLES

- **H1:** *(none)*

Page renders with nav and footer only — no headings, no body copy, no content images beyond
the site chrome. Either unfinished or the content is inside an app embed that didn't load.

---

## /general-8 — "Is it the top 250"

- **H1:** *(none)*

Same as /blank: nav and footer only, no recoverable content. Orphan page — nothing links to it.
The title suggests an IMDb/BoxOffice-style explorable that was never built out or whose embed
is gone.

---

## What could not be captured as text

1. ~~Nav labels~~ — recovered, see table above.
2. **Portfolio tiles** — /portfolio is entirely images; project names live only in the pictures.
3. **All six Shout! process sections** — RESEARCH/DESIGN/PROTOTYPE/TESTING/PRODUCT/GAMEPLAY are
   image-only. The story of how Shout! was made exists as pictures, not words.
4. **The /other VIDEO section** — see warning above.
5. **/blank and /general-8** — nothing there to capture.
