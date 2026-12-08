# Device storefront

[All documentation](../README.md) · [Support](../SUPPORT.md)

Theme Settings.

## Add and configure

1. Open Online Store > Themes > Customize, then select Theme Settings and Device storefront.
2. Set shared defaults here. A section with its own override may retain that override; select the section to adjust it.
3. Preview a home, product, collection, and cart page before saving shared changes.

### Use device storefront styling

Turn on “Use device storefront styling” to apply that behavior. Turn it off to remove that behavior. Other settings can affect whether the result is visible; check the section preview after changing it.

Adds specification-led cards and a coordinated technology-store presentation.

Default: `False`.

<details><summary>Reference for connected builders</summary>

Setting: `technology_storefront`. Type: `checkbox`.

</details>

### Storefront brand name

Enter the storefront brand name. Replace sample wording with your own content; leave optional fields empty when you do not need them.

<details><summary>Reference for connected builders</summary>

Setting: `storefront_brand_name`. Type: `text`.

</details>

### Catalog vendor restriction

Enter the catalog vendor restriction. Replace sample wording with your own content; leave optional fields empty when you do not need them.

Optional presentation filter for a single-brand showroom. Does not unpublish products or restrict other sales channels.

<details><summary>Reference for connected builders</summary>

Setting: `catalog_vendor`. Type: `text`.

</details>

### Editorial collection

Choose an existing collection. Manage its products, title, image, and description under Products > Collections.

<details><summary>Reference for connected builders</summary>

Setting: `editorial_collection`. Type: `collection`.

</details>

### Editorial collection image asset

Enter the editorial collection image asset. Replace sample wording with your own content; leave optional fields empty when you do not need them.

<details><summary>Reference for connected builders</summary>

Setting: `editorial_collection_asset`. Type: `text`.

</details>

## File reference

`config/settings_schema.json`
