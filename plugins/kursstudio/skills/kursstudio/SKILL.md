---
name: kursstudio
description: Lag eller rediger kurs til Kursstudio fra lokale filer, bilder, lyd og video. Brukes når noen vil lage et kurs, hente et kursutkast, legge inn medier eller sende et kurs til Kursstudio.
---

# Kurs fra egen maskin

Et kurs er en mappe. Rediger filene med de vanlige verktøyene, og bruk
Kursstudio-verktøyene til å hente og sende.

1. **Nytt kurs:** Lag en mappe med `kurs.json`. **Eksisterende kurs:** Finn det
   med `list_courses`, og hent det med `pull_course` til en ny mappe.
2. Skriv tekstene, og lag mediene med verktøyene som finnes på maskinen, for
   eksempel FFmpeg eller HyperFrames. Legg ferdige filer i `media/`. Bare filer
   som ligger i kursmappen kan sendes.
3. Send med `push_course`, og gi brukeren lenken fra svaret. Kurset er et
   utkast. En redaktør må kontrollere og publisere det i Kursstudio.

Er brukeren ikke logget inn, kjør `log_in`, og vis lenken fra svaret. Kall så
`list_courses`, som venter til brukeren har trykket **Gi tilgang** i nettleseren.

`push_course` stopper hvis noen har endret kurset i Kursstudio i mellomtiden.
Hent da kurset til en ny mappe, flett inn de lokale endringene og send derfra.
Bruk bare `overwrite` når brukeren har sagt at lokale endringer kan forkastes.
La `.kursstudio.json` ligge. Den kobler mappen til utkastet. Slett den i en kopi
som skal bli et nytt kurs.

## Mappen

```text
mitt-kurs/
  kurs.json
  deler/velkommen.md
  media/film.mp4
  media/film.vtt
```

```json
{
  "title": "Bedre søvn",
  "goal": "Deltakeren kan forklare hva som påvirker søvnen.",
  "parts": [
    {
      "id": "velkommen",
      "kind": "article",
      "title": "Velkommen",
      "summary": "Hva kurset handler om",
      "bodyFile": "deler/velkommen.md"
    },
    {
      "id": "film",
      "kind": "video",
      "title": "Døgnrytmen",
      "summary": "En film på tre minutter",
      "bodyFile": "deler/film.md",
      "file": "media/film.mp4",
      "captionsFile": "media/film.vtt"
    },
    {
      "id": "sjekk",
      "kind": "quiz",
      "title": "Sjekk deg selv",
      "summary": "Ett spørsmål",
      "bodyFile": "deler/sjekk.md",
      "quiz": {
        "question": "Når bør du stå opp?",
        "options": ["Til samme tid hver dag", "Når du våkner"],
        "correct": 0,
        "feedback": "Fast tid styrker døgnrytmen."
      }
    }
  ]
}
```

Alle deler har `id`, `kind`, `title`, `summary` og `bodyFile`. Behold `id` når du
redigerer en del. Bruk bare feltene som står her.

| `kind` | Egne felt | `bodyFile` inneholder |
| --- | --- | --- |
| `article` | Ingen | Teksten |
| `video` | `file` (MP4 eller WebM, 128 MiB), `captionsFile` (WebVTT, 1 MiB) | Transkripsjon |
| `interactive` | `file` (én selvstendig HTML-fil, 16 MiB) | Tekstalternativ |
| `pdf` | `file` (16 MiB), eventuelt `filename` | Tekstalternativ |
| `quiz` | `quiz` som over, 2–8 ulike svar, `correct` teller fra 0 | Innledning |
| `worksheet` | `exercise`, se [oppgaver](#oppgaver-med-egne-svar) | Oppgavetekst |
| `reflection` | `exercise` med ett felt av typen `text` | Oppgavetekst |
| `sorting` | `sorting`, se [oppgaver](#oppgaver-med-egne-svar) | Oppgavetekst |
| `assessment` | `assessment` med `passPercent` (1–100) og `questions` (1–50, samme format som `quiz`) | Innledning |

Kursstudio viser overskrifter, punktlister, nummererte lister, **fet** og
*kursiv* i tekstene. Tabeller, lenker og bilder vises ikke. Bruk video, PDF eller
en interaktiv fil til slikt innhold. Svar i en interaktiv fil blir ikke lagret.

En quiz krever riktig svar. Med `"completion": "submitted"` på delen fullføres
den med hvilket som helst svar.

## Lange kurs

Del et langt kurs i temaer, moduler og leksjoner med `outline`, og sett `lesson`
på alle delene. Delene står i samme rekkefølge som leksjonene. Alle ID-er i
strukturen er ulike, og `minutes` er valgfritt. Hver leksjon må ha minst én del
før publisering.

```json
"outline": [
  {
    "id": "T1",
    "title": "Tema",
    "modules": [
      {
        "id": "M1",
        "title": "Modul",
        "lessons": [{ "id": "L1", "title": "Leksjon", "minutes": 8 }]
      }
    ]
  }
]
```

## Oppgaver med egne svar

Deltakeren svarer på alle feltene i et arbeidsark, ser kriteriene og
eksempelsvaret, og kan endre svaret før delen fullføres. Bare deltakeren ser
teksten i Kursstudio. Be om oppdiktede eller generelle svar.

```json
"exercise": {
  "fields": [
    { "id": "notat", "type": "text", "label": "Notat", "minLength": 15 },
    { "id": "type", "type": "checklist", "label": "Velg", "options": ["A", "B"] },
    { "id": "rad", "type": "columns", "label": "Kort 1", "columns": ["Fakta", "Tolkning"] }
  ],
  "criteria": ["Skiller fakta fra tolkning"],
  "example": "Et godt svar"
}
```

Et felt kan ha `help`. Sortering viser fasit og forklaring etter innsending:

```json
"sorting": {
  "categories": [{ "id": "lov", "label": "Lov" }, { "id": "rutine", "label": "Rutine" }],
  "items": [
    { "id": "kort-1", "label": "Arbeidsmiljøloven", "category": "lov", "feedback": "Loven er bindende." }
  ]
}
```

## Grenser

Et kurs kan ha 500 deler, 200 tegn i titler, 500 i `goal` og `summary`, 24 576 i hver
tekst. Alle deler må ha tekst før kurset kan publiseres. Ingress kreves i kurs
uten `outline`.

Kurskortet er valgfritt. Send alle tekstfeltene når du bruker det:

```json
"presentation": {
  "style": "night",
  "summary": "Omtale, høyst 180 tegn",
  "audience": "Målgruppe, høyst 65 tegn",
  "time": "Ca. 20 minutter",
  "sender": "Kursredaksjonen",
  "invitation": "Invitasjon, høyst 500 tegn",
  "imageFile": "media/forside.jpg"
}
```

`style` er `night`, `dawn` eller `ocean`. Bildet må være JPEG, høyst 2 MiB og
2048 × 2048 piksler. Kursstudio beskjærer det til 840:278.

## Innhold

- Bruk kildene brukeren har gitt. Si fra når noe er antatt eller mangler kilde.
- Lag undertekster og transkripsjon fra den faktiske lyden, og se gjennom dem.
- Hold personopplysninger, pasientdata og hemmeligheter utenfor kurset.
