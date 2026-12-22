# Kursstudio i Claude Code og Codex

Lag kurs på egen maskin, med lokale kilder, bilder og videoverktøy, og send dem
til [Kursstudio](https://kurs.kinhelse.no) som utkast. Pluginen kan ikke
publisere. Det gjør en redaktør i Kursstudio.

## Kom i gang

Du trenger Node 20 eller nyere og tilgang som forfatter, redaktør, administrator
eller eier i et arbeidsområde i Kursstudio.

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

Start en ny samtale og skriv for eksempel «Lag et kort kurs om søvn fra
notatene i denne mappen, med filmen i `opptak/`, og send det til Kursstudio».

## Logg inn

Første gang åpner agenten Kursstudio i nettleseren. Logg inn som vanlig, velg
arbeidsområde og trykk **Gi tilgang**. Gå så tilbake til samtalen.

Innloggingen gjelder både Claude Code og Codex på maskinen. Skriv «logg inn i
Kursstudio på nytt» for å bytte arbeidsområde.

Pluginen kan lese og endre alle kursutkast i arbeidsområdet. Den kan ikke
publisere, se deltakere eller åpne andre områder. Tilgangen følger rollen din og
slutter å virke når du ikke lenger kan redigere kurs. En administrator kan
fjerne den under **Tilganger → Appkoblinger**. Bruk det hvis maskinen kommer på
avveie. Nøkkelen ligger i `~/.config/kursstudio/credentials.json`, som bare
brukeren din kan lese på macOS og Linux.

**Uten nettleser på samme maskin**, for eksempel over SSH, lager en administrator
en nøkkel under **Tilganger → Appkoblinger → Opprett appkobling → Kursutkast fra
Claude Code eller Codex**. Sett den i miljøvariabelen `KURSSTUDIO_KEY`. Codex kan
lese den fra `~/.codex/.env`.

For en annen installasjon enn `https://kurs.kinhelse.no` legger du til
`--config url=https://adressen` når du installerer i Claude Code. Du kan også
endre adressen i plugininnstillingene. I Codex setter du `KURSSTUDIO_URL`.

## Slik virker det

| Verktøy | Virkning |
| --- | --- |
| `log_in` | Åpner innloggingen i nettleseren |
| `list_courses` | Viser kursutkastene i arbeidsområdet |
| `pull_course` | Henter et utkast til en mappe med `kurs.json`, Markdown og mediefiler |
| `push_course` | Laster opp nye filer og oppretter eller oppdaterer utkastet |

[Ferdigheten](skills/kursstudio/SKILL.md) beskriver mappeformatet for agenten.

- Har noen endret utkastet i Kursstudio siden sist, stopper `push_course` uten å
  overskrive noe.
- Bare filer i kursmappen kan sendes. Filer Kursstudio allerede har, sendes ikke
  på nytt.

`server.js` er bygget kode. Den inneholder pakkene i
[THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
