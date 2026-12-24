# Link audit — 2026-12-24

## Scope and method

- Branch: `arena/1f38e659-awesome-ai-outreach` (base `fef372fd5726ebf2e1158cb24e0929ed9215b554`).
- Audited external URLs in `README.md`, `CODE_OF_CONDUCT.md`, and `CONTRIBUTING.md`, including Markdown link and image destinations.
- Current inventory: **165 unique external URLs**, including intentional examples and prose; the inherited catalog has **147 entries**.
- HTTP/final-URL checks: direct GitHub `curl -L`, plus the Redirect Check API for non-GitHub URLs. Reader/Jina/Microlink checks were used for content and for 403/520 cases.
- DNS: **127 current source hosts** and **160 source/final hosts in the audit tables** were checked; **160/160 resolved**.
- A status is not treated as a deletion verdict by itself. 403/429, CAPTCHA, proxy failures, TLS errors, timeouts, and cosmetic redirects are kept distinct from confirmed 404/DNS/discontinuation evidence.

## Current-pass disposition

- No additional catalog entries were removed in this pass. A link is removed only when there is conclusive evidence that it is broken or non-responsive.
- Previously approved PR #20 changes remain unchanged: the Air.ai removal and the six official-page description updates are inherited, not new deletions in this pass.
- 403/429 responses, CAPTCHA, TLS/proxy/timeout errors, login walls, cosmetic redirects, and relevance-only concerns are retained and documented rather than treated as proof of breakage.

## Results at a glance

- Full audit HTTP-checked URLs: **164** (all current external URLs except the prose-only `https://r.jina.ai/`).
- **160** current URLs are counted as 200 in the primary/alternate status table (Otterly uses the Googlebot check); **3** are counted by their raw 403 result with independent content confirmation (G2, NeverBounce, Fathom); **1** is the intentional `github.com/org/repo` 404 example.
- The removed Air.ai URL is reported separately below; it is not counted as a current catalog entry.
- No current DNS failure and no new confirmed catalog 404 were found.
- Fresh review rechecked all source DNS records, all GitHub destinations, and the flagged non-GitHub cases. No additional link met the strict deletion threshold.

## Uncertain or dubious links retained

These entries are not deletion candidates under the conservative rule. The complete status and redirect inventory follows below.

| URL | Finding | Disposition |
| --- | --- | --- |
| `https://www.g2.com` | Raw checker returned 403; direct reader failed, while Jina returned the G2 homepage. | Retained; bot/proxy failure is not proof of a broken link. |
| `https://www.neverbounce.com` | Raw checker returned 403; direct and Jina readers returned the current email-verifier page. | Retained; independent content confirms reachability. |
| `https://www.fathom.video` | Raw checker returned 403; browser/Jina readers finalized at `https://www.fathom.ai/` with Fathom content. | Retained without rewriting the URL; the redirect/reader behavior is uncertain. |
| `https://otterly.ai` | Raw checker returned 520; Googlebot and direct-reader checks returned 200, while Jina showed a CAPTCHA. | Retained; transient/CDN/CAPTCHA behavior is not deletion evidence. |
| `https://www.air.ai` | Historical removal from PR #20. It currently returns 301 to `https://air.ai/` and then 200, but the content is unrelated defense-readiness material. | Historical relevance/discontinuation decision retained; this is not a new HTTP failure or a new deletion in this pass. |
| `https://awesome.re` | Returns 302 to `https://github.com/sindresorhus/awesome#readme`, which returns 200. | Retained; relevant redirect, not a broken destination. |
| `https://6sense.com` | Returns 200; other readers have shown security-verification pages. | Retained; verification pages are not deletion evidence. |
| `https://www.linkedin.com/sales/` | Returns 200; readers may show a login wall. | Retained; login requirements are not deletion evidence. |
| `https://gummysearch.com` | Returns 200 and currently presents GummySearch 2.0; the old Reddit service is closed. | Retained with the inherited updated description. |

## Per-URL report

DNS is shown as source host / final host. `OK` means the host resolved; it does not imply that the HTTP destination is relevant.

