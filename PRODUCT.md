# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

- **Primary: teachers and graders.** They arrive from a link Eli has shared for school, and they want the CAP Portfolio (coursework, assignments, academic artifacts). Their job is to find the work fast and review it.
- **Secondary: friends.** They come mostly for the photography and browse casually.

Both groups land on the same root page. Neither should have to hunt for their door.

## Product Purpose

trintigon.github.io is Eli's personal front door: a single root page that sends each visitor to one of two portfolios that live behind it. It works when a visitor recognizes which door is theirs within a second or two and gets through it in one click.

## Positioning

It's one person's hub that holds two very different bodies of work side by side: graded academic work for a school program, and personal street, night and long-exposure photography shot around DC. The front door introduces Eli and steps aside. It is not a third portfolio.

## Operating Context

- Hosted on GitHub Pages as static HTML/CSS. There's no build step and the fonts are self-hosted in `assets/fonts/`.
- The two portfolios are separate sites served under the same domain:
  - `/Photography/`: photography portfolio
  - `/cap/`: CAP Portfolio, Eli's portfolio for the Communication Arts Program (CAP)
- Graders will probably open it on a school laptop or Chromebook. Friends will probably open it on a phone.

## Capabilities and Constraints

- **Fixed:** the door paths `/Photography/` and `/cap/` must not change.
- **Fixed:** the photography is DC-based, and the page says so.
- **Open:** how Eli's name appears. The page currently shows "Eli", and the markup has a note about using the full name. Undecided.
- **Open:** whether the front door has to share fonts and colours with the two portfolios. The current code does, but it hasn't been confirmed as a requirement.
- **Fixed:** "CAP" stands for the Communication Arts Program, Eli's school program.

## Brand Commitments

- Name: Eli (the full-name question is open, see above).
- Voice so far: plain and short ("Two portfolios", "View photos", "View portfolio").

## Evidence on Hand

- Real copy: the two door descriptions and the 2025–2026 date range in `index.html`.
- No testimonials, awards, grades or bio exist. Don't make them up.

## Product Principles

1. **Graders first, friends welcome.** The academic door must be obvious and trustworthy. The photography door can carry more personality.
2. **A door, not a destination.** The root page routes people. The work lives behind the doors.
3. **One click to the work.** Nothing gets between a visitor and their portfolio.
4. **Say only what's true.** Keep the factual details (DC, the school program, the dates) and add no claims.

## Accessibility & Inclusion

No specific needs have been stated. Since this is school-facing work, follow WCAG 2.2 AA as the baseline.
