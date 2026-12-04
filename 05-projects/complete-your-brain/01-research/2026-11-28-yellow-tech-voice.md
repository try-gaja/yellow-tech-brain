---
status: emergent
scope: company
description: "Yellow Tech voice evidence from 27 public sources"
last-reviewed: 2026-11-28
tags: [research, onboarding]
related: []
---

# Yellow Tech, voice from public sources

Fetched 2026-11-28, 27 sources. Read in the order of the voice variant: the site copy (raw HTML by `curl`, 11 pages), the visual identity (press kit page, its 4 SVG logos, the two compiled stylesheets, the scraper's branding read as cross-check), then LinkedIn (company page and founder's activity page, read in a signed-in browser, sorted "Principali" for the company, "Tutta l'attività" for the founder), YouTube (browser), the Substack archive. Relative ages on LinkedIn ("2 mesi fa") are as displayed on 2026-11-28 and are approximate to the month. The founding, headcount and client-count conflicts are in the company file and not repeated. No ad-library copy exists in `01-research/` (the narrative variant has not run), so none is quoted.

## 02-wiki/01-product-marketing/01-context/03-brand/brand-guidelines.md

Logo
- Press kit offers 4 logos, each in SVG and PNG: "Logo esteso" (on light), "Logo esteso, bianco" (on dark), "Solo marchio" (on light), "Solo marchio, bianco" (on dark) · said · https://yellowtech.it/press-kit
- File URLs: `/press-kit/yellowtech-logo-on-light.svg`, `-logo-on-dark.svg`, `-mark-on-light.svg`, `-mark-on-dark.svg`, and the same four as `.png` · observed · https://yellowtech.it/press-kit (the 4 SVG downloaded; the PNG not downloaded)
- Colours inside the logo files themselves: logo-on-light carries `#080700` and `#FFEA5F`; mark-on-light the same two (two uses each); logo-on-dark and mark-on-dark carry `#FAFAF9` only (one use each) · observed · the four SVG files above
- Header and home logo files differ from the kit: `/logo/logo-dark.svg`, `/logo/logo-mark-yellow-dark.svg`, `/logo/logo-wordmark-white.svg`, `/logo/logo-yellow-white-text.svg`; the scraper's branding read returns `/logo/logo-white.svg` as the logo · observed · https://yellowtech.it/press-kit ; https://yellowtech.it/ (scraper, branding)
- Usage rules, whole: "Scrivi il nome come «Yellow Tech», due parole"; "Usa i file originali, così come sono"; "Scegli la versione in base al fondo: la scura sul chiaro, la chiara sullo scuro"; "Preferisci l'SVG, che resta nitido a qualsiasi misura"; "Non cambiare i colori, nemmeno per farlo stare in una tavolozza"; "Non deformarlo, ruotarlo o ritagliarlo"; "Non aggiungere ombre, contorni, sfumature o effetti"; "Non ricomporre marchio e testo, né cambiarne le proporzioni"; "Non appoggiarlo su foto affollate o su colori che non danno contrasto" · said · https://yellowtech.it/press-kit
- Clear space "x = metà dell'altezza del marchio"; minimum size "Su schermo 24 px di altezza, in stampa 8 mm" · said · https://yellowtech.it/press-kit

Colours (what the press kit says, what the stylesheet uses, what the logo file carries)

| Name in the kit | Hex in the kit | Kit's rule, verbatim | Stylesheet (2 compiled files, hex count) | Logo file |
|---|---|---|---|---|
| Indaco | #2C1AE2 | "Per far notare un dettaglio: una parola, un'icona, una linea. Non come fondo." | 50 uses, token `--blue-light:#2c1ae2`; its darker state `#2121A3` 10 uses, token `--blue:#2121a3`, also the page's `theme-color` | not in any logo file |
| Giallo | #FFEB5F | "Solo sul bottone principale o su una parola da far risaltare. Mai come fondo." | 5 uses, token `--yellow:#ffeb5f`; `#FFE53A` 2 uses | `#FFEA5F` in the two on-light files (one level off from the kit's value) |
| Nero | #101014 | "Il nero del marchio, da usare poco. Per un fondo scuro scegli il blu notte." | 2 uses; `#05070F` 6 uses, `#15151C` 2 | `#080700` (not the kit's value) |
| Blu notte | #0A1628 | "Per i testi e per i fondi scuri. Usalo al posto del nero puro." | 65 uses, the most repeated value, token `--color-bg-dark:#0a1628`; also hardcoded in the home HTML as `text-[#0a1628]` 117 times and `bg-[#0a1628]` 97 times | not in any logo file |
| Bianco | #FFFFFF | "Il fondo di base. Un riquadro bianco su fondo bianco vuole un bordo." | white and `#FAFAF9`/`#F8FAFC`/`#F6F9FC` greys | `#FAFAF9` in the two on-dark files |

