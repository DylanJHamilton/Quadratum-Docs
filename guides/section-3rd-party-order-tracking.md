# Order help

[All documentation](../README.md) · [Support](../SUPPORT.md)

Content and merchandising.

## Add and configure

1. Open Online Store > Themes > Customize for an unpublished copy. Choose the page template, select Add section, and choose Order help.
2. Connect your own content and media before adjusting layout, typography, color, and spacing. Section overrides take priority where the section offers them.
3. Preview desktop and mobile, test any links or controls, and save. Publish only after reviewing the complete customer journey.

Directs customers to their account or their order confirmation email.

### Enable section

Turn on “Enable section” to apply that behavior. Turn it off to remove that behavior. Other settings can affect whether the result is visible; check the section preview after changing it.

Default: `True`.

<details><summary>Reference for connected builders</summary>

Setting: `enable_section`. Type: `checkbox`.

</details>

### Section aria-label

Enter the section aria-label. Replace sample wording with your own content; leave optional fields empty when you do not need them.

Default: `Track your order`.

<details><summary>Reference for connected builders</summary>

Setting: `aria_label`. Type: `text`.

</details>

## Content

### Kicker

Enter the kicker. Replace sample wording with your own content; leave optional fields empty when you do not need them.

Default: `Order tracking`.

<details><summary>Reference for connected builders</summary>

Setting: `kicker`. Type: `text`.

</details>

### Heading

Enter the heading. Replace sample wording with your own content; leave optional fields empty when you do not need them.

Default: `Track your order`.

<details><summary>Reference for connected builders</summary>

Setting: `heading`. Type: `text`.

</details>

### Explanation

Use the rich text editor for paragraphs, lists, emphasis, and links. Use descriptive link text and headings in a logical order.

Default: `<p>Find your purchase and its latest fulfillment details.</p>`.

<details><summary>Reference for connected builders</summary>

Setting: `body`. Type: `richtext`.

</details>

### Button label

Enter the button label. Replace sample wording with your own content; leave optional fields empty when you do not need them.

Default: `View my orders`.

<details><summary>Reference for connected builders</summary>

Setting: `button_label`. Type: `text`.

</details>

### Show additional help text/link

Turn on “Show additional help text/link” to apply that behavior. Turn it off to remove that behavior. Other settings can affect whether the result is visible; check the section preview after changing it.

Default: `True`.

<details><summary>Reference for connected builders</summary>

Setting: `show_secondary_help`. Type: `checkbox`.

</details>

### Secondary help text

Enter the secondary help text. Replace sample wording with your own content; leave optional fields empty when you do not need them.

Default: `Can’t find your order?`.

<details><summary>Reference for connected builders</summary>

Setting: `secondary_help_text`. Type: `text`.

</details>

### Secondary help URL

Select a Shopify destination or paste a valid URL. Use a descriptive button or link label. Empty destinations usually hide the associated action.

<details><summary>Reference for connected builders</summary>

Setting: `secondary_help_url`. Type: `url`.

</details>

## Button options

### Button style

Choose one of the supported options below for button style. Only the selected option applies; other settings can further customize its appearance.

Default: `primary`.

Options: Primary, Secondary, Ghost.

<details><summary>Reference for connected builders</summary>

Setting: `button_style`. Type: `select`.

`primary`, `secondary`, `ghost`

</details>

## Layout and styling

### Layout variant

Choose one of the supported options below for layout variant. Only the selected option applies; other settings can further customize its appearance.

Default: `card`.

Options: Card, Full width, Split.

<details><summary>Reference for connected builders</summary>

Setting: `layout_variant`. Type: `select`.

`card`, `full_width`, `split`

</details>

### Background style

Choose one of the supported options below for background style. Only the selected option applies; other settings can further customize its appearance.

Default: `surface`.

Options: Surface, Contrast, Brand color.

<details><summary>Reference for connected builders</summary>

Setting: `background_style`. Type: `select`.

`surface`, `contrast`, `brand`

</details>

### Content alignment

Choose one of the supported options below for content alignment. Only the selected option applies; other settings can further customize its appearance.

Default: `center`.

Options: Left, Center.

<details><summary>Reference for connected builders</summary>

Setting: `alignment`. Type: `select`.

`left`, `center`

</details>

### Show tracking icon

Turn on “Show tracking icon” to apply that behavior. Turn it off to remove that behavior. Other settings can affect whether the result is visible; check the section preview after changing it.

Default: `True`.

<details><summary>Reference for connected builders</summary>

Setting: `show_icon`. Type: `checkbox`.

</details>

### Icon style

Choose one of the supported options below for icon style. Only the selected option applies; other settings can further customize its appearance.

Default: `package`.

Options: Package, Truck, Clock, Custom.

<details><summary>Reference for connected builders</summary>

Setting: `icon_style`. Type: `select`.

`package`, `truck`, `clock`, `custom`

</details>

### Custom icon (optional when icon style = custom)

Select or upload an image. Add descriptive alt text and set its focal point in Shopify Files. Check the crop on both desktop and mobile; the image does not change the original file.

<details><summary>Reference for connected builders</summary>

Setting: `custom_icon`. Type: `image_picker`.

</details>

## File reference

`sections/3rd-party-order-tracking.liquid`
