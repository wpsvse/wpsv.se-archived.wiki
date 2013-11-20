## Inledning

Grundmålet är att så snart som möjligt återskapa det som tidigare fanns på wpsv.se, men i ny kostym och med ny mjukvara för forum. Här kommer aspekten med att skapa funktionalitet för funktioner som tidigare fanns, men då i t.ex vBulletin. Alla specialfunktioner har tidigare varit "inbyggda" i temat. Det kan vara bra att dela upp dessa efter portaldelar och flytta ut dom som tillägg, samt att säkra upp och förbättra där det behövs.

Alla tidigare funktioner finns att hitta under [Branch 3.0](https://github.com/EyesX/wordpress-sverige-dev/tree/3.0).

Se följande wiki för informationsstruktur https://github.com/EyesX/wordpress-sverige-dev/wiki/Informationsstruktur-f%C3%B6r-projektet

## Ny grunddesign

Eftersom vi vill ha alla delar responsiva så är det enklaste och effektivaste att skapa en ny grunddesign, det utifrån vad vi kommer fram till med skissar i [#16](https://github.com/EyesX/wordpress-sverige-dev/issues/16) . Vi använder sedan ramverk för att få en grovgrund att jobba med. Vi har här valt Bootstrap 3 och Underscores.

1. **Kom överens om en skiss att jobba emot** [#16](https://github.com/EyesX/wordpress-sverige-dev/issues/16)
1. **Skapa ny unik logotyp** [#15](https://github.com/EyesX/wordpress-sverige-dev/issues/15)
2. **Skapa grundmallar i html/css/js utifrån vald skiss.**
  1. **Generella mallar för;**
    1. Startsida
    2. Sida med sidofält
    3. Sida, fullbredd
    4. Inlägg
    5. Kommentarer
    6. Sökresultat
    7. Arkiv
    8. Formulär _(kommentarer/forumsvar/uppföljning/kontakt)_
    9. Widgets
  2. **Utökade mallar för;**
    1. Forumstartsida
    2. Forumkategori
    3. Foruminlägg
    4. Forum, sökresultat
    5. Medlemsprofiler
    6. Aktiviteter _(BuddyPress)_
    7. Grupper _(BuddyPress)_
    8. Gruppforum _(BuddyPress/bbPress)_
    9. Filarkiv, startsida
    10. Filarkiv, kategori
    11. Filarkiv, "single"
    12. Filarkiv, sökresultat
    13. Ärendesystem, startsida
    14. Ärendesystem, kategori
    15. Ärendesystem, "single"
    16. Ärendesystem, sökresultat
    17. Ärendesystem, kommentarer _(uppföljning)_
    18. Wiki, startsida, dokument uppdelade efter kategorier _(använder Wiki från WPMUdev)_
    19. Wiki, kategori
    20. Wiki, "single"
    21. Wiki, sökresultat
    22. Wiki, kommentarer _(diskussion för dokument)_
3. **Slå samman grundmallar med Underscores ramverk.**

## Extra funktionalitet (tillägg)

Tidigare har den mesta av extra funktionalitet legat direkt i temat. Detta bör nu istället flyttas ut som egna tillägg så att vi enklare kan hantera och felsöka dessa. Att tänka på är att inget av dessa tillägg bör generellt ha någon inline CSS. Alla tidigare funktioner finns att hittas under [Branch 3.0](https://github.com/EyesX/wordpress-sverige-dev/tree/3.0)

1. **Filarkiv** - Skapa utifrån en egen posttyp [#7](https://github.com/EyesX/wordpress-sverige-dev/issues/7) 
  1. **Filer** - Huvudsida som visar senaste tillgängliga nedladdningar.
  2. **Kategorisering** - Egen taxanomi.
  3. **Kategoriikoner** - Visa visuellt vilken kategori en viss fil tillhör.
  4. **Filtaggar** - Egen taxanomi.
  5. **Filtrering** - Skapa alternativ för att filtrera vilka filer som visas (t.ex nyaste/äldsta, fallande/stigande)
  7. **Redirect download** - Skapa en omdirigering till filnedladdning för efterfrågad fil.
  8. **Uppladdning** - Hantering för uppladdning av filer publikt (och via admin). Här har vi tidigare använt GravityForms (licensen finns fortfarande).
2. **Ärendesystem** - Skapa utifrån en egen posttyp [#8](https://github.com/EyesX/wordpress-sverige-dev/issues/8)
  1. **Tracker** - Huvudsida som visar ärenden uppdelat på projekt med filtreringsalternativ.
  2. **Kategorisering** - Egna taxanomier.
  3. **Ärendehantering** - Möjligheten att enkelt hantera ärenden via admin (ändra status osv).
  4. **Frontend posting** - Användare ska kunna posta ärenden från frontend. Alternativ baserat på användarroll. Här har vi tidigare använt GravityForms (licensen finns fortfarande).
3. **Extra forumtillägg** - Tillägg som behövs för att göra bbPress till ett fullgott forum.
  1. **Inläggsrapportering** [#21](https://github.com/EyesX/wordpress-sverige-dev/issues/21)
     * Skapa funktion för att tillåta rapportering av inlägg som t.ex bryter mot reglerna.
     * Moderatorer och forumledare ska få notifikation om rapportering via mail.
     * Ska vara synligt som t.ex en liten varningsikon vid varje inlägg i forumet.
  1. **Markera som löst/Uppskattningssystem** [#9](https://github.com/EyesX/wordpress-sverige-dev/issues/9)/[#10](https://github.com/EyesX/wordpress-sverige-dev/issues/10)
    * Forumanvändare ska kunna markera behjälpliga svar i forumet och på så sätt även ge svarsförfattaren "uppskattningspoäng". Ämnesskaparen och moderatorer/admins kan markera ett svar som "det som löste dennes frågeställning". 
3. **Översättningsplattform** - Fristående installation av GlotPress som använder användartabellerna i WordPress för inloggning.