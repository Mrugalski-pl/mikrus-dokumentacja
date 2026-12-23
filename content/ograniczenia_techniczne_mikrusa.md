# Ograniczenia techniczne Mikrusa

Mikrus to tani VPS do nauki, testów i hostowania własnych projektów. Niska cena bierze się z konkretnych decyzji infrastrukturalnych: kontenery LXC, współdzielony kernel i [IPv6-mostly](../o_co_chodzi_z_ipv6). Poniżej opis, jak to działa w praktyce i z jakich narzędzi korzystać w typowych sytuacjach 👇

## Kontener LXC ze współdzielonym kernelem

Mikrusy to **kontenery LXC**. Dostajesz pełny dostęp root, instalujesz pakiety i konfigurujesz system tak, jak na zwykłym Linuksie. Kernel jest wspólny dla wszystkich kontenerów na danej maszynie, więc wersję jądra ustala infrastruktura Mikrusa. Własnych modułów jądra też się tu nie ładuje.

System wybierasz spośród [dostępnych dystrybucji Linuxa](../dystrybucje_linuxa). Na co dzień wygląda to znajomo: SSH, systemd, cron, a od Mikrusa 2.1 także Docker i Twoje aplikacje.

## Sieć: IPv6 i współdzielone IPv4

Mikrus działa w trybie **IPv6-mostly**. Każdy VPS ma własny adres IPv6, a publiczny adres IPv4 jest współdzielony z innymi maszynami na tym samym serwerze głównym. Dzięki temu da się utrzymać niską cenę. Jak to wszystko działa i czemu tak jest, opisuje artykuł [O co chodzi z IPv6?](../o_co_chodzi_z_ipv6).

Na IPv4 dostajesz konkretne, wyliczane porty. Domyślnie są to `10000+ID` (SSH), `20000+ID` i `30000+ID`. Dodatkowe porty TCP wyklikasz w panelu. Szczegóły: [Udostępnione porty](../udostepnione_porty).

Kilka praktycznych zasad:

- standardowe porty usług, np. 22, 25, 53, 80, 443 czy 587, zostają po stronie serwera głównego. SSH do Twojego VPS-a idzie na port `10000+ID`
- dodatkowe porty z panelu obsługują TCP. UDP masz na portach `20000+ID` i `30000+ID`
- usługa, która musi wisieć na sztywno ustalonym porcie, wystawiana jest przez mechanizmy Mikrusa albo usługi współdzielone
- na IPv6 oraz wewnątrz serwera używasz dowolnych portów. Limit dotyczy publicznego IPv4

### Poczta i DNS

Poczta przychodząca z internetu trafia na port 25, a publiczny DNS na port 53. Na współdzielonym IPv4 te porty obsługuje infrastruktura, więc pocztę i DNS stawia się obok VPS-a:

- skrzynki we własnej domenie: [Outsider](../outsider) (od Mikrusa 2.1)
- powiadomienia do siebie: [Pusher](../pusher)
- DNS domeny: u rejestratora albo w Cloudflare

### Strony WWW i certyfikaty

Stronę wygodniej wystawić pod zwykłą domeną, bez dopisywania numeru portu. Do tego służą:

- [darmowe subdomeny Mikrusa](../darmowa_subdomena_dla_vps)
- [Cloudflare](../podpiecie_domeny_przez_cloudflare) przy własnej domenie (tunel IPv4 → IPv6)
- [tunel Cloudflare](../podpiecie_domeny_przez_tunel_cloudflare)
- opcjonalnie [Cytrus](../cytrus)

Aplikacja wystawiana w ten sposób słucha na **IPv6**. HTTPS biorą na siebie subdomeny Mikrusa albo Cloudflare, więc Let's Encrypt na porcie 80 po IPv4 zostaje poza ścieżką.

Część osób w Polsce nadal korzysta z sieci bez IPv6. Przy własnej domenie tunel IPv4 → IPv6 sprawia, że strona otwiera się także u nich. Więcej: [O co chodzi z IPv6?](../o_co_chodzi_z_ipv6).

Adres w stylu `http://srv20.mikr.us:20123/` też zadziała, jeśli wolisz wystawić aplikację bezpośrednio na swoim porcie IPv4.

## Dysk i pamięć

Dysk VPS-a jest gotowy do użycia od razu po starcie: instalujesz system, pakiety i aplikacje w ramach quoty swojego planu. Układ partycji i urządzenia blokowe zostają po stronie hosta.

Pamięć RAM pochodzi z planu. Gdy na chwilę jej brakuje, pomaga [Amfetamina](../amfetamina) (dodatkowe 512 MB na 30 minut). Bazę danych możesz też przenieść na [współdzieloną instancję](../wspoldzielone_bazy_danych), żeby oszczędzić RAM VPS-a. Przy stałym niedoborze zostaje upgrade planu.

Dodatkowe miejsce na pliki daje [Storage](../storage). To dysk sieciowy: dobrze sprawdza się przy archiwach, zdjęciach i kopiach, a aplikacje, bazy i Docker zostają na dysku systemowym.

## Montowanie zasobów i urządzenia TUN/FUSE

Zasoby NFS montuje się przez [FUSE](https://github.com/sahlberg/fuse-nfs).

Urządzenia **TUN/TAP/FUSE** włączasz w panelu: **[TUN/TAP/FUSE](https://mikr.us/panel/?a=tuntap)**. Po włączeniu serwer się restartuje. Przydaje się to m.in. do:

- własnego [Wireguarda](../wireguard) w wersji `wireguard-go`
- montowania NextClouda przez WebDAV
- innych narzędzi korzystających z FUSE albo TUN

## Zasoby współdzielone

Na jednym serwerze głównym stoi wiele Mikrusów, więc zasoby są dzielone rozsądnie:

- **CPU** przydzielane jest dynamicznie. Przy krótkich skokach obciążenia bywa go nawet więcej, niż sugerowałaby nazwa planu. Przy długim, maksymalnym obciążeniu automat chroniący platformę przycina limit, a po spadku obciążenia wraca do normy. Mikrus jest środowiskiem do aplikacji, nauki i hostingu, a przy zadaniach typu obliczenia rozproszone lepiej sprawdzi się maszyna z gwarantowanym CPU
- **łącze** jest współdzielone między użytkownikami danego serwera dedykowanego
- **Docker i Podman** startują od Mikrusa 2.1. Plan 1.0 ma 384 MB RAM i jest przewidziany do nauki Linuxa oraz drobnych projektów
- **Kubernetes** (k3s, k0s) ma sens od Mikrusa 3.5 wzwyż
- lokalne modele LLM potrzebują GPU i dużej ilości RAM-u. Na Mikrusie wygodniej korzystać z modeli w chmurze

Backup danych z Twojego kontenera zostaje po Twojej stronie. Na drobne kopie jest [Strych](../strych_backupy).

## Regulamin

Część zastosowań jest opisana w [regulaminie](https://mikr.us/regulamin/): serwery gier, TeamSpeak, boty muzyczne, streaming, mining, Tor, P2P do wymiany plików oraz skanowanie portów. Szczegóły są też w [FAQ](../faq_najczesciej_zadawane_pytania).

[Powrót do strony głównej](/)
