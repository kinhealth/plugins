# Plugins fra Kin

Her finner du plugins som kobler Claude Code og Codex til tjenestene fra Kin. Med
dem kan du arbeide med egne filer og verktøy på egen maskin og sende resultatet
til tjenesten.

Repoet er åpent, slik at alle kan installere pluginene og se hva de gjør. For å
bruke en plugin trenger du også en konto i tjenesten den kobler til.

| Plugin | Hva du kan gjøre | Du trenger |
| --- | --- | --- |
| [Kursstudio](plugins/kursstudio/README.md) | Lage kurs fra egne notater, bilder og filmer, og sende dem til Kursstudio som utkast | Tilgang til et arbeidsområde i [Kursstudio](https://kurs.kinhelse.no) |

## Installer

Legg til kilden én gang, og installer pluginen du vil ha.

**Claude Code**

~~~sh
claude plugin marketplace add kinhealth/plugins
claude plugin install kursstudio@kinhealth
~~~

**Codex**

~~~sh
codex plugin marketplace add kinhealth/plugins
codex plugin add kursstudio@kinhealth
~~~

Start en ny samtale etterpå. Første gang du bruker Kursstudio-pluginen, logger du
inn i nettleseren.

## Oppdater

**Claude Code**

~~~sh
claude plugin marketplace update kinhealth
claude plugin update kursstudio@kinhealth
~~~

**Codex**

~~~sh
codex plugin marketplace upgrade kinhealth
codex plugin add kursstudio@kinhealth
~~~

## Feil og forslag

Opprett en [sak på GitHub](https://github.com/kinhealth/plugins/issues). Alt du
skriver der, er offentlig. Ikke legg ved nøkler, personopplysninger eller
upublisert kursinnhold.

Pluginene bygges et annet sted og kopieres hit. Beskriv derfor endringen du
ønsker i en sak i stedet for å endre `server.js`.

## Lisens

[MIT](LICENSE). Pakker fra andre følger sine egne lisenser, som ligger sammen med
hver plugin.
