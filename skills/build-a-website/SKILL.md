---
name: build-a-website
description: Build an editable business website from a conversation or compare three homepage designs before building. Use when the user wants a new site, landing page or online presence.
---

# Build a website

Use the requested outcome or the recommendation in `get_intake_questions`.
Explain the two outcomes briefly if useful. Skip another question when the
goal is clear. Never ask the owner to decide who writes the code.

## 1. Resolve an existing site only when needed
For an explicitly new website, go straight to gathering the brief. Do not list
sites as an automatic duplicate check. If the user asks to reuse or continue an
existing site, reuse its known `site_id`; only when it is missing, call
`list_sites` with a `query` for the named site.

## 2. Gather the brief
Call `get_intake_questions`. Pre-fill every answer you can infer from the
conversation, then ask only the real gaps, a few at a time, and show your
assumptions so the user can correct them. The quality of the site depends on the
brief, so get: business name, what they sell, location, who the customers are,
what makes them different, the tone of voice, and the one action the site should
drive (the `goal`, for example "book a consultation").

Respect the owner's visual direction. For comparisons leave open any colours
and mood they have no preference about. When using Mondovo generation, send
a requested reference website as `design.source_url`.

For a ready-made business (a directory, for instance), call `list_packs` and use
a `pack_slug` instead of a brief.

## 3. Create one draft

Check the input fields exposed by this connection before starting. Use the
available modes from intake. If the chosen tool lacks `creation_mode`, omit
that field. Older `create_site` versions generate homepage options and older
`create_site_from_design` versions save a design in the gallery. In that case
follow the actual draft response, then steps 4–5 if selection is needed.
Use `image_briefs` only when both validation and import accept them. Otherwise
use available photos or a layout that works without a photo. Never retry a
successful creation to obtain a different result.

**Complete website.** When intake recommends assistant authoring or the
user requests it and both validation and import are available, author every
agreed page with responsive layouts, shared navigation, editable content and
page-specific SEO. Use the Runtime components in the file contract. Ask for any
remaining owner setup before claiming payments, booking or other workflows work.
Preserve supplied facts. Never invent a business name or contact details.
Plausible sample proof and prices are allowed for owner review. Never invent
proof for a real candidate, party or ballot measure.

Use supplied photos and relevant accessible images from this conversation.
For a chat file without a stable URL, reserve the field without a photo brief.
Once the working site is ready, call `upload_asset` with the file, then
`patch_variation_content` with its stored URL. Never use a local chat path.
Never guess an image URL. For missing photos, render empty content fields
and pass up to eight `image_briefs`, for example
`{"path":"hero.image","prompt":"Florist arranging peonies, subject on right","aspect_ratio":"16:9"}`.
Use distinct subjects. Mondovo sources the images. Check `validate_design`
with the same content, files and briefs. Fix errors, then call
`create_site_from_design` with `creation_mode=full_website`. Reuse the same
`idempotency_key` if retrying. If unable to author, offer Mondovo generation
with `create_site` and `creation_mode=full_website` before creating anything
if that mode is supported. When only comparison is available, explain that
the owner will choose a homepage before adding pages.

Let an active progress card refresh itself. Check `get_site` before continuing
and follow `next_action` even when the source reports ready. For `open_editor`
share the editor link and pause until setup or retry succeeds. When `first_website.build_site_id` appears, check
that working site with `get_site` and keep its ID for every further action.
If the outcome is an editable site, skip design selection. Never recreate
pages that already exist. Inspect desktop and
mobile using `capture_design_screenshot`. Check photos, links, legibility and
cropping. Correct issues on this draft and share the preview. Stop here
unless the user requests publication, in which case follow step 6.

**Compare first.** Use `create_site` with `creation_mode=design_comparison`.
Only when explicitly asked to author all three yourself, validate each,
call `create_site_from_design` once in comparison mode, then add the other
two via `import_design_variation` on that same draft with `make_active=false`.
Wait for each import to finish before adding another. If interrupted, check
`list_variations` on the original draft before resuming.

## 4. Choose a design (comparison only)
Call `list_variations` with the `site_id`. Look at each design's thumbnail and describe it in a
sentence so the user can compare them. Wait for their choice or explicit delegation. If screenshots are
still rendering, call it again in about a minute.

## 5. Build on the chosen design
Adding pages (`add_page`, `add_pages`), a collection or appointments to a design
draft first copies the chosen design into its working site. Pass the user's
chosen `variation_id`. If a call returns `choose_design`, show the designs and
ask which to use, then retry with that ID.

Relay `build_transition.tell_user` and use the returned working `site_id` for
every later tool call, including publication. Another addition to the same
design reuses its working site. To build a different design as a separate site,
use the original design site's ID and that other design's `variation_id`.

If an edit returns `use_build_site`, continue on its `build_site_id`. Resolve
variation IDs on the working site when needed rather than assuming that a
source-design ID identifies the intended variation there.

## 6. Publish
Only when the user asks. Confirm the site, design and destination. Explain
which linked pages will be built before the site goes live. Call `publish_site` with the chosen design's
`variation_id` when publishing from the design draft. Publishing creates or
reuses that design's working site and returns its `site_id` — use it from then
on. If you already received a working site ID, publish that site directly.
If the status is `building`, follow the returned `job_id` with `get_job`.
Let any progress card update automatically. Check `get_site` on the returned
ID before sharing `deployment_url`. Only report success when `published`.
Report failed or missing pages and any publication hold. Never call
`publish_site` to check progress.

Never promise free publishing. For costs, check `quote_site_launch` for this
site. On `launch_required`, explain the returned reason and that the draft
is saved. Only when `launch_purchase_required` is true, share the returned
`launch_price`, tax note and `checkout_url` if present, and explain the Pro
option. Let the owner choose. Do not retry until hosting is ready and the
owner wants to proceed. Do not file a support ticket for a hosting requirement.

If the response is `contact_info_needs_confirmation`, show the user the contact
details on the site and ask whether they are right before continuing.

If `chosen_design_lacks_edits` is returned, explain which design holds the
owner's work and ask how they want to proceed. Do not silently change their
selection. The response explains the editor path for deliberately publishing
an untouched alternative.