- Other repeated stylesheet values, not in the kit: `#546178` 16 uses (token `--color-text-muted`), `#E6EAF0` 15 (`--color-bg-inset`), `#F6F9FC` 12, `#98B0FD` 10, `#EEF2F7` 8, `#8896A6` 8 (`--color-text-dimmed`), `#B91C1C` 8, `#C2D0FA` 6, `#6C8BFF` 6 · observed · https://yellowtech.it/_next/static/immutable/chunks/3594942si0ca3.css (and 1y9z-2_14kaoq.css)
- The scraper's branding read on the home page, as returned: primary `#FFEB5F`, secondary `#0A1628`, accent `#FFEB5F`, background `#FFFFFF`, textPrimary `#0A1628`, link `#2C1AE2`; button primary background `#FFEB5F`, text `#000000`; secondary button text `#2C1AE2`, border `#C2D0FA`; border radius 24px; framework "tailwind"; confidence 0.88 · observed · https://yellowtech.it/ (scraper, branding). It agrees with the stylesheet on every colour it returned.
- Design system: the site is built with Tailwind utilities (default `--color-red-*` scale present) with custom brand tokens (`--blue`, `--blue-light`, `--yellow`, `--color-bg-dark`, `--color-text-muted`, `--font-display`, `--font-body`); no public UI kit's token block. The brand colour is also hardcoded as arbitrary utilities (`text-[#2c1ae2]` 50 times, `bg-[#2c1ae2]` 6) beside the tokens · observed · https://yellowtech.it/ and the stylesheet above

Typefaces
- "Manrope scrive tutti i titoli, da quello di copertina ai titoletti." weights listed in the kit: "Medium Semibold"; "Figtree scrive tutto il resto: paragrafi, elenchi, etichette, pulsanti e didascalie." weights listed: "Regular Medium Semibold"; "Due caratteri, ognuno con il suo compito, e non si scambiano di posto. Sono entrambi gratuiti e si scaricano da Google Fonts." · said · https://yellowtech.it/press-kit
- Stylesheet `@font-face`: Manrope 400, 500, 600, 700, 800 (30 face blocks); Figtree 400, 500, 600 (6 blocks); `--font-display: Manrope`, `--font-body: Figtree`, both `font-display:swap`, loaded as self-hosted woff2 · observed · https://yellowtech.it/_next/static/immutable/chunks/1y9z-2_14kaoq.css
- Scraper branding: heading Manrope, body Figtree, h1 108px, h2 56px · observed · https://yellowtech.it/ (scraper, branding)

