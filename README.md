# 🛡️ Cyber Security Lab

Praktické slovenské laboratórium obrany vo Windows 11 pre začiatočníkov. Na vlastnom počítači alebo v schválenom laboratóriu sa naučíte čítať lokálne sieťové údaje, overiť stav ochrany a oddeliť pozorovanie od domnienky. Postup nevyžaduje programovanie. Väčšinu úloh zvládnete bez inštalácie a bez zvýšenia oprávnení.

**Autor:** RNDr. PhDr. Ing. Miroslav Reiter, PhD. et PhD., DSc, DBA  
**Online kurz VITA:** [Kybernetická Bezpečnosť a Ochrana Dát I. Začiatočník](https://www.vita.sk/online-kurz-kyberneticka-bezpecnost-a-ochrana-dat-i-zaciatocnik/)

## 🧭 Čo si vyskúšate

- Zistíte, ktorý príkaz zodpovedá otázke o DNS, Wi-Fi, lokálnej sieti, privilégiách alebo spojeniach.
- Rozlíšite živý proces, položku automatického spúšťania a historickú udalosť.
- Pozriete si stav aktualizácií, firewallu, antivírusu, šifrovania a zálohy bez úprav nastavení.
- Prečítate jeden riadok HTTP histórie a rozpoznáte, kedy AI doplnok nemá dostať žiadne dáta.

## 📚 Tri základné pojmy

### Kybernetická bezpečnosť podľa EÚ

> „činnosti potrebné na ochranu sietí a informačných systémov, užívateľov takýchto systémov a iných osôb dotknutých kybernetickými hrozbami“

[Nariadenie (EÚ) 2019/881, článok 2 bod 1, slovenské znenie](https://eur-lex.europa.eu/eli/reg/2019/881/oj/slk)

### Kybernetická bezpečnosť podľa glosára NIST

> The ability to protect or defend the use of cyberspace from cyber attacks.

**Preklad do slovenčiny:** Schopnosť chrániť alebo brániť využívanie kybernetického priestoru pred kybernetickými útokmi. [NIST CSRC Glossary: Cybersecurity](https://csrc.nist.gov/glossary/term/cybersecurity) uvádza aj [NISTIR 8170](https://doi.org/10.6028/NIST.IR.8170-upd), ktorý pri tejto definícii odkazuje na CNSSI 4009.

EÚ zdôrazňuje činnosti, NIST v tomto znení schopnosť. Tieto pohľady sa nevylučujú. Organizácia prejavuje schopnosť obrany konkrétnymi činnosťami, napríklad overovaním aktualizácií a pripravenosťou reagovať na incident.

### Informačná bezpečnosť podľa glosára NIST

**Preklad do slovenčiny:** Ochrana informácií a informačných systémov pred neoprávneným prístupom, použitím, sprístupnením, narušením, zmenou alebo zničením s cieľom zabezpečiť dôvernosť, integritu a dostupnosť. [NIST CSRC Glossary: Information security](https://csrc.nist.gov/glossary/term/information_security)

Uzamknutý papierový personálny spis je príklad ochrany informácií mimo počítačovej siete. Riadenie prístupu k digitálnemu spisu chráni informácie aj systém. Ochrana firemnej siete pred kybernetickou hrozbou preto môže zasahovať do oboch oblastí.

## ✅ Rýchly štart

1. Použite vlastný Windows 11 alebo schválené laboratórium. Pri spravovanom počítači platia pravidlá organizácie.
2. Vo [Windows Terminali](https://learn.microsoft.com/en-us/windows/terminal/) otvorte kartu CMD. Terminal zobrazuje okno a karty, CMD a PowerShell sú rozdielne príkazové prostredia. Na päť príkazov nižšie stačí CMD.
3. Príkazy zadávajte po jednom. Pri každom zapíšte čas a jednu pozorovanú hodnotu. Na cvičenie stačia aj modely uvedené nižšie.
4. Výsledok si nechajte lokálne. Do verejného repozitára ani do AI aplikácie nevkladajte neupravené výpisy, názvy interných sietí, identifikátory zariadení, e-maily, IP alebo MAC adresy z produkcie, heslá ani tokeny.

**Rozsah:** Iba bezpečné pozorovanie a interpretácia. Nezasahujte do aktívnych pripojení, firewallu, antivírusu, certifikátov, šifrovania ani zásad. Nepoužívajte cudzie systémy na skenovanie alebo testovanie. Živý HTTP príklad je voliteľný a obmedzený výlučne na nižšie uvedený verejný výučbový endpoint.

## 💻 Päť diagnostických príkazov

### 1. DNS cache: `ipconfig /displaydns`

```bat
ipconfig /displaydns
```

- **Hľadajte:** názov záznamu, typ, hodnotu a zostávajúci čas platnosti (TTL). Model: `helpdesk.example`, záznam A, `192.0.2.45`, TTL 54 sekúnd.
- **Hranica:** Ide o lokálnu cache DNS klienta, nie históriu prehliadača. Záznam mohla vyvolať aj aplikácia alebo pochádzať z lokálneho súboru Hosts. Chýbajúci záznam nič nedokazuje.
- [Microsoft Learn: ipconfig](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ipconfig)

### 2. Uložené profily Wi-Fi: `netsh wlan show profiles`

```bat
netsh wlan show profiles
```

- **Hľadajte:** rozhranie a názvy uložených profilov. Model: `VITA-LAB`, `DOMA-TEST`.
- **Hranica:** Profil je uložená konfigurácia, nie dôkaz práve aktívneho pripojenia. Príkaz nevypisuje dostupné okolité siete ani heslá. Profily neexportujte a nezobrazujte kľúče.
- [Microsoft Learn: netsh wlan](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/netsh-wlan)

### 3. Lokálni susedia IPv4: `arp -a`

```bat
arp -a
```

- **Hľadajte:** rozhranie, párovanie IPv4 adries s MAC adresami a typ položky. Model: `192.0.2.1` → `02-00-00-00-00-01`, `dynamic`.
- **Hranica:** Vyrovnávacia pamäť ARP je krátkodobý pohľad na známe položky. Nejde o sken, úplný inventár zariadení ani o záznam susedov IPv6.
- [Microsoft Learn: arp](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/arp)

### 4. Privilégiá relácie: `whoami /priv`

```bat
whoami /priv
```

- **Hľadajte:** názov privilégia a stav `Enabled` alebo `Disabled`. Model: `SeChangeNotifyPrivilege`, `Enabled`.
- **Hranica:** Výpis opisuje privilégiá aktuálneho prístupového tokenu. Nehovorí, ktorý konkrétny súbor máte právo čítať, ani čo smie iná relácia. Kvôli ukážke nezvyšujte oprávnenia.
- [Microsoft Learn: whoami](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/whoami)

### 5. Spojenia, porty a PID: `netstat -ano`

```bat
netstat -ano
```

- **Hľadajte:** lokálnu a vzdialenú adresu, stav TCP a PID. Model: `127.0.0.1:8000`, `LISTENING`, PID `4820`. Prepínače `-a`, `-n` a `-o` zahŕňajú počúvajúce porty, numerické adresy a identifikátor procesu.
- **Overte:** PID porovnajte s procesom v Správcovi úloh v tom istom čase. PID sa po ukončení procesu môže použiť znovu.
- **Hranica:** Počúvajúci port, PID alebo vzdialená adresa nie sú samy o sebe dôkaz kompromitácie. Výpis je okamih, nie história spojení.
- [Microsoft Learn: netstat](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/netstat)

## 🧰 Obranné nástroje Windows

| Nástroj | Čo skontrolovať bez zásahu | Hranica výsledku |
| --- | --- | --- |
| Správca úloh | Pri vlastnom procese porovnajte názov a PID s aktuálnym výpisom. | PID porovnávajte z rovnakého času. Proces pre ukážku neukončujte. |
| Zobrazovač udalostí | V povolenom denníku pozrite čas, kanál, poskytovateľa a identifikátor. | Napríklad v denníku Security 4625 znamená neúspešné prihlásenie a 4624 úspešné. Ani jedno neurčuje príčinu. |
| Windows Update a Defender Antivirus | Overte stav aktualizácie, prípadný plánovaný reštart, poskytovateľa ochrany a upozornenia. | Bez upozornenia neznamená bez incidentu. Kvôli ukážke nepridávajte výnimky ani nespúšťajte reštart. |
| Windows Firewall | Pozrite aktívny doménový, súkromný alebo verejný profil a stav ochrany. | Zapnutý profil nehovorí, aké pravidlo platí pre konkrétne spojenie. |
| BitLocker alebo šifrovanie zariadenia | Pozrite stav ochrany systémového zväzku. | Dostupná funkcia neznamená zapnutú ochranu. Kľúč na obnovenie nezdieľajte. |
| Windows Hello a záloha | Rozlíšte ochranu prihlásenia a schopnosť obnoviť súbor. Overte rozsah zálohy. | Posledný beh zálohy nenahrádza skúšku obnovy schváleného testovacieho súboru. |

### Voliteľné doplnky

- [Process Explorer](https://learn.microsoft.com/en-us/sysinternals/downloads/process-explorer) je prenosný doplnok Microsoft Sysinternals. V schválenom prostredí porovnajte cestu, PID a rodiča vlastného neškodného procesu. Nič neukončujte.
- [Autoruns](https://learn.microsoft.com/en-us/sysinternals/downloads/autoruns) je prenosný doplnok Microsoft Sysinternals. Na karte **Logon** pozrite jednu položku, jej cestu a vydavateľa. Položku nevypínajte, nemažte ani neodosielajte externej službe.
- [Sysmon](https://learn.microsoft.com/en-us/windows/security/operating-system-security/sysmon/how-to-enable-sysmon) použite iba v už pripravenom schválenom laboratóriu. V [denníku Sysmon](https://learn.microsoft.com/en-us/windows/security/operating-system-security/sysmon/sysmon-events) si môžete prečítať udalosť vytvorenia procesu, ak ju konfigurácia zaznamenala. Vstavaná a samostatná verzia sa nekombinujú. Chýbajúci záznam neznamená, že sa udalosť nestala.
- [Burp Suite Community Edition](https://portswigger.net/burp/communitydownload) je voliteľný. Na schválený laboratórny počítač použite iba [oficiálny inštalátor PortSwigger](https://portswigger.net/burp/downloads) pre správnu architektúru Windows. Pre samotné čítanie modelu ho nepotrebujete.

## 🌐 Ukážka: jeden GET v HTTP histórii

[Postman Echo](https://learning.postman.com/docs/reference/developer-resources/echo-api) je verejná výučbová služba. Ukážka neposiela parametre, prihlásenie, tokeny ani osobné údaje.

1. V schválenom Burp otvorte **Proxy > Intercept > Open Browser** a ponechajte **Intercept off**. Neprepínajte systémový proxy server ani nemeňte dôveru certifikátov.
2. Vo vstavanom prehliadači otvorte výlučne [https://postman-echo.com/get](https://postman-echo.com/get). Ide o obyčajnú požiadavku GET. Požiadavku ani odpoveď neupravujte.
3. V [Proxy > HTTP history](https://portswigger.net/burp/documentation/desktop/tools/proxy/http-history) nájdite jeden riadok podľa hosta a cesty. Zaznamenajte iba tieto štyri polia:

| Metóda | Host | Cesta | Očakávaný stav |
| --- | --- | --- | --- |
| GET | `postman-echo.com` | `/get` | `200 OK` |

Nezverejňujte hlavičky, cookies ani telo odpovede. Ak je výsledok iný, zaznamenajte skutočný stav; úspešná odpoveď sama nepotvrdzuje bezpečnosť. Pri probléme s certifikátom, nedostupnej službe alebo nejasnej konfigurácii použite tabuľku ako offline model. Výstrahu neobchádzajte.

## 🤖 ChatGPT a bezpečnostné doplnky

Katalóg môže obsahovať nástroje OpenAI (napríklad [Codex Security](https://help.openai.com/en/articles/20001107-codex-security) alebo [Daybreak](https://openai.com/daybreak/)) aj doplnky tretích strán (napríklad [Malwarebytes](https://help.malwarebytes.com/hc/en-us/articles/47976476399003-Using-Malwarebytes-in-ChatGPT)). Dostupnosť závisí od pracovného priestoru a nastavení. Prítomnosť v katalógu neznamená, že doplnku treba sprístupniť firemné údaje.

1. Pred pripojením overte vydavateľa, zásady spracovania údajov a [rozsah oprávnení](https://help.openai.com/en/articles/20001495-managing-app-permissions-in-chatgpt). Rozlíšte čítanie, zápis a akcie schvaľované používateľom.
2. Na ukážku použite iba syntetický vstup. Nepripájajte účet ani úložisko, ak nie je potrebné. Ak aplikácia žiada viac práv, než úloha potrebuje, nepripájajte ju.
3. AI výsledok berte ako podklad na kontrolu človekom, nie ako certifikát bezpečnosti.

**Modelový pokyn bez doplnku:** „Pracuj iba s týmito fiktívnymi údajmi. Používateľ dostal modelovú správu s odkazom helpdesk.example. Vysvetli, čo sa dá skontrolovať bez otvorenia odkazu, čo zatiaľ nevieme a kedy to odovzdať podpore. Nekontaktuj žiadnu službu a nič nepripájaj.“

## 📝 Cvičenie a riešenie

**Úloha:** Z výpisu `netstat` vyššie odovzdajte lokálnu adresu, stav a PID. Potom z modelovej tabuľky HTTP prepíšte štyri polia. Na záver uveďte jednu hranicu dôkazu a navrhnite jeden krok, ktorý nič nemení.

<details>
<summary>Vzorové riešenie</summary>

- Lokálne pozorovanie: `127.0.0.1:8000`, `LISTENING`, PID `4820`.
- Samostatná webová ukážka: `GET`, `postman-echo.com`, `/get`, očakávaný `200 OK`.
- Nič nedokazuje, že lokálny proces súvisí s webovou ukážkou alebo s incidentom.
- Ďalší bezpečný krok: porovnať PID a názov procesu v Správcovi úloh v tom istom čase, pri zdieľaní vynechať citlivé údaje.

</details>

## 🔎 Keď výpis vyzerá inak

| Situácia | Bezpečný ďalší krok |
| --- | --- |
| Počítač nemá Wi-Fi rozhranie alebo žiadne uložené profily. | Použite modelové názvy profilov. Nepripájajte sa k cudzím sieťam kvôli ukážke. |
| Výpis DNS alebo ARP je prázdny. | Zapíšte, čo bolo viditeľné v danom okamihu. Nie je to dôvod na úpravu ani aktiváciu sieťovej konfigurácie. |
| PID už nie je v Správcovi úloh. | Proces mohol skončiť. Overte údaje v čase nového výpisu, nepoužívajte staré PID ako trvalý identifikátor. |
| Udalosti alebo bezpečnostný stav nie sú dostupné. | Použite model. Ak ide o bežnú prevádzku, postupujte podľa správcu a nezvyšujte oprávnenia kvôli výučbe. |

## 🎓 Kde pokračovať

[Online kurz VITA: Kybernetická Bezpečnosť a Ochrana Dát I. Začiatočník](https://www.vita.sk/online-kurz-kyberneticka-bezpecnost-a-ochrana-dat-i-zaciatocnik/)

Ďalšia dokumentácia: [Zabezpečenie Windows](https://support.microsoft.com/en-us/windows/security/windows-security/windows-security-app-overview) · [Windows Firewall](https://support.microsoft.com/en-au/windows/security/windows-security/firewall-and-network-protection-in-the-windows-security-app) · [BitLocker](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/) · [Doplnky v ChatGPT](https://help.openai.com/en/articles/11487775-connected-apps-in-chatgpt).
