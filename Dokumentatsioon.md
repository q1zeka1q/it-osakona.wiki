# Mida programm teeb?

## Programm küsib kasutajalt infot, et koostada privaatsuspoliitika. Sisestatakse järgmised andmed:

- Ettevõtte nimi.
- Email (programm kontrollib, et email sisaldab sümbolit "@").
- Milliseid andmeid kogutakse.
- Kuidas andmeid kasutatakse.
- Kui kaua andmeid salvestatakse.
- Kas veebilehel kasutatakse küpsiseid (cookies).

#Kuidas programm töötab?

## Andmete kogumine:

- Kasutaja sisestab nõutud andmed.
- Programm kontrollib, et email sisaldab sümbolit "@".

## Failide loomine:

- JSON-fail: Luuakse fail privacy_template.json, kuhu salvestatakse sisestatud info struktureeritud kujul.
- HTML-leht: Koostatakse HTML-leht (privacy_template.html), kus andmed asendatakse etteantud mallis, et kuvada privaatsuspoliitikat.

## Teadete kuvamine:

- Pärast andmete edukat salvestamist ja HTML-faili genereerimist kuvatakse vastavad teated.

## Kes võiks seda kasutada?

- See programm on kasulik väikestele ettevõtetele või arendajatele, kes soovivad kiiresti luua privaatsuspoliitika lehe, mis sisaldab põhiteavet.