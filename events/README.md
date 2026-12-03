# Publishing Google-eligible event pages

Create one public HTML page per confirmed show date. Do not mark up recurring weekly dates on a single page.

Before publishing, confirm:
- Exact event name and date/time (with +05:30 timezone)
- End time or duration
- Venue name and full street address, Pune, Maharashtra, India
- Current ticket URL and actual price/currency
- Public poster image URL
- Event status and attendance mode

Use Event JSON-LD (https://schema.org/Event) on each individual event page. The structured data must exactly match visible page content. Use a unique canonical URL for each show. Do not use past dates, placeholder values, speculative recurrence, or stale ticket prices.

Validate each page with Google's Rich Results Test, then inspect/request indexing in Search Console. Valid markup does not guarantee a rich result or event carousel placement.

Official guidance:
- https://developers.google.com/search/docs/appearance/structured-data/event
- https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data
- https://search.google.com/test/rich-results
