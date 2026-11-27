# Ajay Ravichandran (AJ)

Field marketing leader building AI-powered systems for B2B events: dinners, trade shows, summits and community.

I use Claude plugins to turn my team's event playbooks into repeatable workflows. The code lives in a private repo; below is what each system does. Demos on request.

## Event planning
- **In-house dinner playbook**: Plans an executive dinner end to end. City tiering, a dated T-minus plan, registration pace checks, and a post-event retro scorecard.
- **GTM event ideator**: Generates activation ideas for dinners, booths and summits, grounded in a swipe file of 20+ brand activations from Cannes Lions 2026.
- **Event decision log**: The planning logic behind an annual events calendar. Seasonal timing rules, city tiers, budgeting principles, and key decisions with reasons.

## Trade show follow-up
- **Trade-show enrichment agent**: Turns a raw booth lead list into a BDR-ready package. Classifies notes, enriches from the CRM, bands leads by buying signal, and drafts a 6-email sequence per lead.
- **Post-event notes classifier**: Converts free-text booth notes into structured fields (tech stack, pain points, buying signals) and routes each lead.

## Ops automation
- **Event approval automator**: Generates Google Apps Scripts that run event approval emails and calendar invites.

## Content
- **Email agent**: Drafts and validates B2B email campaigns against style, deliverability and A/B testing standards.
- **LinkedIn studio**: Drafts posts from ideas or raw notes, scores them against a 10-point rubric, and plans a content calendar.

## Personal
- **Trip planner**: Builds day itineraries in any city, ordered by real geography with no backtracking.

## How I plan field events

### Planning frame
- **Plan on the marketing year, not the calendar year.** Halves and quarters follow the fiscal cycle so event analysis lines up with pipeline reporting.
- **Only plan for markets we sell into.** Holidays and timing are checked for the buyer's region, not the team's.
- **Every invite list is ICP-only.** I control who attends a hosted dinner; I don't control who attends a trade show. So the two are always planned, measured and reported separately.
- **One source of truth.** A single shared calendar holds every date and event fact. Decision docs hold the reasoning only.

### How the annual calendar gets built
- **Growth comes from better channels, not more events.** I don't add events to hit a bigger goal. Each channel has to perform better.
- **Hosted dinners are front-loaded** into the half with fewer trade shows, when the team has bandwidth.
- **Dinners run as regional circuits** on Tuesday to Thursday, one region per week, so travel stays practical and a single team can run back-to-back cities.
- **The flagship summit month is held clear** of other owned events so they don't compete for the same audience.

### How I pick dates
- **No public holiday on the date, and full working weeks around it.** Short weeks hurt show rates and post-event follow-up.
- **Avoid the first and last week of the month.** Operations leaders are closing and opening the books.
- **Avoid the obvious collisions:** major sports nights, Valentine's week, the last week of school holidays and school-opening week.
- **Check every city on its own:** state holidays, school calendars, regional weather, hotel price spikes and competing local events.

### How I pick cities
- **Tier cities by ICP density**, sized from prospect lists before any spend. A new city gets a proposed tier from comparable markets.
- **Treatment follows proven pipeline.** Cities that convert get a premium, experiential dinner. The rest run a lean, process-driven version.
- **Never judge a city on past results alone.** Weak numbers can reflect weak execution, so uncrowded markets with no competing events get a properly run second attempt.
- **Greenfield cities come from evidence:** where competitors selling to the same buyer host events, where customers and prospects cluster, and how deep the prospect pool is.

### How I design a dinner
- **The format is never the point.** Guests should leave with a story they tell for a year, something they couldn't get in their own city.
- **Broad topic to fill the room, focused content inside it.** The invite speaks to the whole function; the table conversations go deep on specific problems.
- **Small round tables over a stage.** Peers solving the same problem, framed as a community reunion with an activity, not a conference dinner.
- **Partners co-host on our terms:** we set the topic and bring the headline speaker, the partner gets a fireside slot and shares the cost.
- **The promotion timeline is non-negotiable.** Low-registration cities get new channels, not a cancelled dinner.

### How I approach trade shows
- **Keep a show for a reason:** pipeline, a product launch play, or a partnership. Partnership-only shows run under a cost cap, ideally without a booth.
- **The booth activation pulls the right people, not the most people.** Staff qualify before inviting someone to play.
- **Swag shows character, not price.** Cheap, cult-local and tied to the activation beats anything money alone can buy.
- **Follow-up is planned before the show:** thank-you the next business day, content the day after, then sales takes over, with depth matched to buying signal.

