# Frågekampen

Livefrågesport i mobilen. Alla svarar 1, X eller 2 på varsin enhet och quizledaren styr takten.

- Spelet: https://hhofling.github.io/quiz/
- Quizledare: samma adress med `#admin`
- Storbild: `?id=TÄVLINGSID&tv=1`

## Så spelar man
1. Ledaren öppnar `#admin`, hittar på ett tävlings-id och trycker Öppna tävlingen.
2. Deltagarna skannar QR-koden, eller skriver id och namn.
3. Ledaren släpper frågorna. Rätt svar ger 500 poäng plus upp till 500 för snabbhet.
4. Topplistan föreslås efter fråga 4 och 8. Sist kommer prispallen.

## Så är det byggt
- `index.html`: hela spelet (en äldre kopia finns som `fragekampen.html` i hhofling/games).
- `fragekampen-quiz.js`: de färdiga quizen, krypterade. Nyckeln står i sidan, så det hindrar bara att facit syns i klartext.
- `fragekampen-bilder.js`: introbilder som SVG, en per quiz-id. `standard` används för egna quiz.
- `fragekampen-qr.js`: QR-kod (qrcode-generator, MIT).
- `verktyg/fragekampen-kryptera.mjs`: gör quiz-filen av en JSON-fil: `node verktyg/fragekampen-kryptera.mjs quiz.json lussekatt-1224`

Ledarens enhet är domare: den har frågorna, tar emot svaren och räknar poängen. Meddelandena går via Supabase Realtime (Broadcast) och inget sparas i databasen. Pågående tävling och egna quiz sparas i ledarens webbläsare. Ljud och musik skapas direkt i webbläsaren, bara hos ledaren.
