---
'@radix-ui/react-select': patch
'@radix-ui/utils': patch
'radix-ui': patch
---

Fixed `Select` opening after a virtual pointer press was canceled with `preventDefault()` in `onPointerDown`.
