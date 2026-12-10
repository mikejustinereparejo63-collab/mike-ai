mike.ai — deployment-ready static beta (v3)

CONTENTS
- index.html: mobile-friendly creator dashboard and client-side tools
- privacy.html / terms.html: starter disclosure pages (review before public launch)
- manifest.webmanifest / favicon.svg: install metadata and icon

WHAT WORKS
- Browser-based affiliate prompt, script, voice-over copy, and marketing idea generation
- Local recent-history storage in the browser
- Actual AI photo, video, and speech requests through the third-party Puter.js SDK
- Custom requested video duration from 2 seconds to 10 minutes; longer requests are split into separate clips

IMPORTANT LIMITATIONS
- Third-party AI generation requires internet and may require provider sign-in, credits, or payment. Do not describe it as guaranteed free or unlimited.
- Long video scenes are separate clips; this build does not merge them into one MP4.
- No mike.ai user accounts, server database, admin panel, or private API backend are included.
- This is a static beta, not yet a fully operated commercial service.

PUBLISHING (FREE STATIC HOSTING)
1. Create an account on a static hosting provider that offers a free static-site tier (for example, GitHub Pages or Cloudflare Pages). Check its current terms and limits.
2. Upload the CONTENTS of this folder to a new public repository or deploy the folder as a static site. The entry page must be index.html at the site root.
3. Enable the provider's Pages/static deployment option and wait for its published URL.
4. Open the published URL on Android Chrome, test every feature, and use Chrome menu > Add to Home screen if desired.
5. For a custom domain such as mike.ai, you must own/register the domain and configure DNS at the registrar and host. A custom domain is generally not free. Do not assume mike.ai is available or owned.

BEFORE PUBLIC LAUNCH
- Review privacy.html and terms.html; add a real contact address and operator details.
- Review third-party provider policies, billing, and user-pays behavior.
- Test generation with a provider account and confirm the exact limits/costs.
- Do not put secret API keys in index.html. A static site exposes all client-side code.
- Add appropriate moderation, abuse controls, and support process before inviting the public.

This package is prepared for deployment but has NOT been published. Publishing requires the site owner's hosting account authorization and, for a custom domain, domain ownership/DNS access.
