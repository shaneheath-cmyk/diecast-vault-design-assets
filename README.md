# Diecast Vault — Design Assets

Visual reference package for the Base44 **Diecast Vault** collector inventory application.

## Builder instruction

Use the PNG files as visual design references. Rebuild interface elements as responsive, accessible React/CSS components rather than placing the interface screenshots into the page as flattened images.

The collector-vault background is the only image intended to be used directly as a full-page background asset.

## Assets

| File | Purpose |
| --- | --- |
| `assets/diecast-vault-background.png` | Full-page collector-vault background |
| `references/brand-tabs-interface.png` | Brand/category tabs and Add Item button treatment |
| `references/automotive-stat-cards.png` | Automotive metric-card icons and card styling |
| `references/collection-value-chart.png` | Brand-value chart and automotive filter styling |

## UI direction

- Premium automotive collector archive
- Dark museum/display-vault atmosphere
- Enamel, gunmetal and restrained metallic detailing
- Brand names presented as plain text; do not reproduce protected logos
- Live controls must retain accessible contrast, keyboard focus and responsive behaviour
- Keep catalogue content readable over the photographic background

## Recommended background CSS

```css
.app-shell {
  min-height: 100vh;
  background-image:
    linear-gradient(rgba(8, 10, 12, 0.22), rgba(8, 10, 12, 0.32)),
    url("/assets/diecast-vault-background.png");
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  background-attachment: fixed;
}
```

## Component mapping

- **Total Units:** stacked tyre icon
- **Catalog Entries:** steering-wheel icon
- **Invested:** piston and currency marker
- **Estimated Value:** rising speedometer
- **Brand tabs:** enamel collector badges with automotive silhouettes
- **Chart:** brand-correlated colours, labelled values and instrument-panel framing

## Notes

These concepts are brand-neutral design references inspired by die-cast collecting culture. No third-party logos are included.
