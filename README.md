# Drone Factory: Corporate Network Design

Projekt sieci dla fikcyjnej firmy produkującej drony, zbudowany w Cisco Packet Tracer: model collapsed core z dwoma rdzeniami L3, firewalle ASA, OSPF i dwóch operatorów internetu.

![Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?logo=cisco&logoColor=white)


## Spis treści

1. [O firmie i cel projektu](#o-firmie-i-cel-projektu)
2. [W skrócie](#w-skrócie)
3. [Topologia](#topologia)
4. [Budynek i okablowanie](#budynek-i-okablowanie)
5. [Urządzenia](#urządzenia)
6. [VLAN-y i adresacja](#vlan-y-i-adresacja)
7. [Tabela połączeń](#tabela-połączeń)
8. [Routing i dostęp do internetu](#routing-i-dostęp-do-internetu)
9. [Usługi serwerowe](#usługi-serwerowe)
10. [Bezpieczeństwo](#bezpieczeństwo)

---

## O firmie i cel projektu

Firma projektuje, produkuje i serwisuje drony inspekcyjne do kontroli linii energetycznych, farm wiatrowych i mostów. Pracuje w niej 68 osób w jednym dwupoziomowym budynku.

Celem projektu jest sieć, która:
- dzieli firmę na działy (osobny VLAN dla każdego),
- działa dalej po awarii jednego switcha rdzenia, firewalla, routera brzegowego albo łącza do internetu,
- daje każdemu działowi tylko taki dostęp, jakiego potrzebuje (ruch między działami domyślnie zablokowany, IT ma dostęp wszędzie),
- da się bezpiecznie zarządzać zdalnie (SSH, osobny VLAN do zarządzania).

| Dział | Osoby | VLAN |
|---|---|---|
| Zarząd | 3 | 10 EXECUTIVE |
| Księgowość i kadry | 4 | 20 ACCOUNTING |
| Sprzedaż, obsługa klienta, marketing | 10 | 30 SALES |
| R&D | 12 | 40 RND |
| Testy i kontrola jakości | 5 | 50 TESTING |
| IT | 3 | 60 IT |
| Produkcja i montaż | 20 | 70 PRODUCTION |
| Magazyn i logistyka | 5 | 80 WAREHOUSE |
| Serwis | 6 | 90 SERVICE |

## W skrócie

- **Rdzeń:** dwa switche L3 (Catalyst 3650) w modelu collapsed core, routing między VLAN-ami i HSRP.
- **Dostęp:** trzy switche 2960, każdy z trunkiem do obu rdzeni.
- **Brzeg:** dwie niezależne ścieżki do internetu: CORE, firewall ASA 5506-X, router EDGE, operator. Dwóch różnych operatorów.
- **Routing:** OSPF area 0 między CORE, ASA i EDGE, ruch do internetu dzielony na obie ścieżki (ECMP), PAT na routerach EDGE.
- **STP:** Rapid-PVST, root bridge CORE-01.
- **Usługi:** DHCP i DNS na Server1, HTTPS (portal firmowy), NTP i Syslog na Server2.
- **Bezpieczeństwo:** strefy na ASA, ACL według macierzy dostępu, SSH v2, native VLAN 997, nieużywane porty wyłączone.

## Topologia

![Topologia logiczna](docs/01-network_topology_1.png)

*Topologia logiczna: warstwa dostępu, dwa rdzenie L3, firewalle ASA, routery EDGE i dwóch operatorów.*

![VLAN-y na switchach dostępowych](docs/01-network_topology-vlans.png)

*VLAN-y na switchach dostępowych z adresacją i liczbą osób.*

![Legenda topologii](docs/01-network_topology-legend.png)

*Legenda: rodzaje łączy i oznaczenia.*

Każdy firewall ASA jest podłączony do obu CORE, więc awaria jednego CORE nie odcina żadnej ścieżki do internetu.

- **Dostęp (ACC):** trzy switche Catalyst 2960, każdy ma dwa trunki, po jednym do każdego CORE.
- **Rdzeń (CORE):** dwa switche Catalyst 3650. Robią routing między VLAN-ami i trzymają wspólną bramę HSRP dla każdego VLAN-u.
- **Firewalle (ASA):** dwa ASA 5506-X, po jednym na każdej ścieżce, między CORE a EDGE.
- **Brzeg (EDGE):** dwa routery ISR 4331, każdy do innego operatora. Robią PAT na swój adres publiczny.
- **ISP:** dwa routery udające operatorów, połączone ze sobą światłowodem (symulowany peering), a za nimi serwery udające internet.
- **Serwery:** Server1 i Server2 w VLAN 100, podłączone do CORE-01.

## Budynek i okablowanie

Budynek ma 50 x 30 m i dwa poziomy.
- **Piętro:** biura (Zarząd, Księgowość, Sprzedaż, R&D, Testy, IT) i serwerownia nad halą, przy pionie kablowym.
- **Parter:** hala produkcji, magazyn i serwis.

![Piętro](docs/02-physical-topology-first-floor.png)

*Piętro: biura, serwerownia, szafy ACC-OFFICE i ACC-RD.*

![Parter](docs/02-physical-topology-ground-floor.png)

*Parter: hala produkcji, magazyn, serwis i szafa ACC-HALL.*

![Połączenia szaf ACC](docs/02-physical-topology-acc-links.png)

*Połączenia szaf ACC z CORE-01 i CORE-02.*

![Pomieszczenia i VLAN-y](docs/02-physical-topology-rooms-vlans.png)

*Pomieszczenia, ich VLAN-y i podsieci.*

![Legenda planu budynku](docs/02-physical-topology-legend.png)

*Legenda planu budynku.*

Każdy switch dostępowy stoi we własnej zamykanej szafie wiszącej 19" przy swojej strefie. Szafa w hali jest szczelna i ma filtr, bo w produkcji jest pył. Wi-Fi dla pracowników to 13 access pointów: 3 w biurach przy ACC-OFFICE (Zarząd, Księgowość, Sprzedaż), 4 przy ACC-RD (IT, Testy, sala i kuchnia, R&D) i 6 przy ACC-HALL (cztery w hali, magazyn, serwis). Okablowanie pionowe idzie z serwerowni do szafy ACC-HALL na parterze, poziome z szaf do gniazd. Wszędzie jest skrętka, a najdłuższy kabel ma około 60 m, więc mieści się w limicie 100 m.

W serwerowni stoi główna szafa rack z CORE-01, CORE-02, firewallami ASA, routerami EDGE, serwerami, patch panelami i UPS-em.

![Widok szafy z przodu](docs/03-rack-elevation_1.png)

*Widok szafy z przodu (18U).*

![Kable w szafie](docs/03-rack-elevation-cables.png)

*Kable w szafie: skąd, dokąd i jaka sieć.*

![Legenda szafy](docs/03-rack-elevation-legend.png)

*Legenda: rodzaje kabli i oznaczenia.*

## Urządzenia

| Hostname | Model | Rola |
|---|---|---|
| CORE-01 | Catalyst 3650 | rdzeń L3, routing między VLAN-ami, HSRP active, root STP |
| CORE-02 | Catalyst 3650 | rdzeń L3, HSRP standby, zapasowy root STP |
| ACC-OFFICE | Catalyst 2960 | dostęp: Zarząd, Księgowość, Sprzedaż |
| ACC-RD | Catalyst 2960 | dostęp: R&D, Testy, IT |
| ACC-HALL | Catalyst 2960 | dostęp: Produkcja, Magazyn, Serwis |
| ASA-01 | ASA 5506-X | firewall na ścieżce 1 |
| ASA-02 | ASA 5506-X | firewall na ścieżce 2 |
| EDGE-01 | ISR 4331 + GLC-T | router brzegowy, PAT, łącze do ISP-01 |
| EDGE-02 | ISR 4331 + GLC-T | router brzegowy, PAT, łącze do ISP-02 |
| ISP-01, ISP-02 | ISR 4331 | symulacja dwóch operatorów |
| Internet-01, Internet-02 | serwer | symulacja internetu |
| Server1 | serwer | DHCP, DNS (10.0.100.11) |
| Server2 | serwer | HTTPS, NTP, Syslog (10.0.100.12) |

Wszystkie switche i routery mają ten sam standard konfiguracji: hostname, domena `dronefactory.local`, lokalne konto `netadmin`, `enable secret`, SSH v2 i NTP.

## VLAN-y i adresacja

Każdy VLAN ma swoją sieć według wzoru **10.0.&lt;numer VLAN&gt;.0/24**, więc z adresu od razu widać, do którego działu należy urządzenie.

W każdym VLAN-ie:
- **.1** brama domyślna (wirtualny adres HSRP)
- **.2** CORE-01, **.3** CORE-02
- **.4-.10** sprzęt sieciowy
- **.11-.254** komputery (z DHCP)

| VLAN | Nazwa | Sieć | Uwagi |
|---|---|---|---|
| 10 | EXECUTIVE | 10.0.10.0/24 | |
| 20 | ACCOUNTING | 10.0.20.0/24 | |
| 30 | SALES | 10.0.30.0/24 | |
| 40 | RND | 10.0.40.0/24 | |
| 50 | TESTING | 10.0.50.0/24 | internet tylko HTTPS i DNS |
| 60 | IT | 10.0.60.0/24 | |
| 70 | PRODUCTION | 10.0.70.0/24 | internet tylko HTTPS i DNS |
| 80 | WAREHOUSE | 10.0.80.0/24 | |
| 90 | SERVICE | 10.0.90.0/24 | |
| 99 | MGMT | 10.0.99.0/24 | ACC-OFFICE .4, ACC-RD .5, ACC-HALL .6 |
| 100 | SERVERS | 10.0.100.0/24 | Server1 .11, Server2 .12 |
| 110 | WIFI-STAFF | 10.0.110.0/24 | Wi-Fi dla pracowników |
| 120 | WIFI-GUEST | - | zarezerwowany na przyszłość |
| 997 | NATIVE | - | native VLAN na trunkach, bez hostów |
| 999 | UNUSED | - | nieużywane porty (wyłączone) |

VLAN 1 nie jest używany.

**Pozostałe sieci**

| Sieć | Do czego |
|---|---|
| 10.1.0.0/28 (cztery /30) | łącza CORE-ASA |
| 10.1.0.16/30 | ASA-01 - EDGE-01 |
| 10.1.0.20/30 | ASA-02 - EDGE-02 |
| 203.0.113.0/30 | EDGE-01 - ISP-01 |
| 198.51.100.0/30 | EDGE-02 - ISP-02 |
| 192.0.2.0/30 | ISP-01 - ISP-02 (peering) |
| 192.0.2.4/30 | ISP-01 - Internet-01 |
| 192.0.2.8/30 | ISP-02 - Internet-02 |

Adresy publiczne pochodzą z zakresów zarezerwowanych do dokumentacji (RFC 5737), więc nie kolidują z prawdziwym internetem.

## Tabela połączeń

Wszystkie łącza /30 mają maskę 255.255.255.252.

**ACC do CORE (trunki)**

| Urządzenie A | Port A | Urządzenie B | Port B | Dozwolone VLAN-y |
|---|---|---|---|---|
| CORE-01 | Gi1/0/1 | ACC-OFFICE | Gi0/1 | 10, 20, 30, 99, 110, 997 |
| CORE-01 | Gi1/0/2 | ACC-RD | Gi0/1 | 40, 50, 60, 99, 110, 997 |
| CORE-01 | Gi1/0/3 | ACC-HALL | Gi0/1 | 70, 80, 90, 99, 110, 997 |
| CORE-02 | Gi1/0/1 | ACC-OFFICE | Gi0/2 | 10, 20, 30, 99, 110, 997 |
| CORE-02 | Gi1/0/2 | ACC-RD | Gi0/2 | 40, 50, 60, 99, 110, 997 |
| CORE-02 | Gi1/0/3 | ACC-HALL | Gi0/2 | 70, 80, 90, 99, 110, 997 |

**CORE do CORE i serwery**

| Urządzenie A | Port A | Urządzenie B | Port B | Typ / adres |
|---|---|---|---|---|
| CORE-01 | Gi1/0/7 | CORE-02 | Gi1/0/5 | trunk, wszystkie używane VLAN-y |
| CORE-01 | Gi1/0/5 | Server1 | - | access VLAN 100, 10.0.100.11/24 |
| CORE-01 | Gi1/0/6 | Server2 | - | access VLAN 100, 10.0.100.12/24 |

**CORE do ASA (porty routowane)**

Interfejsy ASA w stronę CORE mają nazwy `core1` i `core2` (security-level 100).

| Urządzenie A | Port A | Adres A | Urządzenie B | Port B | Adres B | Sieć |
|---|---|---|---|---|---|---|
| CORE-01 | Gi1/0/4 | 10.1.0.1 | ASA-01 | Gi1/2 (core1) | 10.1.0.2 | 10.1.0.0/30 |
| CORE-02 | Gi1/0/4 | 10.1.0.5 | ASA-01 | Gi1/3 (core2) | 10.1.0.6 | 10.1.0.4/30 |
| CORE-01 | Gi1/0/8 | 10.1.0.9 | ASA-02 | Gi1/2 (core1) | 10.1.0.10 | 10.1.0.8/30 |
| CORE-02 | Gi1/0/8 | 10.1.0.13 | ASA-02 | Gi1/3 (core2) | 10.1.0.14 | 10.1.0.12/30 |

**ASA do EDGE**

Interfejs ASA w stronę EDGE ma nazwę `outside` (security-level 0).

| Urządzenie A | Port A | Adres A | Urządzenie B | Port B | Adres B | Sieć |
|---|---|---|---|---|---|---|
| ASA-01 | Gi1/1 (outside) | 10.1.0.18 | EDGE-01 | Gi0/0/0 | 10.1.0.17 | 10.1.0.16/30 |
| ASA-02 | Gi1/1 (outside) | 10.1.0.22 | EDGE-02 | Gi0/0/0 | 10.1.0.21 | 10.1.0.20/30 |

**EDGE do ISP i dalej**

| Urządzenie A | Port A | Adres A | Urządzenie B | Port B | Adres B | Sieć |
|---|---|---|---|---|---|---|
| ISP-01 | Gi0/0/0 | 203.0.113.1 | EDGE-01 | Gi0/0/2 | 203.0.113.2 | 203.0.113.0/30 |
| ISP-02 | Gi0/0/0 | 198.51.100.1 | EDGE-02 | Gi0/0/1 | 198.51.100.2 | 198.51.100.0/30 |
| ISP-01 | Gi0/0/2 | 192.0.2.1 | ISP-02 | Gi0/0/2 | 192.0.2.2 | 192.0.2.0/30, światłowód SM (GLC-LH-SMD) |
| ISP-01 | Gi0/0/1 | 192.0.2.5 | Internet-01 | Fa0 | 192.0.2.6 | 192.0.2.4/30 |
| ISP-02 | Gi0/0/1 | 192.0.2.9 | Internet-02 | Fa0 | 192.0.2.10 | 192.0.2.8/30 |

<details>
<summary><b>Plan portów na switchach dostępowych</b></summary>

W Packet Tracerze jest po jednym access poincie na switch (na pierwszym porcie AP), pozostałe porty AP są przygotowane pod docelowe 13 sztuk.


**ACC-OFFICE** (zarządzanie 10.0.99.4)

| Porty | Do czego | VLAN |
|---|---|---|
| Fa0/1-3 | Zarząd | 10 EXECUTIVE |
| Fa0/4-7 | Księgowość | 20 ACCOUNTING |
| Fa0/8-17 | Sprzedaż | 30 SALES |
| Fa0/18-20 | access pointy (3) | 110 WIFI-STAFF |
| Fa0/21-24 | nieużywane | 999, shutdown |
| Gi0/1-2 | trunki do CORE-01 i CORE-02 | |

**ACC-RD** (zarządzanie 10.0.99.5)

| Porty | Do czego | VLAN |
|---|---|---|
| Fa0/1-12 | R&D | 40 RND |
| Fa0/13-17 | Testy | 50 TESTING |
| Fa0/18-20 | IT | 60 IT |
| Fa0/21-24 | access pointy (4) | 110 WIFI-STAFF |
| Gi0/1-2 | trunki do CORE-01 i CORE-02 | |

**ACC-HALL** (zarządzanie 10.0.99.6)

| Porty | Do czego | VLAN |
|---|---|---|
| Fa0/1-9 | Produkcja | 70 PRODUCTION |
| Fa0/10-12 | Magazyn | 80 WAREHOUSE |
| Fa0/13-16 | Serwis | 90 SERVICE |
| Fa0/17-22 | access pointy (6) | 110 WIFI-STAFF |
| Fa0/23-24 | nieużywane | 999, shutdown |
| Gi0/1-2 | trunki do CORE-01 i CORE-02 | |

</details>

## Routing i dostęp do internetu

**Wewnątrz sieci.** Każdy CORE ma SVI w każdym VLAN-ie i robi routing między nimi (`ip routing`). Bramą dla komputerów jest wirtualny adres HSRP `.1`. Numer grupy HSRP jest taki sam jak numer VLAN-u. CORE-01 ma priorytet 110 i jest active, CORE-02 jest standby. Oba mają `preempt`, więc po powrocie CORE-01 sam odbiera rolę active.

**STP.** Na wszystkich pięciu switchach działa Rapid-PVST. Root bridge dla wszystkich VLAN-ów to CORE-01 (priorytet 4096), a CORE-02 jest zapasowym rootem (8192). Dzięki temu root STP i active HSRP to to samo urządzenie, więc ruch nie robi niepotrzebnych objazdów.

**OSPF.** CORE-01, CORE-02, ASA-01, ASA-02, EDGE-01 i EDGE-02 są w OSPF area 0. Każde urządzenie ma ręcznie ustawiony router-id:

| Urządzenie | Router-id |
|---|---|
| CORE-01 | 1.1.1.1 |
| CORE-02 | 2.2.2.2 |
| EDGE-01 | 3.3.3.3 |
| EDGE-02 | 4.4.4.4 |
| ASA-01 | 5.5.5.5 |
| ASA-02 | 6.6.6.6 |

Oba EDGE mają trasę domyślną do swojego operatora i ogłaszają ją w OSPF (`default-information originate`). Obie trasy mają ten sam koszt, więc CORE widzi dwie równorzędne drogi do internetu i dzieli między nie ruch (ECMP). Gdy jedna ścieżka padnie, OSPF sam ją usuwa i cały ruch idzie drugą.

**NAT.** Każdy EDGE robi PAT na swój adres publiczny (`ip nat inside` w stronę ASA, `ip nat outside` w stronę ISP). Routery EDGE nie są ze sobą połączone. To świadoma decyzja: ASA pamięta stan połączenia, a PAT tłumaczy adresy na jednym konkretnym routerze, więc odpowiedź musi wrócić tą samą drogą, którą wyszło zapytanie. Dwie niezależne ścieżki to gwarantują.

**Operatorzy.** ISP-01 i ISP-02 są połączone światłowodem jednomodowym i mają trasy statyczne do swoich sieci. To prosta symulacja tego, że w prawdziwym internecie operatorzy wymieniają się ruchem, więc z każdego łącza da się dojść do obu serwerów "internetowych".

## Usługi serwerowe

| Serwer | Adres | Usługi |
|---|---|---|
| Server1 | 10.0.100.11 | DHCP, DNS |
| Server2 | 10.0.100.12 | HTTPS, NTP, Syslog |

- **DHCP:** 10 pul (po jednej na VLAN z komputerami, nazwy takie jak VLAN-y), adresy od `.11`, brama `.1`, DNS 10.0.100.11. Na SVI obu CORE jest `ip helper-address 10.0.100.11`, więc zapytania z każdego VLAN-u trafiają do serwera.
- **DNS:** domena `dronefactory.local`, wpisy m.in. `server1`, `server2`, `portal`.
- **HTTPS:** portal firmowy na Server2. Stąd Produkcja pobiera też firmware (strona do pobrania). Nie ma HTTP ani FTP, tylko szyfrowane HTTPS.
- **NTP:** Server2 jest źródłem czasu dla switchy, routerów i firewalli. Wspólny czas jest potrzebny, żeby logi z różnych urządzeń dało się ze sobą porównać.
- **Syslog:** urządzenia sieciowe wysyłają logi na Server2 (`logging host`).

## Bezpieczeństwo

**Firewalle ASA.** Interfejs w stronę EDGE (`outside`) ma security-level 0, interfejsy w stronę CORE (`core1`, `core2`) mają 100. Ruch z wewnątrz na zewnątrz jest przepuszczany, a odpowiedzi wracają dzięki inspekcji stanowej. Ruch z zewnątrz, który nie jest odpowiedzią, jest blokowany. Dodatkowe reguły:
- Produkcja (VLAN 70) i Testy (VLAN 50) mogą wyjść do internetu tylko na HTTPS (TCP 443) i DNS (53).
- Routery EDGE są po stronie `outside`, więc mają osobny wyjątek do Server2 na UDP 123 (NTP) i UDP 514 (Syslog).
- Logowanie na ASA przez SSH tylko z VLAN-u IT, ustawione hasło enable.

**ACL między działami** (na SVI na obu CORE), według macierzy dostępu:
- ruch między działami jest domyślnie zablokowany,
- każdy dział ma dostęp do serwerów w VLAN 100 (DHCP, DNS, portal),
- IT (VLAN 60) ma dostęp wszędzie,
- Serwis nie ma dostępu do R&D,
- Wi-Fi pracowników (VLAN 110) nie ma dostępu do zarządzania (VLAN 99), Produkcji i R&D,
- do sprzętu sieciowego (SSH) można się zalogować tylko z VLAN-u IT (`access-class` na liniach VTY).



**Switche.**
- SSH v2 z lokalnym kontem, bez Telnetu.
- Osobny VLAN 99 do zarządzania.
- Native VLAN 997 na trunkach, a na trunkach tylko potrzebne VLAN-y.
- Nieużywane porty w VLAN 999 i wyłączone (na CORE także porty Gi1/1/1-4).
- PortFast i BPDU Guard na portach do komputerów.
- Port-security na portach dostępowych.
- CDP wyłączony na portach do użytkowników i w stronę operatorów.

---
