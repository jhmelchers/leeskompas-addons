# Wijzigingen

Korte lijst van wat er nieuw is in Leeskompas, het nieuwste bovenaan.

## Nieuw

- Collectie: een onderdeel Controle met de verschillen tussen jouw leesstatus en je bibliotheek (kies Houd mijn keuze of Volg mijn bibliotheek), de gegevens die nagelopen moeten worden en voorstellen voor collectieven (Bevestigen of Afwijzen). Bij een lange lijst staat er Toon meer boeken.
- Collectie: in Controle staan nu ook Boeken om te bekijken: boeken waarvan niet zeker is of ze hetzelfde boek bleven in je bibliotheek, en werken waarin twee verschillende boeken zijn terechtgekomen. Leeskompas verplaatst of voegt daar niets meer zelf samen; je leesstatus en notities blijven staan. Jij kiest per boek (met een voorbeeld van de gevolgen en een back-up vooraf): Dit is hetzelfde boek, Dit is een ander boek of Boek apart zetten. Ook bij de gegevens om na te lopen staat nu Toon meer gegevens.
- Auteur: een filter Taal bij Meer filters, zodra de boeken van een auteur in meer dan één taal bestaan.
- Collectie: een nieuw tabblad Collectie met Boeken, Plekken, Scanner en Importeren. Je voegt zelf een fysiek, digitaal of audioboek toe (met plek), wijzigt of verwijdert je eigen exemplaren (met bevestiging), beheert plekken en bekijkt een voorvertoning van Auteur Radar voordat je die toepast. Boeken uit je bibliotheek blijven alleen-lezen.
- Auteur: nog maar één coverweergave met een filter op serie (Alle, een serie, Losse boeken); een serie staat in leesvolgorde. Via "Meer filters" combineer je bezit, leesstatus en nog te verschijnen. De carrousels per reeks zijn weg.
- Herstel: twee verschillende boeken met hetzelfde ISBN of een hergebruikt Calibre-nummer worden niet meer samengevoegd. Bestaande foute koppelingen herstelt Leeskompas bij het bijwerken zelf, met eerst een back-up en een logregel per herstel. Controle: /api/v1/collectie/integriteit.
- Scanner: op Start staat een knop als er voorstellen wachten (van een scan of AI-hulp); op het scherm Scanner kies je per voorstel Toevoegen of Afwijzen. Heb je het boek al, dan vraagt Leeskompas eerst of het nog een exemplaar is.
- AI-assistenten zien standaard niet waar je boeken staan, je notities of wie iets van je geleend heeft. Wil je dat wel, zet dan de optie `mcp_prive` aan.
- Voor AI-assistenten (ChatGPT, Claude): een MCP-ingang om je collectie te lezen en een aparte ingang om boeken voor te stellen (scanner). Niets komt in je collectie zonder bevestiging, en je leesgegevens delen we niet. Staat uit tot je in de opties van de app een audience invult.
- Auteur: een onderdeel Collectie met wat Leeskompas van de auteur weet (gegevens met herkomst), een carrousel per reeks met wat je bezit en wat nog uitkomt, losse boeken, en verfilmingen met waar je ze kunt zien per land.
- Boek: een onderdeel Collectie met wat je van het boek hebt (fysiek, digitaal, audio, met de plek) en gegevens uit Auteur Radar met de herkomst erbij (bron, laatst gecontroleerd, zekerheid). Een badge staat er alleen bij twijfel, tegenstrijdige bronnen of verouderde gegevens.
- Auteurs: knop "Alles opnieuw ophalen" (onder de aantallen) laat alle auteurs weer aan de beurt komen, zonder iets te wissen; daarna haalt "Auteurs bijwerken" ze in porties op. In het log staat één regel dat dit gebeurde.
- Hele breedte: op een ultrabrede monitor (2560 of 3440 px) vult Leeskompas het hele venster, zonder lege randen; de rasters krijgen er kolommen bij en lopende tekst blijft goed leesbaar.
- Auteurs: een foto die Leeskompas zelf afwijst (bijvoorbeeld te klein) staat in het log als "Mislukt: Foto afgewezen: te klein" in plaats van "Gelukt"; Per auteur heeft de filters "Auteurs zonder foto" en "Auteurs zonder beschrijving".
- Auteur: een link naar een site buiten Leeskompas (Wikipedia, de website van de auteur) opent in een widget naast Auteur (op de telefoon eronder); de pagina laadt pas na een tik op "Toon hier". Lukt tonen niet, dan opent een nieuw tabblad of staat er een knop "Buiten Leeskompas openen". Links die buiten Leeskompas openen hebben een pijltje uit een vierkantje.
- Auteurs: op de achterkant van de kaart (knop rechtsboven) zie je per auteur of er gegevens zijn gevonden, en een log van de verzoeken per site met de foutmelding als iets mislukt.
- Auteurs: knop "Auteurs bijwerken" haalt in één keer meer auteurs op (foto, korte beschrijving); wordt een bron even te druk, dan gaat Leeskompas later vanzelf verder.
- Boek: tik op het omslag om de achterkant (gegevens) te zien; terug met Esc of een tik op de kaart.
- Auteurs: de gegevens van auteurs komen uit Wikipedia, Wikidata, Wikimedia Commons en Open Library, met bron erbij.
- Instellingen: nieuwe opties voor het ophalen van auteursinformatie (`bronnen_aan`, `foto_openlibrary`, `wikimedia_per_uur`, `openlibrary_per_uur`).

## Eerder

- Bibliotheek, boeken, auteurs, genres en thema's, nieuws en voorstellen uit je Calibre-bibliotheek.
