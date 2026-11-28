# Payton's Playhouse — Let's Play! ✦

Static website for Payton's Playhouse. Plain HTML. No build step, no folders needed.

## Files (all at the top level of the repo)
| File | What it is |
| --- | --- |
| `settings.js` | **Your email, office hours, social links and photo file names. Edit this one.** |
| `index.html` | Home |
| `services.html` | The Program (services, FAQ, Box Office: Booking & Payments) |
| `portfolio.html` | Portfolio, About, writing clips, commissions |
| `contact.html` | Drop me a line (rotary phone + contact form) |
| `intake.html` | Pick your show: per-service intake forms (`intake.html#writing` opens one directly) |
| `404.html` | Lost backstage |
| `render.yaml` | Render settings |

## Photos
1. Upload the photo to the top level of this repo (Add file → Upload files).
2. Open `settings.js`, click the pencil, and type the exact file name next to the right slot, e.g. `"portrait": "payton-portrait.jpg",`
3. Commit. Render redeploys in about a minute.

## Forms
Forms are emailed through FormSubmit to `FORM_EMAIL` in `settings.js`. The first submission sends an "Activate Form" email; click it once.

## Render
New → Blueprint (reads `render.yaml`), or New → Static Site with a blank build command and publish directory `.`.
