# devops-006-lesson-3

DevOps Lesson 3 practice — AdminAgent hospital admin login page.

This is a **static** login page: only HTML, CSS and JavaScript. There is no
backend, framework or build step.

## Run

Open `login.html` directly in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000/login.html>.

**Demo login:** `admin` / `Admin@12345` (client-side only, for UI demonstration).

## Structure

| Path | Purpose |
| --- | --- |
| `login.html` | Login page (all markup and page JavaScript) |
| `static/css/adminagent-tailwind.min.css` | Compiled Tailwind CSS |
| `static/css/adminagent-toast.css` | Toast / alert styles |
| `static/js/adminagent-toast.js` | Toast notification runtime |
| `static/vendor/lucide-0.468.0.js` | Lucide icons (pinned 0.468.0) |
| `static/fonts/khmer-fonts.css` | Khmer font stack / offline fallback |
| `static/icons/` | Placeholder logo, app icon and favicon |

## Notes

- Login is simulated in JavaScript (700 ms delay, then a success or error toast).
  No credentials are sent anywhere.
- Secondary links (job announcements, official update, staff registration) show
  an "unavailable in this demo" toast.
- Theme preference is stored in `localStorage`; dark mode follows the OS by
  default.
- The logo/favicon are generated placeholders; replace files in `static/icons/`
  with the real hospital branding when available.
