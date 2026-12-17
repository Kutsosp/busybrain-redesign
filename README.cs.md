[English](README.md) | [Čeština](README.cs.md)

# busybrain-redesign

Náhled nového designu webu Busy Brain Coach, praxe ADHD koučinku Ireny Stika (současný web: https://www.busybrain.coach/).

Jde o statický náhled designu, ne o ostrý web. Na GitHub Pages je zveřejněný proto, aby si ho šlo projít v prohlížeči. Každá stránka má značku `noindex, nofollow`, takže ji vyhledávače nezařadí do výsledků.

## Co obsahuje

- `index.html`: úvodní stránka
- `about.html`: co je ADHD koučink
- `about-me.html`: o Ireně
- `faq.html`: 13 otázek ze současného webu
- `contact.html`: úvodní hovor, LinkedIn a recenze klientů

## Jak je postavený

- Čisté HTML a CSS, jediný malý skript (`site.js`) ovládá mobilní menu.
- Písma (Bricolage Grotesque, Nunito Sans) jsou uložená ve složce `fonts/`.
- Fotografie a certifikační odznaky se načítají z obrázkového serveru Squarespace, na kterém běží současný web. Ikony se načítají ze stylu Phosphor na unpkg.
- Obsah pochází ze současných stránek busybrain.coach. Nepřibyly žádné ceny, kontakty ani tvrzení, která na současném webu nejsou.

## Zobrazení na vlastním počítači

Stačí otevřít `index.html` v prohlížeči. Není potřeba nic sestavovat ani spouštět server.

## Omezení

- Obrázky závisí na současném webu na Squarespace. Pokud se zruší, přestanou se načítat.
- Odkazy na rezervaci vedou na stávající stránku úvodního hovoru v CoachVantage.
- Veškerý obsah i fotografie patří Ireně Stika. Repozitář nemá licenci, takže k opětovnému použití nedává žádná práva.
