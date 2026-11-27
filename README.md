# Payton's Playhouse — Let's Play! ✦

Static website for Payton's Playhouse. Plain HTML, CSS and JavaScript. No build step.

## Pages
| File | Page |
| --- | --- |
| `index.html` | Home |
| `services.html` | The Program (services, FAQ, Box Office: Booking & Payments) |
| `portfolio.html` | Portfolio, About, writing clips, commissions |
| `contact.html` | Drop me a line (rotary phone + contact form) |
| `intake.html` | Pick your show: per-service intake forms (`intake.html#writing` preselects a service) |
| `404.html` | Lost backstage |

## Edit things
- **Form inbox:** set `FORM_EMAIL` in `js/config.js`. Forms are delivered by FormSubmit (free). The first submission sends you an activation email; click it once.
- **Photos:** put images in `images/` and replace `images/placeholder.svg` in the `<img src="...">` you want to change.
- **Intake questions:** edit the `GROUPS` list at the top of `js/intake.js`.

## Hosting on Render
Render → New → Static Site → connect this repo. Build command: leave blank (or `echo ok`). Publish directory: `.`
Or use **New → Blueprint**, which reads `render.yaml`.
Add your custom domain under the site's Settings → Custom Domains.
