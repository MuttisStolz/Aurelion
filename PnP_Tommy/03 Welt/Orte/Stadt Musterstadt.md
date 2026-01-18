---
title: Musterstadt
bild: "[[Pasted image 20260118144401.png]]"
kategorie: Stadt
---


```dataviewjs
const p = dv.current();

dv.el("div", `
> [!wikibox]+ ${p.title}
> !${p.bild}
> **Einwohnerzahl:** ${p.einwohnerzahl}
> **Oberhaupt:** ${p.oberhaupt}
> **Politisch:** ${p.politisch}
`);
```
