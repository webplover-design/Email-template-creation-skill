# Responsive HTML email creation SOP

## Inputs
Approved email ID + lifecycle outcome, exact subject and preheader, writing voice, verified offer/coupon, canonical CTA, URL, UTM campaign, audience, segment, sender/reply-to, brand logo/hosted assets, compliance address/unsubscribe placeholder, footer and feature claims.

## Composition
1. Map **one primary CTA** per email; secondary documentation links can be subdued.
2. Write useful subject/preheader distinct from body headline; no fabricated urgency, reviews or benefits.
3. Use short personalization with safe fallback, e.g. `Hi there` if first name absent. Use verified FluentCRM smart code supported on that site, don't invent fallbacks in the live code.
4. Output desktop/mobile design in **table-based email HTML**, inline critical CSS, 600px content width, fluid mobile, semantic alt text, 16px legible body, sufficient contrast, 44px-or-larger tap targets, no reliance on CSS background images.
5. Add hidden preheader, hosted HTTPS asset URLs, text link fallback for primary CTA, footer, sender details, postal identity, and native FluentCRM unsubscribe token (verify exact syntax in environment).
6. Preserve link attribution. SmartLink can record interest; do not accidentally replace a native unsubscribe or privacy link with a tracking link.
7. Provide a plain-text equivalent with original CTA and preferences/unsubscribe reference.

## FluentCRM notes
- Prefer reusable approved HTML shell and keep email content in edit-friendly sections; raw HTML may bypass some drag-and-drop editing tools.
- Approved PloverCRM historical shell used sender `Plover CRM`, sender `noreply@plovercrm.com`, Reply-To `support@plovercrm.com`, and native unsubscribe `##crm.unsubscribe_url##`. Revalidate these on each target site.
- E01–E38 identifiers are **case-study conventions**, not standard FluentCRM IDs.
- Images must be hosted or embedded appropriately; never embed a local `/mnt/data` path in a production email.

## Checklist before saving
- Subject, preheader and EID match approved inventory.
- Brand color, logo and footer match brand kit; no unsupported legal/discount claim.
- All variables resolve with a test contact or display safe fallback.
- Links 200/301 as expected; UTM and SmartLink target correct; coupon actually applies.
- Header/footer/unsubscribe visible in Gmail and Outlook previews; no horizontal scroll on 320px mobile.
- Body has text content even with images blocked; focus/order is sensible.
- Text-only alternative provided.
- Only save as draft until verified.