| URL | Location | DNS | HTTP / final redirect | Content / classification |
| --- | --- | --- | --- | --- |
| `https://github.com/adops-tool/awesome-ai-outreach/pulls` | README.md:3, CONTRIBUTING.md:1 | OK / OK | 200; https://github.com/adops-tool/awesome-ai-outreach/pulls | GitHub destination reachable; no new issue recorded. |
| `https://github.com/readme-SVG/animated-line/blob/main/STORAGE/line-svg-3D444D.svg` | README.md:5 | OK / OK | 200; https://github.com/readme-SVG/animated-line/blob/main/STORAGE/line-svg-3D444D.svg | GitHub destination reachable; no new issue recorded. |
| `https://github.com/readme-SVG/animated-line` | README.md:5, CODE_OF_CONDUCT.md:5 | OK / OK | 200; https://github.com/readme-SVG/animated-line | GitHub destination reachable; no new issue recorded. |
| `https://awesome.re/badge.svg` | README.md:11 | OK / OK | 200; https://awesome.re/badge.svg | Reachable; no new relevance issue recorded in the content pass. |
| `https://awesome.re` | README.md:11 | OK / OK | 302 → 200; https://github.com/sindresorhus/awesome#readme | Relevant 302 redirect to the GitHub awesome list; no removal is required. |
| `https://img.shields.io/badge/PRs-welcome-brightgreen.svg` | README.md:12, CONTRIBUTING.md:1 | OK / OK | 200; https://img.shields.io/badge/PRs-welcome-brightgreen.svg | Reachable; no new relevance issue recorded in the content pass. |
| `https://img.shields.io/badge/License-CC0--1.0-lightgrey.svg` | README.md:13, CONTRIBUTING.md:2 | OK / OK | 200; https://img.shields.io/badge/License-CC0--1.0-lightgrey.svg | Reachable; no new relevance issue recorded in the content pass. |
| `https://6sense.com` | README.md:46 | OK / OK | 200; https://6sense.com/ | HTTP 200 via an independent checker; security-verification pages are not deletion evidence. |
| `https://bombora.com` | README.md:48 | OK / OK | 200; https://bombora.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://demandbase.com` | README.md:50 | OK / OK | 301 → 200; https://www.demandbase.com/ | Final page reachable; redirect is not deletion evidence. |
| `https://www.g2.com` | README.md:52 | OK / OK | 403 (raw); reader content: https://www.g2.com/ | Raw checker returned 403 and the direct reader failed; Jina returned the G2 homepage. Bot/proxy failure is not deletion evidence. |
| `https://awario.com` | README.md:57 | OK / OK | 200; https://awario.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://brand24.com` | README.md:59 | OK / OK | 200; https://brand24.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://buska.io` | README.md:61 | OK / OK | 301 → 200; https://www.buska.io/ | Final page reachable; redirect is not deletion evidence. |
| `https://f5bot.com` | README.md:63 | OK / OK | 200; https://f5bot.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://gummysearch.com` | README.md:65 | OK / OK | 200; https://gummysearch.com/ | Description updated in the inherited PR: the current homepage presents GummySearch 2.0; the old Reddit service is closed. |
| `https://keyhole.co` | README.md:67 | OK / OK | 200; https://keyhole.co/ | Description updated in the inherited PR: social listening is integrated with Muck Rack. |
| `https://lead-scorer.com/mcp-server` | README.md:69 | OK / OK | 200; https://lead-scorer.com/mcp-server | Reachable; no new relevance issue recorded in the content pass. |
| `https://leado.co` | README.md:71 | OK / OK | 200; https://leado.co/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://mention.com` | README.md:73 | OK / OK | 301 → 200; https://mention.com/en/ | Final page reachable; redirect is not deletion evidence. |
| `https://github.com/praw-dev/praw` | README.md:75 | OK / OK | 200; https://github.com/praw-dev/praw | GitHub destination reachable; no new issue recorded. |
| `https://redcopilot.certifiedkarma.com/` | README.md:77 | OK / OK | 200; https://redcopilot.certifiedkarma.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://revenuescout.ai/product/lead-discovery` | README.md:79 | OK / OK | 200; https://revenuescout.ai/product/lead-discovery | Reachable; no new relevance issue recorded in the content pass. |
| `https://syften.com` | README.md:81 | OK / OK | 200; https://syften.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://www.advancedwebranking.com` | README.md:86 | OK / OK | 200; https://www.advancedwebranking.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://ahrefs.com` | README.md:88 | OK / OK | 200; https://ahrefs.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://apify.com/johnvc/Google-AI-Overview-API` | README.md:90 | OK / OK | 308 → 200; https://apify.com/johnvc/google-ai-overview-api | Final page reachable; redirect is not deletion evidence. |
| `https://otterly.ai` | README.md:92 | OK / OK | 520 (default) / 200 (Googlebot); https://otterly.ai/ | The initial GET returned 520; Googlebot and direct-reader checks returned 200. Jina CAPTCHA is not deletion evidence. |
| `https://peec.ai` | README.md:94 | OK / OK | 200; https://peec.ai/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://picked.so` | README.md:96 | OK / OK | 200; https://picked.so/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://www.tryprofound.com/` | README.md:98 | OK / OK | 200; https://www.tryprofound.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://scrunch.com` | README.md:100 | OK / OK | 200; https://scrunch.com/ | HTTP 200; current AI search visibility/AXP content matches the catalog entry. |
| `https://www.semrush.com` | README.md:102 | OK / OK | 200; https://www.semrush.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://clearbit.com` | README.md:107 | OK / OK | 200; https://clearbit.com/ | Description updated in the inherited PR: Clearbit by HubSpot for enrichment, buyer intent, and visitor identification. |
| `https://factors.ai` | README.md:109 | OK / OK | 301 → 200; https://www.factors.ai/ | Final page reachable; redirect is not deletion evidence. |
| `https://www.leadforensics.com` | README.md:111 | OK / OK | 200; https://www.leadforensics.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://www.rb2b.com` | README.md:113 | OK / OK | 200; https://www.rb2b.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://www.snitcher.com` | README.md:115 | OK / OK | 200; https://www.snitcher.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://visitorqueue.com` | README.md:117 | OK / OK | 301 → 200; https://www.leadinfo.com/?utm_source=visitorqueue.com | Final page reachable; redirect is not deletion evidence. |
| `https://warmly.ai` | README.md:119 | OK / OK | 301 → 200; https://www.warmly.ai/ | Description updated in the inherited PR: autonomous revenue agents for B2B GTM. |
| `https://apollo.io` | README.md:124 | OK / OK | 301 → 200; https://www.apollo.io/ | Final page reachable; redirect is not deletion evidence. |
| `https://argorant.com` | README.md:126 | OK / OK | 200; https://argorant.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://clay.com` | README.md:128 | OK / OK | 301 → 200; https://www.clay.com/ | Final page reachable; redirect is not deletion evidence. |
| `https://cognism.com` | README.md:130 | OK / OK | 301 ×2 → 200; https://www.cognism.com/ | Final page reachable; redirect is not deletion evidence. |
| `https://dropcontact.com` | README.md:132 | OK / OK | 301 → 200; https://www.dropcontact.com/ | Final page reachable; redirect is not deletion evidence. |
| `https://hunter.io` | README.md:134 | OK / OK | 200; https://hunter.io/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://www.kaspr.io` | README.md:136 | OK / OK | 200; https://www.kaspr.io/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://apify.com/johnvc/linkedin-company-employees-api` | README.md:138 | OK / OK | 200; https://apify.com/johnvc/linkedin-company-employees-api | Reachable; no new relevance issue recorded in the content pass. |
| `https://www.linkedin.com/sales/` | README.md:140 | OK / OK | 200; https://www.linkedin.com/sales/ | HTTP 200; readers may show a login wall, which is not deletion evidence. |
| `https://www.lusha.com` | README.md:142 | OK / OK | 200; https://www.lusha.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://www.peopledatalabs.com` | README.md:144 | OK / OK | 200; https://www.peopledatalabs.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://snov.io` | README.md:146 | OK / OK | 200; https://snov.io/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://unlimitedemailfinder.com` | README.md:148 | OK / OK | 200; https://unlimitedemailfinder.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://www.uplead.com` | README.md:150 | OK / OK | 200; https://www.uplead.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://www.voilanorbert.com` | README.md:152 | OK / OK | 200; https://www.voilanorbert.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://www.zoominfo.com` | README.md:154 | OK / OK | 200; https://www.zoominfo.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://apify.com` | README.md:159 | OK / OK | 200; https://apify.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://brightdata.com` | README.md:161 | OK / OK | 200; https://brightdata.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://browse.ai` | README.md:163 | OK / OK | 301 → 200; https://www.browse.ai/ | Final page reachable; redirect is not deletion evidence. |
| `https://github.com/browser-use/browser-use` | README.md:165 | OK / OK | 200; https://github.com/browser-use/browser-use | GitHub destination reachable; no new issue recorded. |
| `https://github.com/unclecode/crawl4ai` | README.md:167 | OK / OK | 200; https://github.com/unclecode/crawl4ai | GitHub destination reachable; no new issue recorded. |
| `https://github.com/apify/crawlee` | README.md:169 | OK / OK | 200; https://github.com/apify/crawlee | GitHub destination reachable; no new issue recorded. |
| `https://www.diffbot.com` | README.md:171 | OK / OK | 200; https://www.diffbot.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://www.firecrawl.dev` | README.md:173 | OK / OK | 200; https://www.firecrawl.dev/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://geonode.com` | README.md:175 | OK / OK | 200; https://geonode.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://github.com/Mahanaicoach/google-maps-scraper-kit` | README.md:177 | OK / OK | 200; https://github.com/Mahanaicoach/google-maps-scraper-kit | GitHub destination reachable; no new issue recorded. |
| `https://github.com/jina-ai/reader` | README.md:179 | OK / OK | 200; https://github.com/jina-ai/reader | GitHub destination reachable; no new issue recorded. |
| `https://r.jina.ai/` | README.md:179 | OK / — | — (prose) | Prose in README line 179, not a catalog resource link; no resource HTTP check was required. |
| `https://github.com/joeyism/linkedin_scraper` | README.md:181 | OK / OK | 200; https://github.com/joeyism/linkedin_scraper | GitHub destination reachable; no new issue recorded. |
| `https://github.com/nanobrowser/nanobrowser` | README.md:183 | OK / OK | 200; https://github.com/nanobrowser/nanobrowser | GitHub destination reachable; no new issue recorded. |
| `https://www.octoparse.com` | README.md:185 | OK / OK | 200; https://www.octoparse.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://phantombuster.com` | README.md:187 | OK / OK | 200; https://phantombuster.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://www.scraperapi.com` | README.md:189 | OK / OK | 200; https://www.scraperapi.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://github.com/D4Vinci/Scrapling` | README.md:191 | OK / OK | 200; https://github.com/D4Vinci/Scrapling | GitHub destination reachable; no new issue recorded. |
| `https://github.com/scrapy/scrapy` | README.md:193 | OK / OK | 200; https://github.com/scrapy/scrapy | GitHub destination reachable; no new issue recorded. |
| `https://github.com/Skyvern-AI/skyvern` | README.md:195 | OK / OK | 200; https://github.com/Skyvern-AI/skyvern | GitHub destination reachable; no new issue recorded. |
| `https://github.com/browserbase/stagehand` | README.md:197 | OK / OK | 200; https://github.com/browserbase/stagehand | GitHub destination reachable; no new issue recorded. |
| `https://github.com/vladkens/twscrape` | README.md:199 | OK / OK | 200; https://github.com/vladkens/twscrape | GitHub destination reachable; no new issue recorded. |
| `https://twtdata.com` | README.md:201 | OK / OK | 200; https://twtdata.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://xquik.com/en` | README.md:203 | OK / OK | 200; https://xquik.com/en | Reachable; no new relevance issue recorded in the content pass. |
| `https://www.zyte.com` | README.md:205 | OK / OK | 200; https://www.zyte.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://11x.ai` | README.md:210 | OK / OK | 301 → 200; https://www.11x.ai/ | Final page reachable; redirect is not deletion evidence. |
| `https://aisdr.com` | README.md:212 | OK / OK | 200; https://aisdr.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://www.amplemarket.com` | README.md:214 | OK / OK | 200; https://www.amplemarket.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://artisan.co` | README.md:216 | OK / OK | 308 → 200; https://www.artisan.co/ | Final page reachable; redirect is not deletion evidence. |
| `https://www.autotouch.ai` | README.md:218 | OK / OK | 200; https://www.autotouch.ai/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://mimikflow.com` | README.md:220 | OK / OK | 302 → 200; https://mimikflow.com/en | Final page reachable; redirect is not deletion evidence. |
| `https://overloop.com` | README.md:222 | OK / OK | 200; https://overloop.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://www.regie.ai` | README.md:224 | OK / OK | 301 → 200; https://regie.ai/ | Final page reachable; redirect is not deletion evidence. |
| `https://vendo-ai.com` | README.md:226 | OK / OK | 200; https://vendo-ai.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://ballast.to` | README.md:231 | OK / OK | 200; https://ballast.to/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://instantly.ai` | README.md:233 | OK / OK | 200; https://instantly.ai/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://lemlist.com` | README.md:235 | OK / OK | 308 → 200; https://www.lemlist.com/ | Final page reachable; redirect is not deletion evidence. |
| `https://quickmail.com` | README.md:237 | OK / OK | 200; https://quickmail.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://reply.io` | README.md:239 | OK / OK | 200; https://reply.io/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://salesforge.ai` | README.md:241 | OK / OK | 301 → 200; https://www.salesforge.ai/ | Final page reachable; redirect is not deletion evidence. |
| `https://saleshandy.com` | README.md:243 | OK / OK | 301 → 200; https://www.saleshandy.com/ | Final page reachable; redirect is not deletion evidence. |
| `https://smartlead.ai` | README.md:245 | OK / OK | 301 → 200; https://www.smartlead.ai/ | Final page reachable; redirect is not deletion evidence. |
| `https://woodpecker.co` | README.md:247 | OK / OK | 200; https://woodpecker.co/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://flatverify.com` | README.md:252 | OK / OK | 200; https://flatverify.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://www.lemwarm.com` | README.md:254 | OK / OK | 200; https://www.lemwarm.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://mailreach.co` | README.md:256 | OK / OK | 301 → 200; https://www.mailreach.co/ | Final page reachable; redirect is not deletion evidence. |
| `https://www.neverbounce.com` | README.md:258 | OK / OK | 403 (raw); reader content: https://www.neverbounce.com/ | Raw checker returned 403; direct and Jina readers returned the current email-verifier content. Do not remove. |
| `https://unlimitedemailverifier.com` | README.md:260 | OK / OK | 200; https://unlimitedemailverifier.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://warmbox.ai` | README.md:262 | OK / OK | 301 → 200; https://www.warmbox.ai/ | Final page reachable; redirect is not deletion evidence. |
| `https://www.zerobounce.net` | README.md:264 | OK / OK | 200; https://www.zerobounce.net/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://dripify.io` | README.md:269 | OK / OK | 301 → 200; https://dripify.com/ | Final page reachable; redirect is not deletion evidence. |
| `https://dux-soup.com` | README.md:271 | OK / OK | 301 → 200; https://www.dux-soup.com/ | Final page reachable; redirect is not deletion evidence. |
| `https://www.expandi.io` | README.md:273 | OK / OK | 301 → 200; https://expandi.io/ | Final page reachable; redirect is not deletion evidence. |
| `https://heyreach.io` | README.md:275 | OK / OK | 301 → 200; https://www.heyreach.io/ | Final page reachable; redirect is not deletion evidence. |
| `https://www.linkedcamp.com` | README.md:277 | OK / OK | 200; https://www.linkedcamp.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://octopuscrm.io` | README.md:279 | OK / OK | 200; https://octopuscrm.io/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://traxy.ai` | README.md:281 | OK / OK | 200; https://traxy.ai/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://www.waalaxy.com` | README.md:283 | OK / OK | 200; https://www.waalaxy.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://www.bhuman.ai` | README.md:288 | OK / OK | 200; https://www.bhuman.ai/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://www.d-id.com` | README.md:290 | OK / OK | 200; https://www.d-id.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://www.heygen.com` | README.md:292 | OK / OK | 200; https://www.heygen.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://www.sendpotion.com` | README.md:294 | OK / OK | 200; https://www.sendpotion.com/ | HTTP 200; canonical is https://sendpotion.com/, with no HTTP redirect recorded. |
| `https://www.sendspark.com` | README.md:296 | OK / OK | 200; https://www.sendspark.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://www.synthesia.io` | README.md:298 | OK / OK | 200; https://www.synthesia.io/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://www.tavus.io` | README.md:300 | OK / OK | 200; https://www.tavus.io/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://www.vidyard.com` | README.md:302 | OK / OK | 200; https://www.vidyard.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://bland.ai` | README.md:307 | OK / OK | 308 → 200; https://www.bland.ai/ | Final page reachable; redirect is not deletion evidence. |
| `https://www.retellai.com` | README.md:309 | OK / OK | 200; https://www.retellai.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://synthflow.ai` | README.md:311 | OK / OK | 200; https://synthflow.ai/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://vapi.ai` | README.md:313 | OK / OK | 200; https://vapi.ai/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://www.workforcewave.com` | README.md:315 | OK / OK | 200; https://www.workforcewave.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://aircall.io` | README.md:320 | OK / OK | 200; https://aircall.io/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://www.dialpad.com` | README.md:322 | OK / OK | 200; https://www.dialpad.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://www.fathom.video` | README.md:324 | OK / OK | 403 (raw); reader final 200: https://www.fathom.ai/ | Raw checker returned 403; direct/Jina readers finalized at https://www.fathom.ai/ with Fathom content. This is not deletion evidence. |
| `https://fireflies.ai` | README.md:326 | OK / OK | 200; https://fireflies.ai/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://www.gong.io` | README.md:328 | OK / OK | 200; https://www.gong.io/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://www.justcall.io` | README.md:330 | OK / OK | 301 → 200; https://justcall.io/ | Final page reachable; redirect is not deletion evidence. |
| `https://tldv.io` | README.md:332 | OK / OK | 200; https://tldv.io/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://anyword.com` | README.md:337 | OK / OK | 301 → 200; https://www.anyword.com/ | Final page reachable; redirect is not deletion evidence. |
| `https://copy.ai` | README.md:339 | OK / OK | 301 → 200; https://www.copy.ai/ | Final page reachable; redirect is not deletion evidence. |
| `https://jacquard.com` | README.md:341 | OK / OK | 301 → 200; https://www.jacquard.com/ | Final page reachable; redirect is not deletion evidence. |
| `https://jasper.ai` | README.md:343 | OK / OK | 301 → 200; https://www.jasper.ai/ | Final page reachable; redirect is not deletion evidence. |
| `https://lavender.ai` | README.md:345 | OK / OK | 200; https://lavender.ai/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://taplio.com` | README.md:347 | OK / OK | 200; https://taplio.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://warmer.ai` | README.md:349 | OK / OK | 200; https://warmer.ai/ | Description updated in the inherited PR: B2B lead enrichment and personalized outreach. |
| `https://writesonic.com` | README.md:351 | OK / OK | 200; https://writesonic.com/ | Description updated in the inherited PR: AI search visibility and content for GEO/AEO. |
| `https://github.com/activepieces/activepieces` | README.md:356 | OK / OK | 200; https://github.com/activepieces/activepieces | GitHub destination reachable; no new issue recorded. |
| `https://github.com/automatisch/automatisch` | README.md:358 | OK / OK | 200; https://github.com/automatisch/automatisch | GitHub destination reachable; no new issue recorded. |
| `https://github.com/FlowiseAI/Flowise` | README.md:360 | OK / OK | 200; https://github.com/FlowiseAI/Flowise | GitHub destination reachable; no new issue recorded. |
| `https://github.com/huginn/huginn` | README.md:362 | OK / OK | 200; https://github.com/huginn/huginn | GitHub destination reachable; no new issue recorded. |
| `https://www.lindy.ai` | README.md:364 | OK / OK | 200; https://www.lindy.ai/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://github.com/n8n-io/n8n` | README.md:366 | OK / OK | 200; https://github.com/n8n-io/n8n | GitHub destination reachable; no new issue recorded. |
| `https://relevanceai.com` | README.md:368 | OK / OK | 200; https://relevanceai.com/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://github.com/calcom/cal.diy` | README.md:373 | OK / OK | 200; https://github.com/calcom/cal.diy | GitHub destination reachable; no new issue recorded. |
| `https://github.com/espocrm/espocrm` | README.md:375 | OK / OK | 200; https://github.com/espocrm/espocrm | GitHub destination reachable; no new issue recorded. |
| `https://github.com/mautic/mautic` | README.md:377 | OK / OK | 200; https://github.com/mautic/mautic | GitHub destination reachable; no new issue recorded. |
| `https://github.com/postalserver/postal` | README.md:379 | OK / OK | 200; https://github.com/postalserver/postal | GitHub destination reachable; no new issue recorded. |
| `https://github.com/resend/react-email` | README.md:381 | OK / OK | 200; https://github.com/resend/react-email | GitHub destination reachable; no new issue recorded. |
| `https://github.com/twentyhq/twenty` | README.md:383 | OK / OK | 200; https://github.com/twentyhq/twenty | GitHub destination reachable; no new issue recorded. |
| `https://img.shields.io/badge/CC0-1.0-lightgrey?style=flat-square` | README.md:395 | OK / OK | 200; https://img.shields.io/badge/CC0-1.0-lightgrey?style=flat-square | Reachable; no new relevance issue recorded in the content pass. |
| `https://github.com/adops-tool/awesome-ai-outreach/blob/main/image/awesome-ai-outreach.png` | CODE_OF_CONDUCT.md:1 | OK / OK | 200; https://github.com/adops-tool/awesome-ai-outreach/blob/main/image/awesome-ai-outreach.png | GitHub destination reachable; no new issue recorded. |
| `https://github.com/adops-tool/awesome-ai-outreach` | CODE_OF_CONDUCT.md:1 | OK / OK | 200; https://github.com/adops-tool/awesome-ai-outreach | GitHub destination reachable; no new issue recorded. |
| `https://img.shields.io/badge/Contributor_Covenant-2.1-4baaaa?style=for-the-badge&logo=opensourceinitiative&logoColor=white` | CODE_OF_CONDUCT.md:3 | OK / OK | 200; https://img.shields.io/badge/Contributor_Covenant-2.1-4baaaa?style=for-the-badge&logo=opensourceinitiative&logoColor=white | Reachable; no new relevance issue recorded in the content pass. |
| `https://www.contributor-covenant.org` | CODE_OF_CONDUCT.md:3 | OK / OK | 200; https://www.contributor-covenant.org/ | Reachable; no new relevance issue recorded in the content pass. |
| `https://img.shields.io/badge/Be-Kind-brightgreen?style=for-the-badge&logo=heart&logoColor=white` | CODE_OF_CONDUCT.md:4 | OK / OK | 200; https://img.shields.io/badge/Be-Kind-brightgreen?style=for-the-badge&logo=heart&logoColor=white | Reachable; no new relevance issue recorded in the content pass. |
| `https://github.com/readme-SVG/animated-line/blob/main/STORAGE/line-svg-4BAAAA.svg` | CODE_OF_CONDUCT.md:5 | OK / OK | 200; https://github.com/readme-SVG/animated-line/blob/main/STORAGE/line-svg-4BAAAA.svg | GitHub destination reachable; no new issue recorded. |
| `https://github.com/adops-tool/awesome-ai-outreach/issues` | CODE_OF_CONDUCT.md:33 | OK / OK | 200; https://github.com/adops-tool/awesome-ai-outreach/issues | GitHub destination reachable; no new issue recorded. |
| `https://github.com/org/repo` | CONTRIBUTING.md:29 | OK / OK | 404; https://github.com/org/repo | Intentional fenced example in CONTRIBUTING; the expected 404 is not a catalog-resource defect. |
| `https://example.com` | CONTRIBUTING.md:31 | OK / OK | 200; https://example.com/ | Intentional fenced example in CONTRIBUTING; the URL is reachable. |

