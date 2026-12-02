## kons 1

### Mięso
* Ilość informacji, I(x)
* jeśli coś jest pewne, ile informacji? - zero
* informacja vs wiadomość
* dobór próbkowania (jakie pasmo?) (f_p > 2f_max)
  * okresowy? - szereg Fouriera i bierzemy z najwyższej otrzymanej
  * nieokresowy? - transformata Fouriera

* przepływność vs przepustowość
* jak kodować (próbkowanie, ile bitów na próbkę, przepustowość)
  * ile kb/s w VoIP? - 64kb/s
* kodowanie nadmiarowe - kod parzystości, kod CRC
* kod Reeda-Solomona
* minimalna odległość Hamminga

* jednostka mocy sygnału - nie decybel, wat :p
* decybel to jednostka tłumienia:
  * 3dB - tłumienie 2 razy ( 10log_10(2) )
  * 20dB - tłumienie 100 razy (logarytm)
* dBm - bezgwlędny poziom mocy
* CAT vs światłowód - jakie tłumenie na kilometr?
* jak wyskość/horyzont wpływa na tłumienie/zasięg? (przykład fal ultrakrótkich
  w samolotach)
* montaż kabli: dlaczego elektryka górą, media dołem? (pole magnetyczne nie działa
  pod kątem 90 stopni)
* dyspersja w kablach miedzianych i światłowodowych (modowa)
* dlaczego kable się skręca? tłumenie zakłóceń i łatwiej je zgiąć
* co jeszcze ma wpływ na zakłócenia w światłowodzie? zanieczyszczenia materiału

### Ciekawostki
* płytki metalizowanej glazury - klatka faradaya



## kons 2

* podział sieci:
* lokalne, dostępowe, transportowe
  * transportowe - głównie opt
  * dostępowe - radiowy, miedź (xDSL, "cyforwa linia miedziana"?)
* dlaczego w samolotach ultrakrótkie częstotliwości?
* UKE
* zniekształcenie != zakłócenie
* klienty :D
* FDM, TDM
* odwzorowanie, mapowanie
  * transportowe - głównie opt
  * dostępowe - jeśli użytkownik nie korzysta, nie przydziela się pasma
  * fazowanie, sychnronizacja ramek, wzór fazowania (potrzebne dwie, nawet 3 ramki)
  * CRC-n - kod nadmiarowy, wykrywanie błędów
  * BIP-n
* błędy w różnych warstwach (lokalne, dostępowe, transportowe - "co bym w liście nie napisał, poczta dostarczy")
* scrambling, descrambling
* przeplot! jedno zakłócenie kilka ramek?
* kodowanie liniowe?

* QAM - DMT, OFDM

## Synchronizacja
* datatemie, częstotliwość taktowania, faza, ramka (kiedy się zaczyna)
  * synchronizujemy do taktowania, nie "czasu" (?)
* s = [względna odchyłka częstotliwości] = maxT* |f(t)-f_nom|/f_nom
* rezonatory rubidowe vs cezowe, kwarcowe
* wpływ wilgotności, temperatury?
* jedna długość fali do synchronizacji w przesyłaniu długodystansowym (konfiguracja, etc.)?
  * przerabiana na sygnał elektryczny, nie opt. ?
