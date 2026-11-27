# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

GitHub-flavoured Markdown with inline HTML in `README.md`, rendered by github.com. There is no build step and no runtime. Images are local SVGs in `assets/`, banners from the public project repos, or external image services (shields.io, readme-typing-svg, skillicons.dev). Routes and projects are also plain text, so the page works when an image fails. A GitHub Actions workflow (`.github/workflows/blog-posts.yml`) can write posts between the `BLOG-POST-LIST` markers.

## Users

Three audiences, with equal weight:

- Founders and businesses who decide whether to give Malva Dev a build or rescue project.
- Recruiters and hiring managers who screen Dru Connold for a role.
- Developers who evaluate or use the open-source MCP and tooling repositories.

## Product Purpose

The GitHub profile README for Dru Connold, senior full-stack and AI engineer in South Africa and founder of Malva Dev. It has two jobs with equal weight:

- Route visitors to the site (flumpiey.github.io), the CV, malvadev.com and LinkedIn.
- Show the open-source work, so that visitors open and use the repositories.

Success is a click-through to a route, or a visit to a pinned repository.

## Positioning

Project rescue: Dru takes unstable or failed builds to production quality. The current open-source focus is AI and agent tooling: MCP servers and tooling for LLM agents.

## Operating Context

- github.com renders the README in a light or dark theme that the visitor chooses. Each image must work in both themes.
- GitHub sanitises HTML: no CSS, no scripts, no web fonts. Theme switching uses `<picture>` with `prefers-color-scheme`.
- GitHub splits `srcset` values at commas. Encode commas in `srcset` URLs as `%2C`.
- External image services cache their output for hours, and they can go offline.

## Capabilities and Constraints

- The repository is public. Committed files contain no email addresses, phone numbers, hostnames, client names, Windows paths or tokens.
- Contact details stay protected from scrapers. Link to the site and LinkedIn, not to raw email or phone.
- Make no claims beyond the site copy (flumpiey.github.io) and the CV. Add no metrics, testimonials or client claims.
- Project cards show only the owner's own, non-client projects. Public repos link to the repo: manager-mcp, linkwarden-mcp, devcontainer-features. Private repos show a card with no link and say "private": dstack, PriceSentry, Whenstill (repo name MeditationTimer).
- The site repository (flumpiey.github.io) is the source of truth for content and design tokens. Do not edit it from here.
- Open decision: no RSS feed exists. The blog workflow skips until the repository variable `BLOG_FEED_URL` holds a feed URL.

## Brand Commitments

- Names: Dru Connold, Malva Dev (malvadev.com).
- The design matches flumpiey.github.io. Its tokens are in that repository's `src/app.css` and DESIGN.md.
- Voice: British spelling, no emojis, no em or en dashes.

## Evidence on Hand

- Site: https://flumpiey.github.io. CV: https://flumpiey.github.io/cv.
- LinkedIn: https://linkedin.com/in/dru-connold. Company: https://malvadev.com.
- Public repositories: manager-mcp, linkwarden-mcp, dstack-skills, devcontainer-features.
- There are no testimonials. Do not create any.

## Product Principles

1. Give routes and open-source work equal weight.
2. Serve clients, recruiters and developers equally.
3. State only claims that the site or the CV supports.
4. Keep every element legible in the GitHub light and dark themes.
5. Keep contact details and client names out of the public repository.

## Accessibility & Inclusion

WCAG 2.2 AA is a required standard. Every image has alt text. Text contrast is 4.5:1 or better in both themes.

Accepted exception (owner decision, 2026-11-27): the typing line plays once for about 17 s with no pause control, which fails WCAG 2.2.2. Its alt text carries all four lines.
