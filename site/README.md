# Dakshay Ahuja home

The static home page at https://dakshayahuja.in. It links to the Learning Room, Zeta Wiki, Dotfiles, and personal social profiles. Email uses hello@dakshayahuja.in, which forwards to Gmail through Cloudflare Email Routing.

## Local preview

From this directory, run:

```sh
python3 -m http.server 8787 --bind 127.0.0.1 --directory public
```

Open http://127.0.0.1:8787. No dependency installation or build is required. Project links and email work without JavaScript. Optional JavaScript provides terminal pointer lighting and route animation setup.

## Deployment

Deployed on 2026-11-09. The public root responds successfully; www redirects to it. The prior root LinkedIn Page Rule is disabled rather than deleted. The dedicated linkedin subdomain keeps its LinkedIn redirect. A Worker-specific public Access exception overrides the existing All Workers policy only for this home Worker. The three project apps retain their sign-in policies.

Deployed Worker version: `440b16e8-863e-490f-8b10-3d5791e942a6`. The public Worker alias is https://dakshay-home.dakshayahuja02.workers.dev. The local source belongs in the personal dakshayahuja/dakshayahuja repository, under the site directory. The repository's root profile content is separate.

Hosting uses Cloudflare Workers Static Assets, Worker name `dakshay-home`. Wrangler uploads only the public directory. Run these commands from this directory:

```sh
npx wrangler@4 login
npx wrangler@4 deploy --dry-run
npx wrangler@4 deploy
```

