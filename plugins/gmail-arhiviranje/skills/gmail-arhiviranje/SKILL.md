---
name: "gmail-arhiviranje"
description: "Gmail (kristijan.vogrincic@gmail.com): ko arhiviraš mail ali urejava inbox ('arhiviraj', 'pospravi', 'zero inbox'), nit vedno označi s Finished ali ustrezno podoznako in jo odstrani iz INBOX."
---

# Arhiviranje v Gmailu = Finished

V Kristijanovem Gmailu "arhiviraj" NIKOLI ne pomeni samo odstranitve iz inboxa. Arhivirana nit mora vedno dobiti oznako **Finished** (ali njeno podoznako).

## Postopek za vsako nit

1. Izberi oznako:
   - Če obstaja ustrezna podoznaka `Finished/<tema>` (npr. Finished/Apple za Apple račune/naročnine, Finished/DailyStoic za Daily Stoic, Finished/Finance, Finished/Avto, Finished/Prenova2025-2026, Finished/Oce-Dediscina ...), uporabi njo.
   - Če uporabnik reče, naj se odpre nova podoznaka, jo ustvari kot `Finished/<Ime>` (create_label) in uporabi.
   - Sicer uporabi kar `Finished`.
2. `label_thread` z izbrano oznako.
3. `unlabel_thread` z `INBOX`.

ID-je oznak dobiš z `list_labels` (izpis je velik — shrani ga in filtriraj z jq po `name` ~ `^Finished`; ID je v polju `labelId`).

## Pravila

- Nikoli ne briši (trash) brez izrecne zahteve — arhiv = Finished.
- Niti, ki še čakajo na odgovor ali akcijo, pusti v INBOX.
- Pri pregledu inboxa "po vrsti" za vsak mail na kratko povzemi vsebino in predlagaj akcijo (arhiv v Finished/podoznako, odgovor, pustiti), nato izvedi po potrditvi.