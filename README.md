# bat-signal

Animowany Bat-Signal w ASCII i klockach. Rój nietoperzy leci przez burzową noc, zlatuje się i układa logo jako mozaika, a potem się rozpada. Jeden plik HTML, zero zależności.

**Demo:** https://nonahex-4.github.io/bat-signal/

![demo](demo.gif)

## Jak działa

- **Roj:** do 650 cząsteczek porusza się po polu przepływu zbudowanym z sum sinusów.
- **Składanie:** każda cząsteczka dostaje punkt z maski logo i leci do niego (model sprężyna-tłumik), z losowym opóźnieniem startu.
- **Maska:** logo to wielokąt rysowany na ukrytym canvasie o rozdzielczości siatki znaków. Piksele maski stają się komórkami mozaiki.
- **Mozaika:** komórki pojawiają się stopniowo, w losowej kolejności. Każda to płytka 1x2 z dwiema wypustkami.
- **Tło:** chmury z sum sinusów, snop światła, deszcz i piorun, wszystko jako znaki.
- **Style:** klocki lub czyste ASCII (logo jako negatyw w żółtym owalu).

## Uruchomienie

Otwórz `index.html` w przeglądarce.

## Informacja prawna

To niekomercyjny, darmowy projekt hobbystyczny, stworzony dla zabawy i nauki. Nie jest powiązany z The LEGO Group, DC Comics ani Warner Bros. Discovery, nie jest przez nie sponsorowany, autoryzowany ani popierany.

LEGO® jest znakiem towarowym The LEGO Group. Batman, Bat-Signal, logo nietoperza i powiązane nazwy oraz postacie są znakami towarowymi lub własnością DC Comics / Warner Bros. Discovery. Wszelkie prawa do nich należą do ich właścicieli, a nazwy są użyte wyłącznie informacyjnie, żeby wskazać inspirację projektu.

Repozytorium nie zawiera żadnych materiałów z gier, zestawów ani produktów tych firm (grafik, ikon, modeli, dźwięków). Logo jest własnym, uproszczonym rysunkiem wykonanym kodem.

Jeśli jesteś właścicielem praw i uważasz, że ten projekt narusza Twoje prawa, otwórz Issue w tym repozytorium albo skorzystaj z procedury zgłoszeń GitHub. Treść zostanie niezwłocznie zmieniona lub usunięta.

Projekt jest udostępniany w stanie, w jakim jest, bez żadnych gwarancji.

### Legal notice

This is a free, non-commercial hobby project made for fun and learning. It is not affiliated with, sponsored, authorized or endorsed by The LEGO Group, DC Comics or Warner Bros. Discovery. LEGO® is a trademark of The LEGO Group. Batman, the Bat-Signal and related names, characters and logos are trademarks of and/or owned by DC Comics / Warner Bros. Discovery; all rights belong to their respective owners and are referenced for identification only. The repository contains no assets from any games, sets or products of these companies, and the logo is an original simplified drawing generated in code. If you are a rights holder and believe this project infringes your rights, please open an issue and the content will be promptly changed or removed. Provided "as is", without warranty of any kind.