The Worker route is dakshayahuja.in/*. It uses the existing proxied root DNS record. No production credentials belong in this repository; the account identifier in the configuration is not a credential. Existing project subdomains retain their separate hosting and Cloudflare Access policies.

## Automatic deployment

Cloudflare Workers Builds is connected directly to this GitHub repository. Pushes to main that change site files trigger a production deployment. Root profile README changes do not deploy the site. The build runs from the site directory, validates public/motion.js, and deploys with Wrangler 4.156.2. Other branches do not automatically deploy production.

Authentication uses the existing deployment credential managed inside Cloudflare, as Learning Room does. No GitHub Actions workflow or new GitHub deployment secret is required. No credential value is copied into this repository. The non-secret trigger configuration is recorded in cloudflare-build.json.

The initial site/source PR must reach main before the main-branch trigger can build the site. The live site is already deployed independently of this initial source merge. To roll back, redeploy the prior reviewed commit with Wrangler or use Workers version rollback, then check the public URL. Reverting a main-branch site change also triggers a deployment.

## Design and behavior

The charcoal infrastructure theme uses a technical grid, sparse circuit paths, and a cloud diagram connecting three destinations. Space Grotesk supplies headings, Instrument Sans supplies reading text, and JetBrains Mono supplies terminal text. Their license files are included. The SVG diagrams and favicon are original code assets.

Terminal entries and cards open the same three project URLs in new tabs with noopener and noreferrer. Hovering either an entry or its card uses the same orange highlight. Terminal links have no underline or background strip. Keyboard focus remains visible. Cursor-following light stays inside the terminal. Decorative route movement, cursor blink, and the typing entrance stop under reduced motion.

Email opens the visitor's mail application. Cloudflare forwards incoming mail for hello@dakshayahuja.in to the owner's verified Gmail address. Replies sent normally in Gmail still use the Gmail sender address. No outgoing domain-email service or message form is configured.

Visual references: [21st Terminal](https://21st.dev/@dillionverma/components/terminal) and the [Magic UI collection](https://mcp.21st.dev/@dillionverma/library/magic-ui). The implementation uses original static HTML/CSS rather than copied component source. No analytics, database, fabricated uptime, live cluster metrics, or terminal command execution is included.

## Validation and credit

Codex helped design, implement, and validate this page. Browser checks cover 1440px desktop, 768px tablet, 390px phone, 320px phone, keyboard focus, links, and reduced motion. The inspected versions have no horizontal overflow or missing resources. Readable body, card-description, and terminal-comment contrast exceeds 4.5:1. JavaScript syntax and the Workers upload dry run pass.

The prior v1 design, critique notes, and local review screenshots remain outside this repository, in `/Users/dakshaya/Documents/dakshay/archive/homepage-v1` (`versions/v1` and `cook`). No source from the owner's earlier profile README is replaced.

## Design history

Copied from the archived `homepage` README on 2026-11-15. Newest entries come first. Where an entry conflicts with "Design and behavior" above, that section is current.

### Refinements to v2 (2026-11-09)

- Blueprint direction: the dot background became a fine 32px technical grid with a 128px major grid, sparse edge traces and nodes, and two slow signal paths. The charcoal base and terminal-only pointer light remain. Background SVG cannot take focus or intercept clicks, and is quieter on phones. Reduced-motion mode stops the signal animation.
- The three terminal values are real links. Each uses the same destination as its card, opens in a new tab, and has noopener/noreferrer. Hover or keyboard focus highlights the matching YAML row, card, and route. Links work with JavaScript disabled. Browser checks confirmed the Wiki terminal link activates the matching peach card border and connection stroke. A later change removed the underline (see "Design and behavior").
- Owner requests applied: removed the redundant "Choose your destination" text; matched the favicon to the charcoal, cyan, and peach theme; added a typing entrance and blinking cursor; moved route signals toward the projects; added subtle hover lighting.
- Contact: Email sits with the social links and opens the visitor's mail app. At the owner's request, the visible address block and copy button were removed. No form or backend sends mail.
- A stronger dot pattern was tried before the grid. A whole-page cursor spotlight was tried, then removed at the owner's request. Cursor light stays inside the terminal only. Cards keep hover and focus feedback and route highlighting without pointer light.
- The v1 backup stayed untouched through all v2 work. Its saved HTML and CSS hashes were rechecked and matched.

### v2, DevOps/SRE direction (2026-11-09)

The owner asked for a DevOps/SRE direction inspired by 21st.dev, then a charcoal ground. The page uses Space Grotesk for the name and headings, Instrument Sans for reading, and JetBrains Mono for the shell and YAML. The cloud routing graphic connects the root domain to three real destinations. No health, uptime, deployment, or cluster data is claimed. The read-only terminal is a profile illustration, not a shell.

### Cook run

The owner set a 20-minute hard cap. The brief, viewport harness, review ledger, screenshots, and measured checks are in `cook`, outside the asset directory. At desktop, tablet, 390px, and 320px widths there was no horizontal overflow. The reduced-motion capture had zero running animations. Contrast for body text, card descriptions, and terminal comments exceeded 4.5:1. Independent reviewers found no visual release blocker but rated some phone composition and depth dimensions below the stretch target. No claim of passing the old taste meter is made, because the owner chose terminal typography and the newer direction.

### Superseded: workspace revision (2026-11-09)

The owner rejected the first design as too plain and asked for the Anthropic frontend-design skill. The new direction was a personal workspace: deep blue `#163342`, cream `#f3f4ec`, pale sage `#c4d6cf`, blue-grey `#d4dfe6`, and peach `#ffaf87`. Anybody carried the name and Instrument Sans carried the interface. The layout had a left-aligned introduction, three side-by-side cards, and a compact social footer; cards stacked on phones. Each project had a CSS illustration (bookshelf, layered sheets, static terminal) instead of a repeated text row, with a grain asset and blue lighting for depth. Hover moved the illustrations. All six external links used `target="_blank"` and `rel="noopener noreferrer"`. There were no external image requests.

### Superseded: original design (taste skill)

The taste skill dealt "The quiet instrument", seed 1176604687: Stone and blueprint colors, Anybody headings, Merriweather body text, square filled row cards, soft blue buttons, an "Already there" entrance, and Stillness motion. Fonts shipped locally with their SIL Open Font License files. The three subdomains became a compact directory under the owner's name, with two claims: the projects are reachable from one place (three full-row links) and the person is reachable elsewhere (three profile links).

The two-door hero could not represent three equal destinations. A hero redraw dealt an object photograph, but no product or photograph exists, so the build used type composition. The card-dealing scroll scene was removed with `--redraw scenes=none` because it delayed access to the links. No filter, video, stock pictures, invented biography, or sample accounts were added. The compact hub deliberately departs from the skill's long landing-page assumptions: projects appear immediately, the footer is content height, navigation is not fixed, and motion is limited to link and card feedback with a reduced-motion fallback.

### Work log (2026-11-09)

- Read the existing hosting notes and Wrangler configurations. Confirmed Cloudflare with the owner. A read-only request confirmed the apex returned a 301 to LinkedIn. A request to Learning Room confirmed Cloudflare Access. No Cloudflare resource changed.
- Built the HTML, CSS, favicon, security headers, robots file, and Worker configuration. Downloaded the selected fonts and licenses. `lint.mjs public` passed with zero failures or warnings. `npx wrangler@4 deploy --dry-run` passed.
- The first inspector run used the wrong web root and could not resolve absolute asset URLs. A rerun against the real public directory on port 8787 confirmed fonts, responsive heading wraps, and no missing assets, contrast failures, or overflow. The strict inspector flagged the documented compact-hub departures. Do not describe the original build as passing the full taste gate.
- Rebuilt the page after visual feedback: blue textured background, project artwork, sans-serif body, new favicon, new-tab links. Checked at 1440, 768, and 390 pixels. Tightened the terminal artwork to avoid clipping and darkened the orange book for contrast. The dry run passed again.