Do and do not (the kit's own)
- "Sì": the five usage rules above; "No": the five prohibitions above · said · https://yellowtech.it/press-kit

Voice principles (observed on the site copy, whole sentences)
- Buyer addressed with "tu", company with "noi": "Hai processi ripetitivi che assorbono ore di lavoro manuale? Partiamo da come lavori oggi e ti diciamo cosa si può automatizzare e con che priorità." · said · https://yellowtech.it/ai-factory
- The company sets a limit: "Non vedi il tuo settore? Non preoccuparti, la soluzione la troviamo insieme." · said · https://yellowtech.it/settori ; "Raccontaci come lavorate oggi. Da lì capiamo insieme dove l'AI ha senso e dove no." · said · https://yellowtech.it/clienti
- The careers page writes in English first, with an emoji: "We 💛 AI, do you?" and then Italian: "Aiutiamo le aziende a comprendere e adottare l'intelligenza artificiale." · said · https://yellowtech.it/lavora-con-noi
- On LinkedIn the company page uses exclamation marks, emojis and English headlines that the site does not use: "Can't wait for this one! 👀🚀", "We're giving away 10 tickets to Wave by Vento ! 🔥", "Chiudiamo alla grande!", "Novità in arrivo!", "Benvenuto a bordo Michele Salvini 💛" · said · https://www.linkedin.com/posts/yellow-tech-ai_cant-wait-for-this-one-activity-7491749465607921664-6kHI ; https://www.linkedin.com/posts/yellow-tech-ai_were-giving-away-10-tickets-to-wave-by-vento-activity-7505883169351516160-RbfC ; https://www.linkedin.com/posts/yellow-tech-ai_benvenuto-a-bordo-michele-salvini-activity-7506690220570992640-QPYD ; https://www.linkedin.com/company/yellow-tech-ai/posts/ (browser)
- The founder writes in the first person singular and admits a limit: "In Yellow Tech abbiamo limitato l'uso dell'AI. Fa strano anche dirlo. Siamo un'azienda che fa AI, e io ne ho sempre raccontato i benefici." · said · https://www.linkedin.com/in/apisante/recent-activity/all/ (browser)

Checklist before publishing: not found on any surface (no editorial checklist published). Not found: a banned-words list or a style guide beyond the press kit.

## 02-wiki/01-product-marketing/01-context/01-messaging/taglines.md

Main tagline: "The AI Transformation Company" (home h1 and the header of every page; LinkedIn name "Yellow Tech - The AI Transformation Company") · said · https://yellowtech.it/ ; https://www.linkedin.com/company/yellow-tech-ai/posts/ (browser)

Public phrase
- LinkedIn company tagline: "Guidiamo L'Italia Nel Futuro Attraverso la Trasformazione AI" · observed · https://www.linkedin.com/company/yellow-tech-ai (from the company file, data-provider record of 2026-11-12)
- Founder's LinkedIn headline: "CEO @ Yellow Tech, the AI Transformation Company" · observed · https://www.linkedin.com/in/apisante/recent-activity/all/ (browser)
- Substack bio: "Aiutiamo le aziende a integrare l'AI nei loro processi" · said · https://substack.com/@yellowtech
- YouTube channel description: "Ogni settimana nuovi contenuti a tema AI, tra novità del mese, tutorial pratici e interviste alle voci più rilevanti del settore." · said · https://www.youtube.com/@YellowTech_AI (scraper metadata)
- Meta description of the home page: "Yellow Tech è la AI transformation company di Milano che aiuta le aziende italiane ad adottare l'intelligenza artificiale." · said · https://yellowtech.it/

Website headlines (headline as published, the line under it as published, read on 2026-11-28)

| Page | Headline | Under the headline |
|---|---|---|
| Home, `/` | The AI Transformation Company | Formiamo i dipendenti all'uso dell'AI e costruiamo sistemi AI che automatizzano i processi aziendali. |
| AI Academy, `/ai-academy` | Formiamo le persone a lavorare con l'AI | Assessment, formazione, AI Policy, laboratori operativi, hackathon interni: Yellow Tech costruisce programmi di adozione dell'AI che portano l'intelligenza artificiale nelle competenze di tutta l'organizzazione. |
| AI Factory, `/ai-factory` | Agenti AI integrati nei processi aziendali | Progettiamo, sviluppiamo e gestiamo agenti AI specializzati su aree ad alto impatto. |
| Settori, `/settori` | Trasformazione AI in ogni settore | Ogni programma è calibrato sulle specificità del settore, sulle funzioni coinvolte e sul livello di maturità digitale. |
| Clienti, `/clienti` | Le storie dei nostri clienti | (no line under the headline; meta description: "Le storie dei clienti Yellow Tech: sfide, soluzioni e risultati reali di chi ha adottato l'AI con noi. Formazione AI e sviluppo di agenti AI per aziende italiane.") |
| Chi siamo, `/chi-siamo` | Yellow Tech accelera l'adozione dell'AI nelle aziende italiane | (no line under the headline; meta description: "Attivi dal 2023, quaranta persone specializzate solo in intelligenza artificiale. La nostra missione, i numeri, le iniziative che abbiamo fondato e i partner con cui lavoriamo.") |
| Lavora con noi, `/lavora-con-noi` | We 💛 AI, do you? | Aiutiamo le aziende a comprendere e adottare l'intelligenza artificiale. (the line sits under the first h2 "Risolvi problemi complessi insieme a un team di talenti") |
| Contattaci, `/contattaci` | The AI Transformation Company | Formiamo i dipendenti all'uso dell'AI e costruiamo sistemi AI che automatizzano i processi aziendali. (form heading: "Raccontaci la tua organizzazione e le tue esigenze") |
| AI policy, `/ai-policy-aziendale` | AI policy aziendale e AI Act: regole chiare per usare l'AI in azienda | Yellow Tech scrive con l'azienda la sua AI policy: quali strumenti si usano, quali dati non si inseriscono, chi approva un uso nuovo. Forma il personale come chiede l'articolo 4 dell'AI Act e sviluppa agenti AI con supervisione umana. |
| Guide, `/guida` | Guide AI per aziende | (no line; label "Categoria" follows) |
| Blog, `/blog` | Traiettorie | Questo è uno spazio per esplorare come l'AI può trasformare l'Italia, e per non perdersi le principali traiettorie dell'innovazione. |
| Press kit, `/press-kit` | Press kit | Ogni versione è disponibile in SVG, che è il formato da usare ovunque si possa, e in PNG a fondo trasparente per quando l'SVG non è accettato. |

Section headers and calls to action of the home page, in order: "Cosa facciamo" (Persone / AI Academy, Processi / AI Factory); "I risultati che si ottengono" (92 % "Tempo risparmiato sui task manuali."); "Come lo facciamo" ("Analizziamo i processi in essere, per ripensarli alla radice."); "Quando il freno sono le competenze" / "Quando il freno è il processo"; "La strategia di una consulenza, alla velocità di un software"; "Oltre 100 delle aziende più ambiziose ci hanno già scelto per accelerare il loro business con l'AI"; "Trasformiamo gli obiettivi dei nostri clienti in risultati tangibili"; "Collaboriamo con i player tecnologici più rilevanti del mondo AI"; "Vuoi capire come l'AI può aiutare la tua azienda?" with "Parliamone. 100+ organizzazioni italiane si sono già affidate a Yellow Tech per la trasformazione AI."; "Il nostro canale YouTube". Buttons: "Contattaci" (3 times), "Scopri i servizi", "Scopri le storie" · said · https://yellowtech.it/

Other headlines by page (h2, verbatim): AI Academy "Partiamo dall'AI Maturity Assessment", "AI Academy Platform", "Costruiamo il tuo percorso su misura" ("Raccontaci come lavora il tuo team oggi. Da lì capiamo insieme come strutturare il percorso più adatto."); AI Factory "Cinque famiglie per le funzioni e agenti su misura per il core business", "Dove creano più valore", "SuperAgent: la piattaforma per osservare, monitorare e governare gli agenti", "Come lavoriamo"; Chi siamo "Lo facciamo in due modi", "Stiamo contribuendo a costruire l'ecosistema AI italiano", "Ora parliamo della tua azienda"; Clienti "Pronto a iniziare?" ("Raccontaci come lavorate oggi. Da lì capiamo insieme dove l'AI ha senso e dove no."); Careers "Due parole dal CEO", "Non stiamo mai fermi", "Talento e impatto contano più dell'esperienza", "Domande frequenti", "Processo di selezione", "Posizioni aperte" · said · the pages above

Page titles (title tag): home "Yellow Tech - Consulenza AI per aziende italiane"; AI Academy "AI Academy - Formazione AI per le aziende | Yellow Tech"; AI Factory "AI Factory - Agenti AI per le aziende | Yellow Tech"; Chi siamo "Chi siamo - AI transformation company a Milano | Yellow Tech"; Contattaci "Contattaci - Parliamo del tuo progetto AI | Yellow Tech" · said · the pages above

## 02-wiki/02-demand-generation/01-context/04-content/pillars.md

Company LinkedIn page, 30 items in the window (items displayed 3 days to 3 months old, sort "Principali", 9,724 followers; the page also lists posts by partner pages under "Ecco a cosa ha collaborato Yellow Tech", e.g. Wave by Vento, 22,576 followers). Hooks, the first sentence as published (cut where the page cut it):
- 3 days: "Siamo stati a Cosio Valtellino, nella sede di Autotorino, per una nuova giornata di formazione con gli AI Ambassador." (video; "Quattro ore in aula, in cui ognuno ha provato gli strumenti sul proprio lavoro e ha costruito una skill da usare dal giorno dopo.") · said · https://www.linkedin.com/company/yellow-tech-ai/posts/ (browser)
- 4 days: "Uno dei modi in cui l'AI può essere più utile oggi è integrarla nei flussi di lavoro quotidiani, per eliminare le parti noiose e ripetitive." (video, Claude connected to Excel, "In questo video Andrea ti mostra un caso pratico👇🏻") · said · same URL
- 1 week: "🔬L'AI sta avendo impatto anche nella ricerca scientifica? Fin dove può arrivare?" (the new issue of Traiettorie) · said · same URL
- 2 weeks: "La nostra rete di partnership si allarga ancora: Yellow Tech entra nel Google Cloud Partner Network." · said · same URL
- 2 weeks: "Per i suoi primi libri Alec Ross aveva quattro ricercatori con lauree avanzate." (video, interview) · said · same URL
- about 1 month: "Che giornata incredibile la finale dell'Italian Hackathon League 🔥"; "La domanda che ci viene fatta più spesso è: "So che dovrei integrare l…" (video); "C'è un modo facile e uno efficace di adottare l'AI in azienda." (video); "L'AI può supportare e automatizzare processi anche in ambito HR."; "Oggi non parliamo di Yellow Tech. Oggi vogliamo raccontarvi una storia"; "Una AI policy stabilisce come tutte le persone di un'azienda possono usare l'intelligenza artificiale" · said · same URL
- 2 months: "Finalmente posso raccontare un progetto a cui lavoriamo da mesi"; "Abbiamo portato la formazione AI dentro Fastweb + Vodafone."; "Il settore immobiliare non è tradizionalmente il primo che viene in mente"; "Chiudiamo alla grande! OpenAI sarà partner tecnologico AI della finale"; "Il 15 settembre ti portiamo dentro il mondo di Claude 🚀"; "We just doubled the prize pool. 🔥"; "We're giving away 10 tickets to Wave by Vento !" (2026-09-16) · said · same URL
- 3 months (some may predate 2026-08-28): "Yellow Tech è OpenAI Select Partner, dentro l'OpenAI Partner Network."; "5/5: il voto più alto mai preso da una formazione Yellow Tech. 🤯"; "Can't wait for this one! 👀🚀" (2026-08-08); "Un progetto da sviluppare, un prototipo da mettere alla prova o …" · said · same URL
- A recurring opening, one sentence, five or more times: "Novità in arrivo!" followed by a named client and its sector, with K-FLEX ("leader mondiale nelle soluzioni per il c…"), arena ("specializzata in abbigliamento per il nuoto"), Schneider Electric, SAVE S.p.A ("che dal 1987 opera…") · said · same URL

Subjects that recur on the company page, counted over the 30 items (a post can sit in one group only; counts are ours and approximate):
- Clients and training days as proof (Autotorino AI Ambassadors, Fastweb + Vodafone, the "Novità in arrivo!" client announcements, "5/5", real estate and HR cases): about 10
- Italian Hackathon League and Wave by Vento (final, ticket giveaway, prize pool, OpenAI as technology partner, Cursor, "Can't wait for this one!"): about 7
- Partnerships (Google Cloud Partner Network, OpenAI Select Partner, Claude event of 15 September): about 3
- Traiettorie issues and interviews (scientific research, Alec Ross): about 3
- How to adopt AI and AI policy (easy and effective way, the most asked question, "Una AI policy stabilisce…", HR automation): about 4
- Tutorials in video (Claude connected to Excel): 1
- People: a new hire, "Benvenuto a bordo Michele Salvini 💛 … nuovo Head of AI Engineering" (2026-09-18) · said · https://www.linkedin.com/posts/yellow-tech-ai_benvenuto-a-bordo-michele-salvini-activity-7506690220570992640-QPYD

Does the company page write or only reshare: it writes its own posts (all of the above under the page's name) and the feed also lists posts of partner pages in which it is named (the "Ecco a cosa ha collaborato" block and "Segui" items) · observed · https://www.linkedin.com/company/yellow-tech-ai/posts/ (browser)

Founder's own LinkedIn posts, Antonio Pisante, "CEO @ Yellow Tech, the AI Transformation Company", 10,929 followers; 9 posts in the last three months (1 more at "4 mesi", outside the window), listed with the age as displayed:
- 2 weeks: "Sabato abbiamo pubblicato l'intervista ad Alec Ross, e c'è una sua frase che mi gira in testa da giorni." with the quote "Le aziende più impressionanti hanno sangue freddo: la disciplina di investire nelle cose importanti ma non urgenti." · said · https://www.linkedin.com/in/apisante/recent-activity/all/ (browser)
- 1 month (2026-10-14): "Lanciamo oggi tre nuovi servizi per Yellow Tech" · said · https://it.linkedin.com/posts/apisante_lanciamo-oggi-tre-nuovi-servizi-per-yellow-activity-7516032995682861056-8RUU
- 1 month: "In Yellow Tech abbiamo limitato l'uso dell'AI. Fa strano anche dirlo." ("Per capirlo ho mappato più di 50 casi d'uso. Risultato: l'AI va bene per tutto (leggere, cercare, analizzare, fare brainstorming), tranne alcuni casi di scrittura, di testi e di codice.") · said · browser URL above
- 2 months: "Regaliamo 10 accessi alla finale dell'Italian Hackathon League, e 10 pass per Wave by Vento." (the same giveaway posted a second time as "10 free pass per finale dell'Italian Hackathon League…") · said · browser URL above
- 2 months (2026-09-18): "Da questa settimana abbiamo un nuovo Head of AI Engineering!" · said · browser URL above
- 3 months, three posts on one trip: "Sono stato due settimane in Cina a guardare da vicino la loro AI." ("Torno con una convinzione precisa su cosa è reale e cosa è hype. L'ho messa tutta in un video"), "Questo agosto sono partito per la Cina con due domande in t…", "Sono in Cina a incontrare i lab e le aziende AI. Oggi ho in…" · said · browser URL above
- Outside the window, 4 months: "Siamo appena tornati dal nostro retreat aziendale sul Lago…" and a post opening "SpaceX sta entrand…" · said · browser URL above

Subjects the founder returns to over the window, counted over the 9: AI in China and what is real against hype (3); what the company launches or gives away (the three services, the hackathon passes twice: 3); a rule he set for how the company uses AI itself (1); a hire (1); the interview with Alec Ross, framed on the Italian company that postpones AI (1). Formats: text posts with a video attached for the China post; every opening is a first-person sentence, no list opening seen · observed · browser URL above

Who publishes and as what: the founder speaks as himself ("io", "Sono stato", "ho mappato"); the company page speaks as "noi" and carries a named colleague only in video ("Andrea ti mostra un caso pratico"); the Substack issue of 2026-10-13 is signed "Questo numero è a firma di Antonio Pisante, founder e CEO di Yellow Tech" · said · https://yellowtech.substack.com/p/come-abbiamo-limitato-luso-dellai . Colleagues named on the careers page and in posts: Head of AI Engineering (Michele Salvini), AI Education Lead, Head of AI Adoption, Head of Operations and People (from the company file) · said · LinkedIn post above ; https://yellowtech.it/lavora-con-noi

Rhythm
- Founder: 9 posts in about 13 weeks, roughly 3 a month, uneven: three in the last two weeks of August and the first of September (the China trip), three in the second half of September (giveaway, hire, free pass), two in October (the launch on 2026-10-14, the AI-use rule), one in mid-November; nothing seen in the last 10 days · observed · browser URL above
- Company page: five posts in the last two weeks (3 days, 4 days, 1 week, 2 weeks, 2 weeks), about 2 a week, with video in the two newest; in September a burst for the hackathon final (giveaway, prize pool, OpenAI as partner) · observed · https://www.linkedin.com/company/yellow-tech-ai/posts/
- Series seen: "Novità in arrivo!" (client announcements), Traiettorie issues, the Italian Hackathon League stages; the YouTube news show "AI News for {month} {year}" (see the YouTube lines below) · observed

## 02-wiki/02-demand-generation/01-context/04-content/subtopics.md

Recurring angles inside the groups above, as the posts and issues state them (titles verbatim):
- Adoption, how a company does it: "Come le aziende italiane stanno adottando l'AI: il framework a 4 fasi" (2025-12-09), "C'è un modo facile e uno efficace di adottare l'AI in azienda" (LinkedIn), "La domanda che ci viene fatta più spesso è…" (LinkedIn), "Il percorso di AI adoption per aziende" (YouTube) · said
- Data and rules inside the company: "Come si scrive una AI policy fatta bene" (2026-10-27), "Smetti di usare la tua AI personale al lavoro" (2026-06-26), "How to Protect Corporate Data in the AI Era with Marco Ottolini" (YouTube), "Come abbiamo limitato l'uso dell'AI in Yellow Tech" (2026-10-13) · said
- Agents: "Tutto quello che devi sapere sugli agenti AI" (2026-06-12), "L'AI ora prende il controllo del tuo computer" (2026-03-31), "A Complete Guide to Coding Agents (ClaudeCode, Codex)" (YouTube) · said
- The world of the labs and big tech, read for the Italian company: "Guida alle AI cinesi" (2026-08-31), "Il piano dei Big Labs per portare l'AI in azienda" (2026-05-21), "Le Big Tech alzano un muro da 300 miliardi. Che ruolo gioca l'Europa?" (2025-12-22) · said
- Tools shown in use: "Claude connected to Excel" (LinkedIn video), "Google Workspace Studio: The AI agent that sorts your emails automatically (no code)", "Incredible presentations with AI", "How to connect AI to all your tools" (YouTube) · said
- Hackathons and builders: Italian Hackathon League stages, "Lovable Vibe Coding Hackathon" (YouTube), the final at Wave by Vento · said
- Sources: https://yellowtech.substack.com/api/v1/archive ; https://www.youtube.com/@YellowTech_AI/videos ; https://www.linkedin.com/company/yellow-tech-ai/posts/ (browser)

Traiettorie, the Substack and blog, 19 issues from 2025-11-06 to 2026-11-16, 151 subscribers · observed · https://substack.com/@yellowtech ; https://yellowtech.substack.com/api/v1/archive. Title and subtitle as published:
- 2026-11-16 "Come l'AI sta trasformando la scoperta scientifica": "Dove l'AI accelera la scienza, quali limiti incontra e quale ruolo resta a chi fa ricerca."
- 2026-10-27 "Come si scrive una AI policy fatta bene": "Cos'è, perché serve e le quattro fasi per scriverla, partendo dai dati."
- 2026-10-13 "Come abbiamo limitato l'uso dell'AI in Yellow Tech": "In Yellow Tech abbiamo limitato l'uso dell'AI nella scrittura. Perché, e il framework con cui ora decidiamo testo per testo."
- 2026-09-11 "A che punto sono davvero i robot umanoidi": "Siamo entrati nelle fabbriche cinesi che costruiscono la gran parte degli umanoidi del mondo. Questo è quello che devi sapere."
- 2026-08-31 "Guida alle AI cinesi": "Siamo entrati in 25 aziende tech cinesi: questo è tutto quello che devi sapere e i laboratori che devi conoscere."
- 2026-07-08 "La metamorfosi di SpaceX: dai razzi all'intelligenza artificiale"
- 2026-06-26 "Smetti di usare la tua AI personale al lavoro"
- 2026-06-12 "Tutto quello che devi sapere sugli agenti AI"
- 2026-05-21 "Il piano dei Big Labs per portare l'AI in azienda"
- 2026-05-07 "Cosa c'è dietro il processo Musk - OpenAI"
- 2026-04-30 "Dentro lo scontro tra Anthropic e il Pentagono"
- 2026-04-16 "L'AI ora trova ogni falla nascosta nei software che usi tutti i giorni"
- 2026-03-31 "L'AI ora prende il controllo del tuo computer"
- 2026-02-12 "L'illusione della calma: il nuovo "Febbraio 2020" dell'AI"
- 2026-01-28 "Il soffitto di cristallo dell'IA: perché la corsa all'infinito potrebbe aver trovato il suo primo muro"
- 2026-01-08 "L'era dei fan-registi è iniziata: l'AI cambia il cinema e Disney apre le sue porte"
- 2025-12-22 "Le Big Tech alzano un muro da 300 miliardi. Che ruolo gioca l'Europa?"
- 2025-12-09 "Come le aziende italiane stanno adottando l'AI: il framework a 4 fasi"
- 2025-11-06 "AI in deflazione: costi in calo, performance in crescita"
- Cadence: 19 issues in about 12.5 months, about every 2 to 3 weeks; the last gap is 20 days (2026-10-27 to 2026-11-16) · observed

YouTube channel "Yellow Tech" (@YellowTech_AI), 18.8K subscribers, 68 videos, tabs Home, Videos, Shorts, Podcasts, Playlists; titles read in the browser (displayed in English, the browser's language; ages as displayed) · observed · https://www.youtube.com/@YellowTech_AI/videos:
- 2 weeks, 1:00:56 "Jensen Huang leaves NVIDIA: what happened" (410 views); 3 weeks, 57:30 "With AI, Italian quality wins again | Alec Ross" (1.1K); 1 month "You can throw away Photoshop, Word, and all other applications" (1.2K); 1 month "The New Era of Trump's Super Intelligence" (388); 2 months "GPT-6 Astra, Opus 5.5 and the dangers of superintelligence" (735); 3 months 57:09 "We got into 25 Chinese tech companies: here is everything you need to know" (8.1K)
- Earlier: "How to connect AI to all your tools" (4 months, 241), "Google Workspace Studio: The AI agent that sorts your emails automatically (no code)" (545), "Datacenters in space: the new AI race with Emilio Cozzi" (4.5K), "Incredible presentations with AI", "The History of AI: From ChatGPT to Today", "A Brief History of Artificial Intelligence", "How AI is changing the way we study and work with Carlotta Reviglio of OpenAI" (24K, 5 months, the most viewed), "Designing and generating images has never been easier | May AI News" (2K), "Lawyering will never be the same again with Martina Domenicali." (6.6K), "AI has begun to improve itself | AI News for April 2026", "How to Protect Corporate Data in the AI Era with Marco Ottolini" (4.3K), "AI Now Uses Your Computer for You | AI News for March 2026" (5.2K), "How to REDISTRIBUTE WEALTH in the AI era: UNIVERSAL BASIC INCOME with Alessandro Tommasi" (4K), "A Complete Guide to Coding Agents (ClaudeCode, Codex) with Serenis CPO Carlo Alberto Gaetaniello" (7.9K), "Claude Code changes everything! GPT 5.3, Opus 4.6 and February's AI news" (2.9K), "The new era of AI agents: OpenClaw, rentahuman, agentic stock trading, and security risks" (3.8K), "Novità AI gennaio 2026: Claude Code, Clawdbot, Ralph, AGI e letture consigliate" (199), "Lovable Vibe Coding Hackathon" (167, 1 year), "Yellow Tech @ Forbes AI Summit" (88), "Il percorso di AI adoption per aziende" (94)
- Format: weekly hour-long shows (57 to 63 minutes) on AI news and interviews with named guests, short tutorials of 2 to 18 minutes; a monthly "AI News for {month}" show · observed

## 02-wiki/02-demand-generation/01-context/04-content/funnel.md

What each surface asks the reader to do, and what the company gives away
- Site, every page: "Contattaci" and the 3-step form; copy of the ask, in two wordings: "Raccontaci come lavora la tua organizzazione oggi. Da lì ti diciamo dove l'AI ha senso, e da dove partiremmo." (chi-siamo) and "Raccontaci come lavorate oggi. Da lì capiamo insieme dove l'AI ha senso e dove no." (clienti, contattaci) and "Vuoi capire come l'AI può aiutare la tua azienda? Parliamone." (home, guida) · said · https://yellowtech.it/chi-siamo ; https://yellowtech.it/clienti ; https://yellowtech.it/
- The ask is one action, a conversation, under four verbs: "Contattaci", "Parliamone", "Raccontaci", "Compila il form" (contattaci meta: "Scrivici a info@yellowtech.it o compila il form.") · said · https://yellowtech.it/contattaci
- LinkedIn company page: the video itself is the ask ("Nel video, com'è andata la giornata 👇", "In questo video Andrea ti mostra un caso pratico👇🏻"); the giveaway asks for a registration: "We're giving away 10 tickets to Wave by Vento !" · said · https://www.linkedin.com/company/yellow-tech-ai/posts/ (browser)
- Founder: "Il video è qui sotto 👇" (China video), the giveaway of 10 free passes, "Lanciamo oggi tre nuovi servizi" (the post's closing ask was not read in the cut text) · said · browser URL above
- YouTube channel: "Vuoi portare l'intelligenza artificiale nella tua azienda? Contattaci, ti aiutiamo a farlo nel modo migliore." · said · https://www.youtube.com/@YellowTech_AI (scraper metadata)
- Gives away: the guides (60) and the AI policy template (company file); the weekly YouTube shows; Traiettorie issues; 10 passes to the Italian Hackathon League final at Wave by Vento, 10 tickets to Wave by Vento "Starting Wednesday 16 September" · said · https://yellowtech.it/guida ; https://www.linkedin.com/posts/yellow-tech-ai_were-giving-away-10-tickets-to-wave-by-vento-activity-7505883169351516160-RbfC
- Hackathon prize money as a hook: "We just doubled the prize pool. 🔥 A limited number of builders will be sel…"; 2025: "On October 18 in Milan, 80 solo builders. Prize worth €3,000 for the winner" (2025-09-11) · said · https://www.linkedin.com/posts/yellow-tech-ai_vibecoding-lovable-hackathon-activity-7371802262366568448-Axfn (search result, not opened)

Not found: the weekly rhythm by day of the week (the dated post ids and ages do not show a fixed weekday); an editorial calendar; the call to action at the end of the founder's text posts (the cut text did not reach the closing lines); a lead magnet behind an email wall other than the newsletter.

## What repeats and what differs (surface 4)

- Same block of copy on two surfaces: the home hero (h1 "The AI Transformation Company" and "Formiamo i dipendenti all'uso dell'AI e costruiamo sistemi AI che automatizzano i processi aziendali.") is word for word the h1 and subline of `/contattaci`; "Vuoi capire come l'AI può aiutare la tua azienda?" with "Parliamone. 100+ organizzazioni italiane si sono già affidate a Yellow Tech per la trasformazione AI." closes both the home and `/guida`; the "Il nostro canale YouTube" block sits on the home and on `/chi-siamo` · observed · https://yellowtech.it/ ; https://yellowtech.it/contattaci ; https://yellowtech.it/guida ; https://yellowtech.it/chi-siamo
- A label in two wordings: the self-label is "The AI Transformation Company" (LinkedIn names, headers) and "AI transformation company" (title tags, press) and "società di consulenza strategica specializzata nella trasformazione AI" (job post); the home title tag says "Consulenza AI per aziende italiane" · observed · https://yellowtech.it/ and the company file
- The audience of training: "i dipendenti" (home), "le persone" (AI Academy h1), "tutte le persone di un'azienda" (policy) · said · the pages above

## Conflicts

- Indigo and yellow, kit against file: press kit "Giallo #FFEB5F" and stylesheet token `--yellow:#ffeb5f` (https://yellowtech.it/press-kit ; the stylesheet) against `#FFEA5F` in the logo SVG on light (https://yellowtech.it/press-kit/yellowtech-logo-on-light.svg). Kit "Nero #101014" (2 uses in the stylesheet) against `#080700` in the logo file and the kit's own line "Il nero del marchio" (same SVG).
- Kit weights against loaded weights: kit "Manrope ... Medium Semibold" against Manrope 400, 500, 600, 700, 800 loaded in the stylesheet (https://yellowtech.it/_next/static/immutable/chunks/1y9z-2_14kaoq.css); kit "Figtree Regular Medium Semibold" agrees with Figtree 400, 500, 600.
- Most used colour, kit against stylesheet: the kit names Indaco first and describes it as the detail colour ("Non come fondo"), the stylesheet counts Blu notte `#0A1628` 65 times against Indaco 50, and the scraper's branding read returns the yellow `#FFEB5F` as primary and accent with black button text `#000000` (https://yellowtech.it/ scraper, branding) where the kit says yellow goes only on the main button or one word.
- Logo set: the kit's logo files (`/press-kit/yellowtech-*`) against the files the site header loads (`/logo/logo-dark.svg`, `/logo/logo-yellow-white-text.svg`, `/logo/logo-white.svg`), which are different filenames; the colours inside the site files were not read.
- Tone, site against LinkedIn: the site uses no exclamation mark and no emoji except "We 💛 AI, do you?" (https://yellowtech.it/lavora-con-noi) against the company page's "Can't wait for this one! 👀🚀" and "Chiudiamo alla grande!" (LinkedIn posts above).
- Language of the careers headline: Italian site, English h1 "We 💛 AI, do you?" (https://yellowtech.it/lavora-con-noi).
- LinkedIn follower count: "10K follower" in the page header against "9.724 follower" in the page body, same view (https://www.linkedin.com/company/yellow-tech-ai/posts/).
- Company size on LinkedIn "11-50 dipendenti" against "quaranta persone" in the chi-siamo meta description: see the team-size conflict of the company file.

## Outside the checklist

- Italian Hackathon League stages, partners and 2026 final at Wave by Vento, Turin (OGR, "Five hours, one brief, one winner."), OpenAI as technology partner, Cursor stage, ElevenLabs voice stage · said · https://www.linkedin.com/company/yellow-tech-ai/posts/ · community, funnel giveaway
- Partnerships announced on the page: "Yellow Tech entra nel Google Cloud Partner Network" (2 weeks), "Yellow Tech è OpenAI Select Partner" (3 months) · said · LinkedIn company page · narrative
- Client announcements named on LinkedIn: K-FLEX, arena, Schneider Electric, SAVE S.p.A, Fastweb + Vodafone, Autotorino (AI Ambassadors training day at Cosio Valtellino, 4 hours in class), a real estate case, an HR case · said · LinkedIn company page · audience, narrative
- "5/5: il voto più alto mai preso da una formazione Yellow Tech." (a training rating) · said · LinkedIn company page · narrative
- Founder trip to China, 25 Chinese tech companies, a video of 57 minutes at 8.1K views and an issue of Traiettorie (2026-08-31) · said · LinkedIn, YouTube, Substack · narrative, leadership
- A guest list on YouTube: Carlotta Reviglio (OpenAI), Martina Domenicali, Marco Ottolini, Alessandro Tommasi, Carlo Alberto Gaetaniello (Serenis CPO), Emilio Cozzi, Alec Ross · said · YouTube · narrative, competitors
- LinkedIn company page links an ad library ("Vai alla libreria annunci"); not read in this run · observed · https://www.linkedin.com/company/yellow-tech-ai/posts/ · narrative
- Third parties' posts naming Yellow Tech: DalterFood Group "Advanced Ai Course with Yellow Tech", Notion Sessions Milan 14 July with Yellow Tech and Veliu on "company brain", a hackathon participant's post · reported · search results of LinkedIn (not opened) · narrative
- Substack profile text and YouTube metadata carry the contact line "Contattaci, ti aiutiamo a farlo nel modo migliore." · said · YouTube · funnel
- Founder's own newsletter issue signed by him, 2026-10-13 · said · https://yellowtech.substack.com/p/come-abbiamo-limitato-luso-dellai · leadership
- Press kit: the PNG files not downloaded (the SVG carry the same marks); no fact sheet and no brand book PDF · observed · https://yellowtech.it/press-kit · brand

## Sources

| URL | Tool | Characters | Rendered |
|---|---|---|---|
| https://yellowtech.it/ | curl | 5,874 text of 341,986 html | yes |
| https://yellowtech.it/ai-academy | curl | 153,131 html | yes |
| https://yellowtech.it/ai-factory | curl | 182,111 html | yes |
| https://yellowtech.it/settori | curl | 131,724 html | yes |
| https://yellowtech.it/clienti | curl | 285,543 html | yes |
| https://yellowtech.it/chi-siamo | curl | 152,226 html | yes |
| https://yellowtech.it/lavora-con-noi | curl | 288,335 html | yes |
| https://yellowtech.it/contattaci | curl | 64,860 html | yes |
| https://yellowtech.it/ai-policy-aziendale | curl | 184,489 html | yes |
| https://yellowtech.it/guida | curl | 249,315 html | yes |
| https://yellowtech.it/blog | curl | 76,080 html | yes |
| https://yellowtech.it/press-kit | curl | 84,457 html | yes |
| https://yellowtech.it/press-kit/yellowtech-logo-on-light.svg (and logo-on-dark, mark-on-light, mark-on-dark) | curl download | 3,864 / 4,033 / 1,805 / 1,548 | yes, colours listed |
| https://yellowtech.it/_next/static/immutable/chunks/3594942si0ca3.css | curl | 162,379 | yes |
| https://yellowtech.it/_next/static/immutable/chunks/1y9z-2_14kaoq.css | curl | 10,600 | yes |
| https://yellowtech.it/ (branding format) | scraper | branding object | yes |
| https://www.linkedin.com/company/yellow-tech-ai/posts/ | browser | about 109,000 | yes (88 post blocks after scroll) |
| https://www.linkedin.com/in/apisante/recent-activity/all/ | browser | about 25,000 | yes (16 blocks, 9 in the window) |
| https://www.youtube.com/@YellowTech_AI/videos | browser | channel page text | yes |
| https://www.youtube.com/@YellowTech_AI/videos | scraper | 401 error page | no, a YouTube 401 page returned |
| https://substack.com/@yellowtech | scraper | about 3,000 | yes |
| https://yellowtech.substack.com/api/v1/archive | curl | JSON, 19 posts | yes |
| search: site:linkedin.com/posts apisante Yellow Tech | search | 9 results, none the founder's | yes, nothing useful |
| search: site:linkedin.com/posts yellow-tech-ai | search | 20 results (snippets, post ids and dates) | yes |

Calls: curl 22 (20 pages and files, 1 archive JSON, 1 repeated archive check), scraper 3 (1 failed render on YouTube), search 2, browser 3 pages (company posts, founder activity, YouTube), downloads 4 SVG logos.
