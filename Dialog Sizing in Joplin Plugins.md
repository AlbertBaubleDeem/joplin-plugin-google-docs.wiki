# Dialog Sizing in Joplin Plugins

This document explains how to properly size plugin dialogs in Joplin, based on extensive debugging and testing.

## The Problem

When creating dialogs using `joplin.views.dialogs`, the default `fitToContent` mode (which is enabled by default) often results in dialogs that are too narrow, with content being clipped on the right side. Standard CSS approaches like `min-width` on content elements don't work as expected.

## Root Cause

Joplin's dialog system works as follows:

1. Plugin HTML content is rendered inside an `<iframe>`
2. The iframe contains a `#joplin-plugin-content` div with `display: flex; flex-direction: column`
3. A `ResizeObserver` watches this container and reports its size via `getBoundingClientRect()`
4. The reported size is used to set the iframe dimensions via CSS variables

**The issue:** The `#joplin-plugin-content` flex container doesn't automatically expand to accommodate children with `min-width`. The container's width is constrained by its parent (the iframe), which starts at only 200px wide.

## The Solution

Inject a `<style>` tag that forces the container to size itself based on its content:

```html
<style>#joplin-plugin-content { width: max-content; }</style>
<div style="padding: 20px; min-width: 420px; box-sizing: border-box;">
  <!-- your content here -->
</div>
```

### Key Components

1. **`width: max-content` on `#joplin-plugin-content`**: This CSS value tells the flex container to size itself based on its content's intrinsic maximum width, rather than being constrained by its parent.

2. **`min-width: 420px` on the outer div**: This sets the minimum width for your content. Adjust this value as needed.

3. **`box-sizing: border-box`**: Ensures padding is included in the width calculation.

## Why Other Approaches Failed

| Approach | Why It Failed |
|----------|---------------|
| `min-width` alone | Flex container doesn't expand beyond parent iframe's initial width |
| `width: 100%` | Makes content fill the narrow initial width, not expand it |
| Spacer buttons | Buttons are outside the webview; they expand the dialog but not the webview content area |
| `setFitToContent(false)` | Creates a huge 90vw × 80vh dialog, not suitable for small forms |

## Complete Example

```typescript
async function showMyDialog(j: any): Promise<void> {
  const dialogId = 'my-dialog-' + Date.now();
  const dialog = await j.views.dialogs.create(dialogId);
  
  const html = `
    <style>#joplin-plugin-content { width: max-content; }</style>
    <div style="padding: 20px; min-width: 420px; box-sizing: border-box;">
      <h2 style="margin: 0 0 16px 0;">My Dialog Title</h2>
      <p>Dialog content goes here.</p>
      <form name="f">
        <input type="text" name="field" style="width: 100%;" />
      </form>
    </div>
  `;
  
  await j.views.dialogs.setHtml(dialog, html);
  await j.views.dialogs.setButtons(dialog, [
    { id: 'cancel', title: 'Cancel' },
    { id: 'ok', title: 'OK' },
  ]);
  
  const result = await j.views.dialogs.open(dialog);
  // Handle result...
}
```

## Key Takeaways

1. **Always include the style tag** with `width: max-content` on `#joplin-plugin-content`
2. **Use `min-width`** on your outer container to set minimum dialog width
3. **Include `box-sizing: border-box`** when using padding with min-width
4. The dialog will automatically size to fit content, respecting your minimum width
5. Content wider than `min-width` will cause the dialog to expand accordingly

## Technical Details

Relevant Joplin source files (as of late 2024):
- `packages/app-desktop/services/plugins/UserWebviewIndex.js` - Handles content injection and size reporting
- `packages/app-desktop/services/plugins/UserWebviewIndex.html` - Base HTML with container styles
- `packages/app-desktop/services/plugins/styles/plugin-user-webview.scss` - Iframe sizing CSS
- `packages/app-desktop/services/plugins/hooks/useContentSize.ts` - Content size measurement hook

The `ResizeObserver` watches `#joplin-plugin-content` and reports size changes. With `width: max-content`, the container properly expands to fit children with `min-width`, and this expanded size is correctly reported back to resize the iframe.

