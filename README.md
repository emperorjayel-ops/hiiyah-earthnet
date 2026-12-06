# HIIYAH Telecom / EarthNet

HIIYAH Telecom / EarthNet app — self-contained web build (`index.html`), exported from the live app on 2026-11-23.

Front domain: not picked yet

Navigation (2026-12-06): every section is its own dedicated page view — Home, Network, Services, Hubs, Console, the informational Family Apps page, and Connections — switched by hash page routes (`#/services`, `#/console`, …), never by in-page anchor scrolling. The browser Back button returns to the previous page, each page opens at its top, and the only scroll-to-top is a floating "Back to top" button that appears after scrolling down. Legacy `#services`-style anchors are rewritten to the matching page route.

Connections stay discreet (2026-12-06): nothing in the main navigation or on the Home page promotes connecting. Linking this app to the other family apps (the connect toggles and mesh diagram), wallet information, and social sharing all live on the Connections page, reached from a small "Connections" link in the footer, next to the rights line. The Family Apps page (`#/apps`) is informational only — it describes each family app and carries no connect controls.

Shared by OPS' Broker
