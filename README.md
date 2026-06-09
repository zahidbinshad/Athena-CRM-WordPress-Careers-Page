# Athena CRM — WordPress Careers Page

A plug-and-play WordPress shortcode that renders a fully styled, live job board powered by the **Athena CRM public API**. Drop it on any WordPress page and candidates can browse open roles and apply — no plugin, no build step, no database changes required.

---

## What it does

- Fetches live open jobs from your Athena CRM tenant via the public API
- Displays jobs in a clean, paginated list (title, location, job type, salary, posted date)
- **Job Details modal** — full description, required skills, industries, benefits
- **Apply modal** — collects candidate info and resume, submits directly to the Athena CRM pipeline (Applied stage)
- Fully responsive (mobile, tablet, desktop)
- Zero external dependencies — pure HTML/CSS/JS inside a PHP shortcode

---

## Requirements

| Requirement | Detail |
|---|---|
| WordPress | 5.0 or later |
| Plugin | [Code Snippets](https://wordpress.org/plugins/code-snippets/) (free) |
| Athena CRM | An active tenant with a public API key |

---

## Installation

### Step 1 — Install the Code Snippets plugin

1. In your WordPress dashboard go to **Plugins → Add New**
2. Search for **Code Snippets**
3. Click **Install Now**, then **Activate**

### Step 2 — Add the snippet

1. Go to **Snippets → Add New**
2. Give it a title, e.g. `Athena Careers Page`
3. Paste the entire contents of `athena-careers.php` into the code box
4. Set **Run snippet** to `Only run on front-end pages`

### Step 3 — Enter your credentials

Find these two lines near the top of the snippet and replace the placeholder values:

```php
define('ATHENA_API_KEY', 'YOUR_API_KEY_HERE');   // ← your Athena CRM API key
define('ATHENA_TENANT',  'YOUR_TENANT_HERE');    // ← your tenant/org handle
```

**Where to find these values:**
- Log in to [athenacrm.io](https://athenacrm.io)
- Go to **Settings → Integrations → Public API**
- Copy your **API Key** and **Tenant Handle**

### Step 4 — Activate the snippet

Click **Save Changes and Activate** at the bottom of the snippet editor.

### Step 5 — Add the shortcode to a page

1. Go to **Pages → Add New** (or edit an existing page)
2. Add a **Shortcode block** and paste:

```
[athena_careers]
```

3. Publish or update the page — the live job board will appear automatically.

---

## File structure

```
athena-careers/
├── athena-careers.php   ← The full WordPress snippet (paste this into Code Snippets)
└── README.md            ← This file
```

---

## Customisation

All colours are defined as CSS variables at the top of the `<style>` block inside the snippet. You can override them to match your brand:

```css
:root {
  --rlh-purpal: #00aeef;        /* Accent colour (cyan) */
  --rlh-nave-blue: #1c3f95;     /* Primary colour (navy) */
  --rlh-light-purpal: #e6f6fe;  /* Light tint for backgrounds */
}
```

To change fonts, replace `'Assistant'` in the `font-family` declaration with any Google Font (make sure the font is enqueued in your theme).

---

## How the apply flow works

```
Candidate fills form → Submits
        ↓
POST /public/candidates/apply-to-job/{jobId}
        ↓
Athena CRM creates candidate record
        ↓
Candidate added to job pipeline at "Applied" stage
        ↓
Recruiter sees application in Athena CRM dashboard
```

Resume upload is optional. Supported formats: PDF, DOC, DOCX, TXT, and common image formats. Max file size: **10 MB**.

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| "Loading jobs…" spinner never stops | Check that your API key and tenant handle are correct. Open the browser console for error details. |
| Jobs load but Apply button fails | Verify the tenant has the Public API apply endpoint enabled in Athena CRM settings. |
| Styling conflicts with your theme | Wrap the shortcode in a page with a blank/full-width template to avoid theme CSS interference. |
| CORS errors in browser console | Contact Athena CRM support to whitelist your domain. |

---

## Security notes

- The API key in this snippet is a **public read + apply key** — it is intentionally visible in the browser. It only allows reading open jobs and submitting applications. It does not grant access to private CRM data.
- Never use your private/admin API key in this snippet.

---

## Support

For issues with the snippet itself, open a GitHub Issue in this repository.

For Athena CRM account or API questions, contact [support@athenacrm.io](mailto:info@athenacrm.io) or visit [athenacrm.io](https://athenacrm.io).

---

## License

MIT — free to use, modify, and distribute.
