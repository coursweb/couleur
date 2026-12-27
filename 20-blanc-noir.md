---
layout: page
title: Blanc et noir
permalink: blanc-noir.html
---

Sur l'usage du blanc: 

[https://www.instagram.com/p/DR4bSh3DED_/](https://www.instagram.com/p/DR4bSh3DED_/)

Dans ce post, le designer Milan Dobariya (@mddesigns43) préconise de ne pas utiliser du blanc pur: “stop using pure white — it looks harsh and lifeless”. Il indique que Pantone a désigné comme "Pantone Color of the Year 2026" *Cloud Dancer* : "a soft, breathable off-white with warmth, depth, and character".

> Pure white can feel cold and digital.
> Cloud Dancer feels calm, human, intentional — like air, space, clarity.

- Cloud Dancer : #f0eee9
- Snow (Softly Radiant) : #fffafa <!-- part 1 - https://www.instagram.com/p/DOnwt8rifLl/ 15.sept.2025 -->
- Ivory (Warm Elegance) : #fffff0
- Off White (The soft touch): #FAF9F6
- Alice Blue (A Hint of Sky) : #f0f8ff
- Ghost White (Whisper of Cool) : #f8f8ff
- Marble : #f2f8fc <!-- part 2 - 29.oct.2025 -->
- Winter : #f9fdfe
- Creamy : #FFFFF5
- Egg Shell : #f8feff
- Cultured Gray : #f5f5f5
- Cold Steel : #F8F7F4
- Pearl : #fcfcf7 <!-- part 3 - 5.dec.2025 -->
- Bright Gray : #ededed
- Anti-Flash White : #f0f2f5
- Floral White : #fbfaf2
- Cultured : #F4F7F7
- Bone White : #F9F6EE <!-- part 4 - https://www.instagram.com/p/DW8vjoSjEXe/ -->
- Parchment : #FCF5E5
- Mint Cream : #F5FFFA
- Greek Villa : #EFEDE2
- Chantilly Lace : #EEEEE9
{: .couleurs .blancs}


Pour le noir, [son conseil](https://www.instagram.com/p/DTnDgFkCeG_/?utm_source=ig_web_copy_link&igsh=MzRlODBiNWFlZA==): 

> Use off-blacks with subtle undertones.
> A deep graphite, a cool space-black, a warm espresso — they add richness and dimension your audience can feel instantly.

- Dark Slate Gray : #191919 <!-- part 1 -->
- Outer Space : #252525
- Obsidian : #081215
- Rich Black : #0a0a0a
- Coffee Bean : #1b1b1b
- Charcoal Gray : #121212
- Deep : #101923 <!-- part 2 -->
- Graphite Black : #1A1A1A
- Deep Space : #0D0F10
- Smoky Umber : #191411
- Mocha Black : #221F1B
- Inkstone : #1E1E1E
- Deep Deep Violet : #121016 <!-- part 3 -->
- Dark Gunmetal : #0b1211
- Steel Ink : #151517
- Warm Espresso : #110e0c
{: .couleurs .noirs}

<style>
/* Chaque aplat est entouré d'un bord de blanc pur ou de noir pur */
.post-content ul.couleurs {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(8em, 1fr));
  gap: 0.8em;
  margin: 1.5em 0 2.5em;
  padding: 0.8em;
  list-style: none;
  print-color-adjust: exact;
}
.post-content ul.blancs { background: #fff; color: #222; }
.post-content ul.noirs { background: #000; color: #aaa; }
.post-content ul.couleurs li {
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
  min-height: 7em;
  margin: 0;
  padding: 0.75em;
  font-size: 0.9em;
  line-height: 1.35;
}
.post-content ul.couleurs strong { color: inherit; }
.post-content ul.couleurs span { text-transform: uppercase; }
</style>

<script>
/* Colore chaque ligne « Nom : #code » (deux codes = deux moitiés) */
document.querySelectorAll('ul.couleurs li').forEach(function (li) {
  var codes = li.textContent.match(/#[0-9a-f]{6}/gi);
  if (!codes) return;
  var parts = li.textContent.split(/\s*:\s*/);
  var name = document.createElement('strong');
  var code = document.createElement('span');
  name.textContent = parts[0];
  code.textContent = parts[1].trim();
  li.replaceChildren(name, ' ', code);
  li.style.background = 'linear-gradient(90deg, ' + codes[0] + ' 50%, ' + codes[codes.length - 1] + ' 50%)';
});
</script>
