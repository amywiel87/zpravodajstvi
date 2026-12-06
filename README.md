# Denní zpravodajství na Telegramu

Dva návody pro AI agenta, který vyhledá a ověří zprávy za posledních 24 hodin a každý den ve **20:00 českého času** pošle stručný přehled na Telegram. Každý přehled přijde jako jedna zpráva, bez průběžných mimořádných upozornění.

## Vyber si přehled

| Návod | Co obsahuje |
| --- | --- |
| [Světové zprávy](denni-svetove-zpravy.md) | Zahraniční politika, ekonomika, bezpečnost a technologie. |
| [Zprávy z Česka](denni-zpravy-z-ceska.md) | Domácí politika, veřejná správa, ekonomika, bezpečnost, společnost, věda a technologie. |

Obě varianty vybírají až pět ověřených událostí s přímými odkazy na zdroje. Když je hlavních zpráv málo, výběr se může rozšířit o kulturu. Přehledy můžeš používat samostatně nebo oba najednou.

## Jak začít

1. Stáhni si vybraný soubor `.md` a předej ho svému agentovi, ideálně v soukromém Telegram chatu.
2. Napiš mu: „Podle tohoto návodu mi nastav denní přehled ve 20:00 českého času do tohoto chatu. Nejdřív mi ukaž náhled a ověř čas a místo doručení.“
3. Zkontroluj náhled a odkazy, než necháš agenta zapnout pravidelné doručování.

Potřebuješ agenta s webovým vyhledáváním, připojením k Telegramu a plánovačem. Návody popisují vestavěný plánovač v Hermes Agentu i variantu s Linux cronem. Výchozí časové pásmo je `Europe/Prague`.

V repozitáři jsou jen návody, ne hotová služba. Tokeny Telegram botů a soukromá ID chatů do repozitáře neukládej.