## Historical removals (inherited from PR #20)

The following entry was removed before this pass and is not counted as a new deletion.

| URL | Location | DNS | HTTP / final redirect | Content / classification |
| --- | --- | --- | --- | --- |
| `https://www.air.ai` | README.md (removed) | OK / OK | 301 → 200; https://air.ai/ | Removed in the inherited PR: the current domain shows defense-readiness content instead of the former AI call agent. FTC announced a settlement/proposed order on 2026-03-24; this is not an HTTP 404. |

## Evidence and limitations

- Redirect Check API documentation: https://www.redirectcheck.org/api . The API returns target status, final URL, and redirect hops; its own HTTP 200 response can contain a target error, so target fields are what matter.
- Air.ai discontinuation/relevance evidence: https://www.ftc.gov/news-events/news/press-releases/2026/03/air-ai-its-owners-will-be-banned-marketing-business-opportunities-settle-ftc-charges-company-misled and the current https://air.ai/ page.
- Current official content used for description updates: https://gummysearch.com/ , https://keyhole.co/ , https://clearbit.com/ , https://warmly.ai/ , https://warmer.ai/ , and https://writesonic.com/ .
- G2, NeverBounce, Fathom, and Otterly have reader/CDN or bot-protection variability. Their raw statuses are preserved above; independent content was not converted into a false universal HTTP 200 claim.
- Local Markdown assets, heading anchors, code fences, and `git diff --check` were validated after the edits.
- Intentional examples and prose remain unchanged: `https://github.com/org/repo`, `https://example.com`, and README `https://r.jina.ai/`.
