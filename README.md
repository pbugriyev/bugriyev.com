# bugriyev.com

Author website for Pavel Bugriyev, PhD, and *Back to Church, Back to Hope*.

Plain static HTML/CSS (no build step), served by GitHub Pages from the `main` branch root, custom domain `bugriyev.com` (see `CNAME`).

- `index.html`, `about.html`, `book.html`, `contact.html`: the four pages (shared header/footer are repeated in each file).
- `thanks.html`: shown after the contact form is sent. `404.html`: custom not-found page.
- `styles.css`: all styling. The site uses one typeface, Lora, loaded from Google Fonts.
- Contact form: FormSubmit (formsubmit.co), no backend. First submission triggers an activation email.
- Newsletter signup: the Word & Heart Substack embed on the home page (`#word-and-heart`), with a fallback link to https://wordandheart.substack.com.
