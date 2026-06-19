---
title: Fix zoom modal leaving a stuck body scroll lock and reopening itself
issue: 9197
author: Ullrich
author_email: antonoxx@gmx.de
---
# Storefront
* Changed `_loadImages` in `src/plugin/zoom-modal/zoom-modal.plugin.js` to guard the deferred `_showModal` call with a load generation and a dismissed flag, so a late-firing `onload`/`onerror` of a superseded image load can no longer reopen the zoom modal after it was closed.
* Added `_resetBodyScrollLock` to `src/plugin/zoom-modal/zoom-modal.plugin.js` which is triggered on `hidden.bs.modal` to remove a scroll lock (`modal-open` class, `overflow`/`padding-right` styles, `data-bs-*` attributes and leftover `.modal-backdrop` elements) that Bootstrap can leave stuck on the `<body>`, making the page unscrollable.
