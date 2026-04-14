---
author: Lektion 7 - Projektbygge
date: MMMM dd, YYYY
paging: "%d / %d"
---

# Lektion 7

## Dagens agenda

1. Frågor och repetition
2. Projektbygge: Salinaka
3. Eget arbete med handledning

---

# Kommentar

Jag upplever att kursmaterialet (videos) som du lagt upp på Omniway har väldigt lågt ljud, jag får höja till max men behöver ändå koncentrera mig för att höra vad du säger.

---

# Fråga

Vad är skillnaden på index.css och App.css?
Finns det någon hierarki på css-filerna?
Hur undviker vi krockar med stylingen när vi skapar enskilda css-filer för våra komponenter?

# Svar

`index.css` är till för global styling.

`App.css` är som vilken per-komponent styling fil egentligen - styling specifik för element i `App.jsx`

Använd prefixes per komponent för att undvika krockar. För att undvika krockar inom enskila css-filer finns det inte mycket att göra bortom att bara lösa eventuella krockar.
