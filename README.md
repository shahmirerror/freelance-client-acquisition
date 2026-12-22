# Freelance client acquisition for web developers

A short field exercise by [Shahmir Sindhu](https://github.com/shahmirerror). Pick a business, follow a customer task and turn one reproducible observation into a useful introduction. You can do the whole exercise without buying anything.

## The 81-guest test

[Try the interactive demo](https://freelance-client-acquisition.vercel.app/?src=github_readme) · [Get the free Whop audit kit](https://whop.com/extreme-virality/the-freelance-client-acquisition-system-essentials/?utm_source=github&utm_medium=readme&utm_campaign=81guests)

Imagine a venue with two rooms. One seats 80 guests and the other seats 150. A couple expects 81. Can they work out which room fits before they send an enquiry?

Try the [offline demo](room-picker.html) by downloading it and opening it in a browser. Enter 80, 81, 150 and 151. The last case needs a useful answer too. This venue is fictional. No booking data is sent.

## Audit a real page in ten minutes

- [ ] Pick a single task, like requesting a trial lesson. Save the exact page and date.
- [ ] On a phone, find the price, eligibility and next action. Record the taps.
- [ ] Follow the link without submitting a form. Note whether the chosen service carries over.
- [ ] Recheck on desktop with a keyboard. Write down what you could reproduce.
- [ ] Describe one small change and one test that would prove it works.

## Decide if an introduction makes sense

Give each item 0, 1 or 2 points. Use the [CSV worksheet](prospects.csv) for your own notes.

| Criterion | 0 | 1 | 2 |
|---|---|---|---|
| Skill fit | Outside scope | Adjacent | Can deliver |
| Evidence | Guess | Seen once | Reproduced |
| Importance | Cosmetic | Supporting detail | Core task |
| Effort | Unknown dependencies | Several pages | One change |
| Contact | No suitable route | General business contact | Relevant decision maker |

Skip businesses with no suitable contact route or requests against solicitation, regardless of score. At 8–10, consider a personal note. At 5–7, investigate first. Below 5, move on. A score does not indicate buying interest.

## Five introductions to adapt

Use only details you have checked. Introduce yourself truthfully, respect contact preferences, include the required sender details and make declining easy. These are alternatives.

1. **Room capacity** — Hi [name], I found [room]’s limit on [page]. Would a small comparison beside the tour button help visitors choose between rooms?
2. **Trial classes** — Hi [name], I tried booking [class] and saw [detail]. Do first-time visitors usually ask which level to choose? I could sketch a short guide.
3. **Delivery area** — Hi [name], I found the service area under [section]. Would it be useful to show that information before the address fields?
4. **Photo sessions** — Hi [name], I compared [A] and [B]. The difference in [detail] took me [steps] to find. May I send a one-screen comparison idea?
5. **Equipment rentals** — Hi [name], I selected [item] and noticed [behavior] on the enquiry page. Would your team find it useful to receive the item and quantity together?

## Three coding prompts

Use fictional branding and sample data. Keep all examples private, accessible and offline. Avoid real customer data, external requests and live form submissions.

- **Room selector.** Build a single HTML file that filters two rooms by party size. Show a fallback above capacity. Test empty, negative and boundary values. Announce results to screen readers.
- **Lesson finder.** Build a keyboard-friendly class filter in HTML and vanilla JS. Show beginner, returning and unsure paths. Include a reset and a helpful empty state. Test at 360px.
- **Quote summary.** Build a rental quantity form with an editable summary. Reject fractional and negative quantities. Preserve state on Back. Show a mock confirmation that makes clear nothing was booked.

## Present the idea

Show one input and the result. Ask how staff handle exceptions. Write down the missing dependency before quoting. Stop follow-ups after a decline and keep a suppression record. Track replies against delivered introductions, not against the size of your list.

## Optional resources

I created these Whop downloads. The free guide includes a printable audit and a blank tracker. The paid editions add examples and project tools.

- [Essentials · Free](https://whop.com/extreme-virality/the-freelance-client-acquisition-system-essentials/?utm_source=github&utm_medium=readme&utm_campaign=fieldguide)
- [Outreach · $27 once](https://whop.com/extreme-virality/the-freelance-client-acquisition-system-outreach/?utm_source=github&utm_medium=readme&utm_campaign=fieldguide)
- [Complete · $57 once, includes Outreach](https://whop.com/extreme-virality/the-freelance-client-acquisition-system-complete/?utm_source=github&utm_medium=readme&utm_campaign=fieldguide)

