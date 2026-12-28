## Details

vibe-launch-audit is a zero-dependency Python CLI (Python 3.9+) that runs 12 pre-launch checks on a local build folder, an HTML file, or a live URL. It looks for a missing or weak title and meta description, accidental noindex, robots.txt and sitemap problems, a missing canonical, missing Open Graph and X card tags, a missing favicon, missing JSON-LD, a missing mobile viewport, an empty h1 or images without alt text, and leaked localhost URLs, debug flags, test keys or placeholder text. It prints a 0-100 score and the fixes, and can fail a build with --min-score. A SKILL.md lets Claude Code, Cursor or Gemini CLI run the same checks before launch.

## Pricing

The CLI and its SKILL.md are free and open source under the MIT license. The maker also sells paid launch packs that add an HTML auto-fixer, social card templates and a GitHub Actions gate.

## Links

- Source: <https://github.com/yfdcbigb/vibe-launch-audit>

License: MIT.
