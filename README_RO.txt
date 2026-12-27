KYRIE INFINITY — EMERGENCY BACKUP 1.0

CE ESTE
O aplicație web statică pentru păstrarea locală a conversațiilor, textelor și documentelor importante. Nu este o copie a modelului ChatGPT și nu include greutăți, cod sau infrastructură OpenAI.

CUM O FOLOSEȘTI
1. Deschide index.html într-un browser pentru utilizare de bază.
2. Pentru instalare PWA și funcționare offline completă, publică folderul pe un hosting HTTPS (de exemplu GitHub Pages).
3. Adaugă informații manual sau importă TXT, MD, JSON, CSV.
4. Pentru conversațiile ChatGPT: solicită exportul datelor din setările ChatGPT, descarcă arhiva, extrage conversations.json și importă-l în aplicație.
5. Apasă „Descarcă backup complet” și păstrează fișierul JSON în două locuri sigure.
6. Pe alt dispozitiv, deschide aplicația și folosește „Restaurează backup”.

LIMITĂRI IMPORTANTE
- Datele din aplicație sunt păstrate în stocarea locală a browserului. Dacă ștergi datele browserului sau pierzi dispozitivul, poți pierde arhiva locală. Exportă regulat.
- Importul conversațiilor păstrează mesajele text. Nu garantează importul atașamentelor, imaginilor, audio sau tuturor formatelor speciale.
- Nu încărca informații secrete sau sensibile pe un hosting public.
- Aplicația nu generează răspunsuri AI fără conectarea separată la un model AI.
- Pentru un backup real, păstrează copii independente: computer, stick USB sau spațiu privat securizat.

PUBLICARE GITHUB PAGES
Încarcă fișierele din ZIP în rădăcina unui repository GitHub. În Settings > Pages selectează Deploy from a branch, branch main și folder /(root). După publicare, deschide URL-ul HTTPS și instalează aplicația din meniul browserului dacă opțiunea este disponibilă.