### Budgeting principles
- **Experience by default, premium where pipeline is proven.**
- **Always get the full venue estimate,** never the food-and-drink minimum.
- **Track cost per approved attendee** for every event and compare each city against its own history.
- **The flagship summit is a brand expense,** so field ROI is shown with and without it.
- **Optimize spend, don't slash it.** Trim a weak channel without starving the strong ones.

## Event Operations Master App and Stakeholder Management


One system that runs a field event from first registration to pipeline. Built so a small team can run many events without losing a lead, a reminder or a handoff.

**Design principles**
- **The app is the master record.** Sheets stay as working views, synced both ways.
- **Humans approve, agents prepare.** Enrichment and checks are automated; who gets a seat is a human call.
- **Every lead carries its context.** Customer, open deal, past no-show and ICP fit are visible before anyone acts.
- **Hosted events and trade shows are tracked separately.** One controls the guest list, the other doesn't.

| Module | What it does | Why it matters |
|---|---|---|
| Event record | Name, city, date, type, owner, partner and campaign label, linked to the planner and registration sheet | One place to answer "what's the status of this event?" |
| Project planning | Dinner and trade show planners inside the app, synced both ways with Google Sheets | Teams keep working in Sheets; leadership sees live status |
| Registration sync | Every form registration lands in the event's registration sheet automatically | No manual exports, no missed sign-ups |
| Lead enrichment | Agent adds title, LinkedIn and company data, checks the CRM (customer, open deal, past no-show), flags ICP fit | Approvals take seconds, not research time |
| Approval queue | Approve, waitlist or reject, with a backup approver | The room stays curated even when the owner is travelling |
| Invites | Confirmation and calendar invite from the team mailbox; RSVP replies tracked automatically | Attendance intent is known, not guessed |
| RSVP reminders | T-14 and T-7 nudges to non-responders; T-2 and day-of logistics to confirmed guests | Lifts show rate without manual chasing |
| Campaign tracking | Campaign membership updates on registration and flips to Attended after the event | Clean attribution from invite to pipeline |
| Pipeline dashboard | Quarterly SQL pace against plan | Shows early whether the calendar is working |

## Project planners

### Hosted dinner planner

| When | Stage | What happens |
|---|---|---|
| T-8w | Plan | Lock venue, speaker and sales partners; build the landing page and lead list |
| T-6w | Promote | Outreach starts across email, LinkedIn and sales |
| T-4w | Pace check 1 | Registrations against plan; add channels if behind |
| T-2w | Pace check 2 | Final push; confirm the guest mix and seating |
| T-14 / T-7 | Remind | RSVP nudges to anyone who hasn't replied |
| T-2 / Day-of | Logistics | Venue, timing and parking notes to confirmed guests |
| Day-of | Run | Arrival, session, tables, capture notes per guest |
| D+1 | Handoff | Attendee notes and context into the CRM for sales |
| D+14 | Follow up | Second touch to attendees and no-shows |
| D+90 | Reheat | Re-engage anyone without a next step |

Side tabs: **Email plan** (every send, owner and date) and **Venue checklist** (full cost estimate, A/V, access, capacity).

### Trade show planner

| When | Track | What happens |
|---|---|---|
| T-10w | Long-lead logistics | Passes, hotels and travel booked |
| T-6w | Strategy and creative | Booth activation plan, messaging and session locked |
| T-6w to T-4w | Procurement | Swag ordered, shipping booked to the venue |
| T-4w | Pipeline | Target account and attendee lead list delivered to sales |
| T-3w | Pipeline | Sales starts pre-booking meetings from the list |
| D-1 | Setup | Booth build, kit check, team briefing |
| Show days | Run | Scans with notes, demos, meetings, social coverage |
| Post-event | Follow up | Thank-you to every scan, content touch, then sales sequences by buying signal |

Side tabs: **D-1 checklist**, **Swag** (tiered by conversation quality), **Sponsorship** (what's included, deadlines), **Competitors** (who's there, their sessions) and **Social** (posts during and after the show).

Reach me on [https://www.linkedin.com/in/ajay-ravichandran/].
