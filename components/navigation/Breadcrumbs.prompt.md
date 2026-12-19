Location trail for deep pages (programme detail, journal article).

**Rules** ([PAGE-02](../../ui_kits/website/search-visibility/pages.md), [SCHEMA-07](../../ui_kits/website/search-visibility/schema.md)):
- Never start the trail with Home. Search results already show the domain.
- A top-level page has no trail: one item would only repeat the H1.
- On a Journal article the visible trail stops at the parent ("Journal"); the `BreadcrumbList` still ends with the article.
- Wrap the trail in a `div` with `data-nosnippet` ([PAGE-09](../../ui_kits/website/search-visibility/pages.md)), so Google never uses it as a description.

```jsx
<Breadcrumbs items={[{label:"Programmes", href:"/en/programmes"}, "Detox"]} />
```

**Motion.** Ancestor links take `--text-primary` and a Cotton Seed underline on hover, 160ms. The current page does not hover.

**RTL.** The trail reads right to left. Keep the `/` separator. Do not swap it for a backslash or a flipped chevron.
