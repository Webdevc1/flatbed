# Flatbed

Turns photos of paper into a flat, shadow-free PDF. It finds the page edges itself; drag the corners if it gets one wrong.

Double-click `Flatbed.html` to open it. It needs no install and no internet.

The page finding (edge detection, Hough lines, perspective), the shadow removal and the black and white PDF compression are written from scratch inside the one file. Limits: it can't flatten a curled page or an open book, and a bright lamp reflection hides the ink under it.
