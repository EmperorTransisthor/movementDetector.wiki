# RPi + LoRa
Witam serdecznie gorąco, to jest strona główna projektu RPi + LoRa.

# Cel projektu
Celem projektu było stworzenie systemu wykrywania ruchu/monitoringu na dużym terenie (np. pola lub fabryki). Urządzenia wyposażone w kamery miały wykrywać ruch, robić zdjęcie i wysyłać informację do urządzenia głównego poprzez komunikację LoRa.

# Aktualny stan projektu

Udało się:
- uruchomić RPi,
- skomunikować je ze sobą używając programów napisanych w C,
- uruchomić przykładowe skrypty z biblioteki pyLoRa w Pythonie (jednakże wiadomości się nie przesyłają),
- zaktualizować system w RPi do Raspbian Bullseye (raspistill i raspivid zastąpione przez libcamera)

Nie udało się:
- stworzyć systemu wykrywania ruchu (z powodu próby naprawienia komunikacji),
- przesyłać wiadomości z użyciem biblioteki pyLoRa


# Uruchomienie RPi
### Hostname
`pi-iot.local`
### Dane logowania
Username: `pi-iot`

Password: `raspberry`