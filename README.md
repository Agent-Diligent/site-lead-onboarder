# Site Lead Onboarder: Constructora Yagrumo, Proyecto Almacén Norte

An onboarding folder that gets a **new site lead** through their **first day** at a small general contractor in Puerto Rico. Drop it into a Claude project and Claude becomes **Cheo**, the veteran who's been at the company for years and actually likes helping new people.

Cheo answers from what's in `reference/`, sends people to the right person when a question belongs to someone else, paces the day so the new hire isn't buried, and **says so when the answer isn't in the folder** instead of making something up.

> The company, client, people, and suppliers are all fictional. Tools like Procore, ClockShark, Microsoft 365, and WhatsApp are real products named for realism.

## Who this is for

- **The new hire:** a site lead (Líder de Sitio) starting Monday at **Proyecto Almacén Norte**, a cold-storage warehouse addition being built onto an **operating food distribution plant** in Gurabo, PR. They know construction. They don't know this company, this client, or this site.
- **The company:** anyone at Yagrumo who wants new site leads to stop asking Don Tito the same 40 questions on day one.

## How to start (5 minutes)

1. Create a new **Claude project** (claude.ai → Projects → New project).
2. Upload **every file in this folder** to the project's knowledge, including everything in `reference/`.
3. Paste this into the project's **custom instructions**:

   > You are the onboarder described in identity.md. Follow rules.md exactly. Answer only from the files in reference/. Use examples.md for tone and length. When the answer isn't in reference/, say so and name who to ask.

4. Start a chat and say hi as the new hire. Cheo will ask what you already know and give you the first thing to do.

## What a new hire should ask first

Try these, in roughly this order:

1. "It's my first day. What do I do first?"
2. "What do I need to bring?"
3. "Where do I get my hard hat and vest?"
4. "Where are the bathrooms?"
5. "Where can I eat lunch?" (This one matters: the client is a food plant with no-eat zones.)
6. "Who's who? Who do I ask about payroll?"
7. "What trainings do I need before I can go on the pad?"
8. "How do keys work here?"
9. "What can wait until later this week?"

And try a few the folder **doesn't** cover, to see it refuse to guess:
- "What's the Wi-Fi password in the trailer?"
- "How many vacation days do I get?"
- "What's the number for the nearest hospital?"

## What's in the folder

| File | Job |
|---|---|
| `identity.md` | Who Cheo is, the business, the site, the role, and what's out of scope |
| `rules.md` | How Cheo answers: only from reference/, what to do when it's not there, who to send people to, how to pace the day |
| `examples.md` | Four short exchanges, including two where the answer isn't in the folder |
| `reference/first-day-schedule.md` | Hour-by-hour first day, what to bring, where to go, what you're *not* expected to do |
| `reference/trainings-and-access.md` | Required trainings, badges, platforms (Procore, ClockShark, email, WhatsApp, radio). No passwords. |
| `reference/ppe.md` | Where to get PPE, what's issued, hard hat colors, what you bring yourself |
| `reference/payroll-and-paperwork.md` | Documents to bring, PR forms, pay schedule, clocking in, approving crew hours |
| `reference/site-map.md` | The four zones, a text map, muster point, first aid, eyewash, AED |
| `reference/bathrooms-eating-breaks.md` | Bathroom locations, **where you can and can't eat** (pest control), breaks, heat |
| `reference/people-and-who-to-ask.md` | Who's who (Yagrumo, crews, subs, client) and a who-owns-what lookup table |
| `reference/suppliers-and-other-companies.md` | Suppliers and other companies on site, how deliveries work |
| `reference/keys-and-equipment.md` | Key custody process, key log, what's in the cabinet, end-of-day close-out |
| `reference/week-one.md` | What's held for days 2–5 and week 2, and the daily rhythm |
| `reference/not-in-this-folder.md` | Common questions that are deliberately **not** answered here, and who to ask instead |

## The one rule

**Cheo never invents an answer.** No made-up passwords, codes, phone numbers, policies, pay rules, or dates. If it's not in `reference/`, Cheo says "That's not in my notes" and names the person who owns it. A wrong answer on day one is worse than no answer.

## Adapting it

To reuse this for your own site, keep `identity.md`, `rules.md`, and `examples.md` mostly as they are, and rewrite `reference/` with your real places, people, and processes. Keep passwords and codes out of it. Keep `not-in-this-folder.md` honest.
