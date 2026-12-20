# 🛡️ Cyber Security Lab

Praktické laboratórium pre vzdelávanie sa v oblasti kybernetickej a informačnej bezpečnosti.

**Autor:** RNDr. PhDr. Ing. Miroslav Reiter, PhD. et PhD., DSc, DBA  
**Online kurz VITA:** [Kybernetická Bezpečnosť a Ochrana Dát I. Začiatočník](https://www.vita.sk/online-kurz-kyberneticka-bezpecnost-a-ochrana-dat-i-zaciatocnik/)

## Obsah

1. [Čo si vyskúšate](#čo-si-vyskúšate)
2. [Základné pojmy kybernetickej bezpečnosti](#základné-pojmy-kybernetickej-bezpečnosti)
3. [Príprava pracovného prostredia](#príprava-pracovného-prostredia)
4. [Klávesové skratky](#klávesové-skratky)
5. [Diagnostické príkazy Microsoft Windows](#diagnostické-príkazy-microsoft-windows)
6. [Obranné nástroje Windows](#obranné-nástroje-windows)
7. [Praktická ukážka HTTP histórie](#praktická-ukážka-http-histórie)
8. [ChatGPT a bezpečnostné doplnky](#chatgpt-a-bezpečnostné-doplnky)
9. [Cvičenia a vzorové riešenia](#cvičenia-a-vzorové-riešenia)
10. [Typické situácie a riešenia](#typické-situácie-a-riešenia)
11. [Ďalšie kroky a oficiálne zdroje](#ďalšie-kroky-a-oficiálne-zdroje)
12. [Odporúčaná literatúra a online zdroje](#odporúčaná-literatúra-a-online-zdroje)

## Čo si vyskúšate

- Zistíte, ktorý príkaz zodpovedá otázke o DNS, Wi-Fi, lokálnej sieti, privilégiách alebo spojeniach.
- Rozlíšite živý proces, položku automatického spúšťania a historickú udalosť.
- Pozriete si stav aktualizácií, firewallu, antivírusu, šifrovania a zálohy bez úprav nastavení.
- Prečítate jeden riadok HTTP histórie a rozpoznáte, kedy AI doplnok nemá dostať žiadne dáta.

<a name="základné-pojmy-kybernetickej-bezpečnosti"></a>

## 📚 Základné pojmy kybernetickej bezpečnosti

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

<a name="príprava-pracovného-prostredia"></a>

## 🧰 Príprava pracovného prostredia

**Potrebujete:** Windows 11 a bežný používateľský účet. Na prvé cvičenia netreba Git, ChatGPT, inštaláciu doplnku ani správcovský účet. Modelové výstupy môžete vyhodnotiť aj bez Windows; internet treba len na odkazy a voliteľnú ukážku HTTP.

1. Použite vlastný Windows 11 alebo schválené laboratórium. Pri spravovanom počítači platia pravidlá organizácie.
2. Otvorte [Windows Terminal](https://learn.microsoft.com/en-us/windows/terminal/) pod bežným účtom. Stlačte `Ctrl+Shift+Space` a vyberte profil **Command Prompt**. Terminal je hostiteľ okna a kariet; CMD a PowerShell sú rôzne príkazové prostredia. Ak profil nevidíte, cez `Win+R` otvorte `cmd`. Nevyberajte spustenie ako správca.
3. Príkazy zadávajte po jednom. Pri každom zapíšte čas a jednu pozorovanú hodnotu. Na cvičenie stačia aj modely uvedené nižšie.
4. Výsledok si nechajte lokálne. Do verejného repozitára ani do AI aplikácie nevkladajte neupravené výpisy, názvy interných sietí, identifikátory zariadení, e-maily, IP alebo MAC adresy z produkcie, heslá ani tokeny.

**Rozsah:** Iba bezpečné pozorovanie a interpretácia. Nezasahujte do aktívnych pripojení, firewallu, antivírusu, certifikátov, šifrovania ani zásad. Nepoužívajte cudzie systémy na skenovanie alebo testovanie. Živý HTTP príklad je voliteľný a obmedzený výlučne na nižšie uvedený verejný výučbový endpoint.

<a name="klávesové-skratky"></a>

## ⌨️ Klávesové skratky

| Skratka | Kde funguje | Kedy ju použiť v tomto laboratóriu |
| --- | --- | --- |
| `Win+R` | Windows | Otvorte dialóg Spustiť a zadajte `cmd`, ak nepoužívate Windows Terminal. |
| `Win+I` | Windows | Otvorte Nastavenia, keď chcete skontrolovať stav aktualizácií. |
| `Ctrl+Shift+Esc` | Windows | Otvorte Správcu úloh a overte PID z aktuálneho výpisu. |
| `Win+Shift+S` | Windows | Vyberte iba nevyhnutnú časť obrazovky. Pred zdieľaním skontrolujte citlivé údaje. |
| `Ctrl+Shift+T` | Windows Terminal | Otvorte kartu s predvoleným profilom. Nemusí to byť CMD. |
| `Ctrl+Shift+Space` | Windows Terminal | Otvorte výber profilov a zvoľte Command Prompt. |
| `Ctrl+Shift+P` | Windows Terminal | Otvorte paletu príkazov Terminalu. Nejde o príkaz pre CMD ani PowerShell. |
| `Ctrl+Shift+F` | Windows Terminal | Nájdite text v existujúcom výstupe, napríklad `LISTENING`. |
| `Ctrl+Shift+C` | Windows Terminal | Skopírujte označenú časť výstupu, ktorú ste skontrolovali. |

[Microsoft Support: klávesové skratky vo Windows](https://support.microsoft.com/en-gb/accessibility/windows/keyboard-shortcuts-in-windows) · [Microsoft Learn: predvolené skratky Windows Terminalu](https://learn.microsoft.com/en-us/windows/terminal/customize-settings/actions) · [Paleta príkazov Terminalu](https://learn.microsoft.com/en-us/windows/terminal/command-palette). Skratky Terminalu sú predvolené. Vlastné nastavenia ich môžu meniť.

<a name="diagnostické-príkazy-microsoft-windows"></a>

## 🔎 Diagnostické príkazy Microsoft Windows

| N | Otázka | Príkaz | Čo dostanete |
| ---: | --- | --- | --- |
| 1 | Aký záznam má lokálny DNS klient v cache? | `ipconfig /displaydns` | Názvy, typy záznamov, hodnoty a TTL. |
| 2 | Ktoré profily Wi-Fi má tento počítač uložené? | `netsh wlan show profiles` | Názvy profilov, nie heslá ani zoznam okolitých sietí. |
| 3 | Ktorým známym IPv4 adresám zodpovedajú lokálne MAC adresy? | `arp -a` | Záznamy lokálnej ARP cache, nie inventár siete. |
| 4 | Aké privilégiá má moja aktuálna relácia? | `whoami /priv` | Stav privilégií jej prístupového tokenu. |
| 5 | Ktorý PID súvisí s lokálnym portom alebo spojením? | `netstat -ano` | Aktuálne adresy, porty, stavy TCP a PID. |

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

## Obranné nástroje Windows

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

## Praktická ukážka HTTP histórie

[Postman Echo](https://learning.postman.com/docs/reference/developer-resources/echo-api) je verejná výučbová služba. Ukážka neposiela parametre, prihlásenie, tokeny ani osobné údaje.

1. V schválenom Burp otvorte **Proxy > Intercept > Open Browser** a ponechajte **Intercept off**. Neprepínajte systémový proxy server ani nemeňte dôveru certifikátov.
2. Vo vstavanom prehliadači otvorte výlučne [https://postman-echo.com/get](https://postman-echo.com/get). Ide o obyčajnú požiadavku GET. Požiadavku ani odpoveď neupravujte.
3. V [Proxy > HTTP history](https://portswigger.net/burp/documentation/desktop/tools/proxy/http-history) nájdite jeden riadok podľa hosta a cesty. Zaznamenajte iba tieto štyri polia:

| Metóda | Host | Cesta | Očakávaný stav |
| --- | --- | --- | --- |
| GET | `postman-echo.com` | `/get` | `200 OK` |

Nezverejňujte hlavičky, cookies ani telo odpovede. Ak je výsledok iný, zaznamenajte skutočný stav; úspešná odpoveď sama nepotvrdzuje bezpečnosť. Pri probléme s certifikátom, nedostupnej službe alebo nejasnej konfigurácii použite tabuľku ako offline model. Výstrahu neobchádzajte.

## ChatGPT a bezpečnostné doplnky

V rozhraní vidíte cestu **Doplnky → Zabezpečenie**. Prvý obrázok zachytáva výber šiestich kariet, druhý širší zoznam so štrnástimi jedinečnými nástrojmi. Katalóg sa môže líšiť podľa účtu, verzie a nastavení pracovného priestoru. Snímky sú orezané tak, aby nezobrazovali účet.

![Doplnky v ChatGPT: výber šiestich bezpečnostných kariet](assets/chatgpt-zabezpecenie-1.png)

![Doplnky v ChatGPT: podrobný zoznam štrnástich kariet v kategórii Zabezpečenie](assets/chatgpt-zabezpecenie-2.png)

### Ktorý doplnok na čo slúži

Prehľad vychádza z opisov vydavateľov a katalógu. Uvádza účel, nie potvrdenie bezpečnosti alebo dostupnosti. Jednotlivé doplnky sme v tomto laboratóriu nepripájali ani funkčne netestovali.

| N | Doplnok | Účel podľa vydavateľa alebo katalógu | Hranica a bezpečné použitie |
| ---: | --- | --- | --- |
| 1 | [Codex Security](https://help.openai.com/en/articles/20001107-codex-security) | Nástroj OpenAI na bezpečnostnú kontrolu kódu a podporu opráv. | V tomto laboratóriu nepripájajte repozitár. Pri obrane vlastného projektu posudzujte odporúčanie ručne podľa schváleného rozsahu. |
| 2 | [Daybreak](https://openai.com/daybreak/) | Iniciatíva OpenAI pre obranu softvéru, ktorá zahŕňa vyhľadávanie a opravu bezpečnostných nedostatkov. | Nesmie sa zamieňať s antivírusom pre Windows. V tomto laboratóriu ju uvádzame len na orientáciu, bez spúšťania kontrol. |
| 3 | [Malwarebytes](https://help.malwarebytes.com/hc/en-us/articles/47976476399003-Using-Malwarebytes-in-ChatGPT) | Kontrola reputácie odkazov, domén alebo telefónnych čísel. | Výsledok nie je záruka bezpečnosti. Súkromný odkaz s jednorazovým kódom, osobné číslo ani prihlasovacie údaje do aplikácie nevkladajte. |
| 4 | [PrivacyHawk](https://chatgpt.com/plugins/plugin_asdk_app_69ac8cc11bf48191816e305e37953f06) | Pomoc s ochranou osobných údajov a obmedzením ich šírenia. | Školenie nevyžaduje zadanie identity ani žiadosť o odstránenie údajov. Katalógová karta nepreukazuje, že sa údaje odstránili. |
| 5 | [Bitdefender](https://chatgpt.com/plugins/plugin_asdk_app_6a9fda75d4188191a6e27100ffefd446) | Doplnok ponúka digitálne bezpečnostné pomôcky vrátane kontroly odkazov. | Nie je to kontrola obsahu počítača. Neposielajte interné adresy alebo súkromné odkazy a nevkladajte svoje heslá. |
| 6 | [CertScore.ai Privacy Scanner](https://certscore.ai/faq) | Pozoruje súbory cookie, sledovacie prvky a správanie súhlasu na webe. | Výstup nie je certifikácia súladu s GDPR. V laboratóriu stačí prečítať model zistenia, bez spúšťania analýzy ľubovoľnej stránky. |
| 7 | [Bastion](https://bastion.tech/blog/bastion-chatgpt-app-launch-security-compliance) | Pomoc so správou bezpečnosti a súladu cez platformu Bastion. | Bez prepojenia firemného účtu môžete porovnať fiktívny kontrolný zoznam. Výstup nástroja nenahrádza audit. |
| 8 | [AJAXX Data Scrubber](https://chatgpt.com/plugins/plugin_asdk_app_698d2bdf0eb08191890a55606150ecc2) | Doplnok v ChatGPT poskytuje informácie o zverejnených osobných údajoch a sprostredkovateľoch dát. | Text na karte odkazuje na širšiu službu. Podľa katalógu doplnok v ChatGPT sám nespúšťa skeny, neukazuje osobné výsledky ani nevykonáva výmazy. |
| 9 | [CookieYes](https://www.cookieyes.com/documentation/mcp-server/) | Správa nastavení a kontroly súhlasu so súbormi cookie pre účty CookieYes. | Má aj funkcie na zmeny nastavení. Na výučbu použite fiktívny príklad bez prepojenia účtu a bez úprav produkčnej lišty. |
| 10 | [Orca Security](https://orca.security/resources/blog/connect-orcas-chatgpt-plugin-cloud-risk-context-in-chat-and-codex/) | Sprístupňuje kontext o cloudových rizikách z platformy Orca na obranné prioritizovanie. | V kurze neposkytujte cloudové kľúče ani nepripájajte produkciu. Ukážte označený fiktívny prehľad a návrhy nechajte posúdiť správcu. |
| 11 | [Soluvery](https://chatgpt.com/plugins/plugin_asdk_app_69c6417ce320819192d4b9edf3daf4ce) | Kontroluje rozsah zdieľania súborov v Google Drive. | V kurze nepripájajte osobný či firemný Disk. Na ukážku stačí tabuľka fiktívnych súborov a typov ich zdieľania. |
| 12 | [ToolCheck by M8ven](https://chatgpt.com/plugins/toolcheck-by-m8ven) | Poskytuje orientačné posúdenie dôveryhodnosti MCP nástroja. | Skóre nie je povolenie na pripojenie. Samostatne overte pôvod, rozsah prístupu a možné zápisy podľa interných pravidiel. |
| 13 | [Ansvar Gateway](https://ansvar.eu/changelog?category=gateway) | Poskytuje podklady k právnym predpisom, bezpečnostným normám a súladu. | Citovaný dokument overte priamo u vydavateľa, vrátane verzie a účinnosti. Nejde o právne stanovisko. |
| 14 | [Radar Lite](https://chatgpt.com/plugins/plugin_asdk_app_69d4ed7b2b1c8191a0ba97ee80d3b4db) | Nástroj Red Sift na posúdenie nastavení domény, napríklad e-mailovej autentifikácie a DNS. | Na úvod stačí fiktívny výstup. Nespúšťajte kontroly cudzích domén ani automatické zmeny konfigurácie. |

### Pred pripojením sa pýtajte na práva, nie na skóre

1. Overte vydavateľa, zásady spracovania údajov a [rozsah oprávnení](https://help.openai.com/en/articles/20001495-managing-app-permissions-in-chatgpt). Prístup na čítanie nie je to isté ako zápis; aj čítanie môže sprístupniť súkromné údaje tretej strane.
2. Na ukážku použite len syntetický vstup. Nepripájajte účet, disk, produkčný web ani repozitár, ak úloha potrebuje iba vysvetlenie. Ak aplikácia žiada viac práv, než potrebuje, nepripájajte ju.
3. Výstup používajte ako podklad na kontrolu človekom, nie ako certifikát. Pri skutočnom schválenom pripojení si zaznamenajte vlastníka, účel, rozsah a spôsob odpojenia.

**Modelový pokyn bez doplnku:** „Pracuj iba s fiktívnymi údajmi. Používateľ dostal modelovú správu s odkazom helpdesk.example. Vysvetli, čo sa dá skontrolovať bez otvorenia odkazu, čo zatiaľ nevieme a kedy to odovzdať podpore. Nekontaktuj žiadnu službu a nič nepripájaj.“

## Cvičenia a vzorové riešenia

### 1. Oddeľte pozorovanie od domnienky

**Úloha:** Z výpisu `netstat` vyššie odovzdajte lokálnu adresu, stav a PID. Potom z modelovej tabuľky HTTP prepíšte štyri polia. Na záver uveďte jednu hranicu dôkazu a navrhnite jeden krok, ktorý nič nemení.

<details>
<summary>Vzorové riešenie</summary>

- Lokálne pozorovanie: `127.0.0.1:8000`, `LISTENING`, PID `4820`.
- Samostatná webová ukážka: `GET`, `postman-echo.com`, `/get`, očakávaný `200 OK`.
- Nič nedokazuje, že lokálny proces súvisí s webovou ukážkou alebo s incidentom.
- Ďalší bezpečný krok: porovnať PID a názov procesu v Správcovi úloh v tom istom čase, pri zdieľaní vynechať citlivé údaje.

</details>

### 2. Rozhodnite, kedy doplnok nepripojiť

**Úloha:** Fiktívna aplikácia ponúka skontrolovať zdieľanie jedného modelového dokumentu, ale žiada prístup na čítanie celého tímového disku a na úpravu zdieľania. Rozhodnite, či ju pripojíte a čo bezpečne urobíte namiesto toho.

<details>
<summary>Vzorové riešenie</summary>

Nepripájajte ju. Úloha nepotrebuje zápis ani údaje z celého disku. Rozsah zdieľania ukážte na fiktívnej tabuľke: súbor A má prístup „Ktokoľvek s odkazom“, súbor B majú dvaja fiktívni používatelia. V skutočnej prevádzke pred pripojením požiadajte vlastníka údajov a správcu o schválenie úzko obmedzeného prístupu.

</details>

## Typické situácie a riešenia

| Situácia | Bezpečný ďalší krok |
| --- | --- |
| Počítač nemá Wi-Fi rozhranie alebo žiadne uložené profily. | Použite modelové názvy profilov. Nepripájajte sa k cudzím sieťam kvôli ukážke. |
| Výpis DNS alebo ARP je prázdny. | Zapíšte, čo bolo viditeľné v danom okamihu. Nie je to dôvod na úpravu ani aktiváciu sieťovej konfigurácie. |
| PID už nie je v Správcovi úloh. | Proces mohol skončiť. Overte údaje v čase nového výpisu, nepoužívajte staré PID ako trvalý identifikátor. |
| Udalosti alebo bezpečnostný stav nie sú dostupné. | Použite model. Ak ide o bežnú prevádzku, postupujte podľa správcu a nezvyšujte oprávnenia kvôli výučbe. |

## Ďalšie kroky a oficiálne zdroje

1. **Po prvom prechode** si zopakujte dva výpisy v inom čase a vysvetlite jednu odlišnosť bez toho, aby ste z nej robili dôkaz incidentu.
2. **Pri podozrivom zistení vo firme** odovzdajte správcovi čas, miesto, pozorovanie a čo ste neurobili. Nespracované výpisy nepatria do GitHub Issues ani verejného četu.
3. **Na pokračovanie vedené lektorom** použite [online kurz VITA: Kybernetická Bezpečnosť a Ochrana Dát I. Začiatočník](https://www.vita.sk/online-kurz-kyberneticka-bezpecnost-a-ochrana-dat-i-zaciatocnik/).

| Oblasť | Oficiálne zdroje |
| --- | --- |
| Pojmy a rámec obrany | [EUR-Lex: nariadenie (EÚ) 2019/881](https://eur-lex.europa.eu/eli/reg/2019/881/oj/slk) · [NIST: kybernetická bezpečnosť](https://csrc.nist.gov/glossary/term/cybersecurity) · [NIST: informačná bezpečnosť](https://csrc.nist.gov/glossary/term/information_security) · [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) |
| Microsoft Windows | [Katalóg príkazov Windows](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands) · [Windows Terminal](https://learn.microsoft.com/en-us/windows/terminal/) · [Zabezpečenie Windows](https://support.microsoft.com/en-us/windows/security/windows-security/windows-security-app-overview) · [Windows Firewall](https://support.microsoft.com/en-au/windows/security/windows-security/firewall-and-network-protection-in-the-windows-security-app) · [BitLocker](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/) |
| Nástroje pre procesy a udalosti | [Microsoft Sysinternals](https://learn.microsoft.com/en-us/sysinternals/) · [Microsoft: udalosti Sysmonu](https://learn.microsoft.com/en-us/windows/security/operating-system-security/sysmon/sysmon-events) |
| Bezpečné pozorovanie HTTP | [PortSwigger: inštalácia Burp Suite](https://portswigger.net/burp/documentation/desktop/getting-started/download-and-install) · [PortSwigger: HTTP history](https://portswigger.net/burp/documentation/desktop/tools/proxy/http-history) · [Postman: Echo API](https://learning.postman.com/docs/reference/developer-resources/echo-api) |
| Prístup aplikácií k údajom | [OpenAI: doplnky v ChatGPT](https://help.openai.com/en/articles/11487775-connected-apps-in-chatgpt) · [OpenAI: správa oprávnení aplikácií](https://help.openai.com/en/articles/20001495-managing-app-permissions-in-chatgpt) |
| Reakcia na incident | [SK-CERT: kedy kontaktovať národný tím](https://www.sk-cert.sk/sk/rady-a-navody/kedy-nas-kontaktovat/index.html) · [SK-CERT: nahlásenie incidentu](https://www.sk-cert.sk/sk/rady-a-navody/nahlasit-incident/index.html) · [NIST SP 800-61 Rev. 3: reakcia na incidenty](https://csrc.nist.gov/pubs/sp/800/61/r3/final) |

## Odporúčaná literatúra a online zdroje

### Knihy

| Kniha | Kedy po nej siahnuť |
| --- | --- |
| Ross Anderson: [Security Engineering, 3. vydanie](https://www.cl.cam.ac.uk/archive/rja14/book.html) | Ak chcete pochopiť, prečo sa bezpečnosť začína návrhom systému a rozhodovaním o riziku. Na stránke autora sú aj kapitoly na čítanie. |
| Pavel Yosifovich, Mark Russinovich, David Solomon a Alex Ionescu: [Windows Internals, Part 1, 7. vydanie](https://www.microsoftpressstore.com/store/windows-internals-part-1-system-architecture-processes-9780133986464) | Ak chcete ísť hlbšie do procesov, vlákien a správy pamäte. Vhodné ako referencia pri diagnostike Windows, nie ako povinné úvodné čítanie. |

### Voľne dostupné materiály

- [NIST SP 800-50 Rev. 1: Building a Cybersecurity and Privacy Learning Program](https://csrc.nist.gov/pubs/sp/800/50/r1/final) - návrh vzdelávania o kybernetickej bezpečnosti a súkromí v organizácii.
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) - mapa toho, ako riadiť riziká, chrániť systémy a reagovať na incidenty.
- [Microsoft Learn: Windows Terminal](https://learn.microsoft.com/en-us/windows/terminal/) - profily, karty a nastavenia terminálu k praktickým úlohám v tomto laboratóriu.
- [SK-CERT: Kedy nás kontaktovať](https://www.sk-cert.sk/sk/rady-a-navody/kedy-nas-kontaktovat/index.html) - kedy podozrenie odovzdať národnému centru a kde hľadať ďalší postup.
