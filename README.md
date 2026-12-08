# TODO – dokumentacja pracy

---

## Co zrobiłem sam

- cały **HTML** (struktura strony, header, h1, main, section, form)
- pola formularza: **radio** (płeć), **number** (wiek), **checkbox** (zgoda), **select** (kolor)
- **label**, **id**, przycisk **Zapisz** z **onclick**
- sekcja wyników **#wyniki** ze **span**
- **footer** z podpisem
- podstawowy **CSS** (kolory, układ, ukryta ramka)

---

## Co zrobiłem z pomocą AI

### JavaScript – start (to ogarnąłem / przepisywałem)

- zmienne-liczniki na początku skryptu:

let liczbaK = 0;
let liczbaM = 0;
let sumaWieku = 0;
let ileOsob = 0;
let iloscZgod = 0;
let czerwony = 0;
let zielony = 0;
let niebieski = 0;

- początek funkcji **zmienKolor()** (odczyt koloru i ramki):

function zmienKolor() {
    let kolor = document.getElementById("kolor").value;
    let ramka = document.getElementById("wyniki");

---

### JavaScript – reszta (z pomocą AI)

- dokończenie **zmienKolor()** (**if** + **style.backgroundColor** tylko na **#wyniki**)
- funkcja **zapisz()**: odczyt pól, zwiększanie liczników, średni wiek, **innerHTML**
- pokazanie ramki: **ramka.style.display = "block"**
- **CSS**: **display: none** na **#wyniki**, styl **footer**

---

## Pliki

- **HTML** – strona główna z formularzem
- **styl.css** – wygląd + footer
- **JS** w skrypcie na końcu body

---

## Do dopracowania (opcjonalnie)

- walidacja: czy wybrano płeć / wiek przed zapisem
- reset pól po **Zapisz**
- jaśniejsze kolory tła ramki (np. lightcoral zamiast red), żeby tekst był czytelny
