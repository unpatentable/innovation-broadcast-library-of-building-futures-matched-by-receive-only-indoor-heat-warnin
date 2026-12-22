# Broadcast Library of Building Futures Matched by Receive-Only Indoor Heat Warning Cards

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Social & Organizational Systems](https://unpatentable.org/innovation/?domain=social-organizational-systems)
**Subdomain:** [Futures Literacy](https://unpatentable.org/innovation/?domain=social-organizational-systems&subdomain=futures-literacy)

---

### Why We Invented This Technology
Extreme heat is linked to roughly 489,000 deaths a year worldwide (WHO-cited estimate for 2000-2019, recalled rather than re-checked today). Older, ill and poorer people bear the worst of it, and in British Columbia's 2021 heat dome almost all of the dead were found indoors. If nothing changes, a few outreach workers will keep choosing doors by age list or postcode while the hottest rooms go unseen. The key discovery is Kivimäki et al., Nature Communications, October 2026: in Finnish and UK cohorts, people with both serious illness and social disadvantage carried over ten times the temperature-related excess deaths of those with one or neither (about 28 versus 2 per 10,000 person-years in Finland). The authors' samples were workforce-based and the highest-risk group was small, so this shows where risk concentrates, not which individual will die. A University of Ottawa trial (Lancet Planetary Health, September 2026; 18 volunteers aged 67-84) adds that strain from hot days indoors can linger even after night-time cooling, so the room's heat over several days matters, not just the afternoon peak. The timing is new because heat-health emergencies in Europe are now reported to be predictable a week or more ahead, while an October 2026 review in Building Simulation shows indoor temperature prediction is an active field. My searches found no proven low-cost method that turns these advances into a days-ahead warning for one specific un-air-conditioned home, though they were limited and read as excerpts. The missing piece is each home's own heat response: how fast it warms, how long it holds heat and whether opening windows helps.

### The Innovation
## Abstract
Heat warnings describe outdoor weather, not the bedroom where someone may die. This concept reverses the usual data flow. Instead of homes sending data to a forecaster, a public transmitter broadcasts the simulated recent past and next five nights of 64 kinds of building. A battery-powered wall card with no transmitter compares its own temperature readings with those recent pasts, eliminates kinds that do not fit, and displays the survivors' future. It also shows a short building code. Told once to a trusted helper, that code turns the public broadcast into a dated list of doors to visit. The card needs no internet, smartphone or setup, and sends no live data. Help is pulled to each home just before its first dangerous night.

## Background & Prior Work
Indoor heat forecasting is established. Time-series models predicted temperatures in three homes with mean error below 0.7 °C up to 72 hours ahead ([Gustin et al.](https://www.sciencedirect.com/science/article/pii/S0360132318304530)). A [self-learning room-level warning system](https://discovery.ucl.ac.uk/id/eprint/10087236/) was tested on 25 rooms in 12 London homes. Germany's weather service added [indoor heat load for one unfavourable building case](https://researchgate.net/publication/339657523_Das_Hitzewarnsystem_des_Deutschen_Wetterdienstes_DWD), and later work used [generic residential models](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8701436/).

These approaches either fit a model to each home's data or forecast generic buildings without telling residents which one resembles theirs. Here, all the modelling happens centrally, before any home is known, and each home recognises itself. The broadcast includes each building type's simulated *past*, which serves as the matching key. No search result described that step.

## Competitive Landscape & Strategic Edge
Smart thermostats learn building behaviour well, but they serve connected homes that usually have heating or cooling controls. Remote-care sensors can raise alarms, but they need a data link and report on the occupant's surroundings continuously. Ordinary thermometers are cheap but show danger only once it has arrived. Weather agencies reach everyone but speak to regions. The shared blind spot is the assumption that personalised prediction requires personal data to leave the home. Broadcasting every plausible answer removes that need. One transmission serves ten homes or a million at the same airtime, while upgrades to weather or building models happen centrally without touching installed cards.

## Core Concept
**1. The central library.** Each day, a weather agency simulates 64 building classes for each climate zone. The grid combines four thermal time constants (τ = 8, 20, 45, 100 h), four mean temperature excesses over outdoors (G = 1, 3, 5, 7 °C), two window habits (closed, or opened at night), and two solar timings (morning or afternoon peak). A minimal model is τ·dT/dt = T_out(t) + G·s(t) − T, where s(t) is a gain profile with a daily mean of 1. For night-opening classes, between 21:00 and 07:00 when outdoor air is at least 1 °C cooler than indoors, both τ and G are divided by 3 to represent tripled heat loss. Detailed building simulation can replace this equation without changing the card. Simulations run continuously on observed weather, then forward through an ensemble forecast.

**2. The broadcast.** The message has two parts. The *recognition key* holds each class's four 6-hour mean temperatures for each of the last three days. The *future table* holds each class's mean temperature from 21:00 to 07:00 for the next five nights, taken at the ensemble's 70th percentile so that warnings lean cautious. At 8 bits per value (15.0–40.5 °C in 0.1 °C steps), these need 6,144 and 2,560 bits, or 8,704 in total. The first embodiment uses the Radio Data System (RDS), the silent data channel already carried by many FM stations. RDS carries about 11.4 groups per second, and an open-data group offers 37 usable bits. Using 32 for payload and 5 for sequencing gives 272 groups, or about 340 with 25% error-correction overhead. At two groups per second, one cycle takes roughly 170 seconds. The header carries date, zone, version and checksum. Sending three past days lets a card recover from up to two missed days.

**3. Recognition by elimination.** The card samples a ±0.2 °C manganese-nickel oxide thermistor every 10 minutes and stores 6-hour means. For each class c, it computes errors e = T_card − T_c and updates a daily mismatch score: S_c ← 0.9·S_c + 0.5·Σ(e²/σ²), with σ = 1 °C initially. The 0.9 factor gives about ten days of memory, so the match follows changed habits. The 0.5 factor discounts correlation between successive readings. Classes with S_c − S_min < 6 survive. A class consistently wrong by 2 °C gains about 8 points per day and is quickly eliminated. Separating time constants needs a weather change: 24 hours after a 6 °C outdoor step, idealised 20-hour and 45-hour homes differ by about 1.7 °C. If the best class has a root-mean-square error above 2 °C for five days, as in an air-conditioned room, the card shows "no match" and acts only as a present-temperature alarm.

**4. Reading the future.** For each surviving class and night n, the card calculates T̂(c,n) = T_c,n + r_c·exp(−t_n/τ_c). Here r_c is the last day's mean error and t_n is the hours until mid-night n. This corrects for the room's present departure from the simulation. Survivors are weighted w_c = exp(−S_c/2). A night is marked dangerous when classes holding at least 30% of the total weight reach the threshold, initially 28 °C and adjustable by the health authority over the broadcast. Several surviving classes therefore mean broader caution, not false precision. Nights four and five are marked "prepare"; nights one to three can be marked "act".

**5. The card and its two display memories.** The electronic-materials contribution is matching each display's memory to how long its information stays true. The building code is printed on bistable electrophoretic film, which holds its image without power. The five night tiles use a printed electrochromic polymer, such as PEDOT:PSS, formulated to fade within 6–24 hours unless refreshed every four hours. Refreshing stops if no valid broadcast has arrived for 36 hours. "Safe" is an actively drawn tick, so a dead battery or lost signal produces a blank tile, meaning "unknown", and never a stale promise of safety. If fade time cannot be held to specification, a conventional volatile liquid-crystal tile gives the same fail-blank behaviour. The card hangs on an interior bedroom wall, 1.1–1.5 m high, away from sun and appliances, with a 10 mm foam stand-off. Its 75 cm hanging cord is a quarter-wave FM antenna. An optional buzzer supports people with low vision.

**6. Just-in-time help.** The code has two class characters plus a digit showing how many neighbouring classes survive. A resident may give it once to a nurse, landlord or charity, by voice or on paper, and is prompted if it changes. The helper's software combines registered codes with the public broadcast, takes the hottest prediction among the indicated neighbours, and finds each home's first dangerous night N. Work is scheduled backwards: reserve capacity at N−5 to N−3, commit at N−2, and deliver a fan, shading or a cool-room place by N−1. Fans are issued only within local health guidance on maximum temperature. When visits exceed daily capacity, doors are ordered by deadline, then severity. *Optional electronics-free embodiment:* a paper strip has four wax-wick channels melting near 24, 26, 28 and 30 °C, all started on a common date. The agency publishes the wick lengths each class should show, and residents look up their match. Blended waxes melt over a range and record no timing, so this version is coarser and should not be used alone for high-risk people.

## Physics & Logical Feasibility
The method creates no information from nothing. The home's thermal behaviour comes from its recent response, and future weather comes from the forecast. Heat storage makes indoor temperature lag outdoors, which helps prediction, but accuracy cannot exceed that of the weather ensemble.

Energy balances comfortably. A receiver drawing about 20 mA for six minutes a day (two broadcast cycles) uses 2 mAh, or 300 mAh over a 150-day season. Even with twelve minutes daily, use is 600 mAh, against roughly 2,000 mAh from two AA cells in series. Matching 64 classes requires only a few hundred arithmetic operations daily.

Critical assumptions are usable FM reception, a room without active cooling, and at least one noticeable weather swing before the heatwave. Without that swing, more classes survive and warnings become less specific.

## Implementation Readiness & Key Constraints
The receiver, thermistor, microcontroller and bistable display are existing component types. New work covers the library, message format, matching firmware and controlled-fade tiles.

- **Months 0–6:** Replay past summers against existing indoor temperature datasets, and test whether 64 classes suffice.
- **Months 6–12:** Build about 300 cards, obtain an RDS application identifier, and run one transmitter silently.
- **Months 12–24:** Field-test about 5,000 homes across two climates, comparing warnings with independent loggers before relying on them.

Cards should be delivered in late spring, allowing one to two weeks for recognition. Main dependencies are broadcaster agreements, a named public body responsible for daily output, and reception in basements and concrete towers. Countries that have retired FM would need a digital-radio version. These timings are planning estimates.

## Utility & Purpose
The invention answers two questions that regional warnings cannot: "Will my bedroom become dangerous?" and "On which night?" Immediate users are older people living alone, people with heart, lung or kidney disease, and residents of top-floor or poorly shaded flats without air conditioning. They receive five simple tiles and need no account or skill. District nurses, housing providers and volunteers receive a dated, ranked door list instead of a postcode. Two days' notice allows shading, night ventilation, medication review or relocation while these are still easy to arrange. Homes whose occupants decline to share a code still receive the full warning privately.

## Potential Applications & Impact
Landlords could use stable building codes to prioritise shutters, insulation and ventilation, since codes describe buildings rather than occupants. Weather agencies could publish hazard forecasts by building type. The same "broadcast all futures, recognise your own" method could be tested for winter cold, indoor damp, food-store spoilage and livestock housing, wherever a few simulated types cover most real cases and a cheap sensor can tell them apart.

For futures literacy, the card makes a household's plausible futures visible and shows them narrowing as evidence accumulates. Its longer-term significance is a third option between impersonal public warnings and personalised surveillance. As an enabling technology, an open message format would let many manufacturers build compatible cards, and would let researchers improve the library without replacing hardware.

## Market/Adoption Feasibility (If Applicable)
At volumes above 100,000, estimated component and assembly cost is $6–9 per card, or $12–15 delivered. These figures are engineering estimates, not supplier quotes. One million homes would therefore cost about $12–15 million. Development and field trials are estimated at $5–8 million, keeping the combined programme well below the $100 million ceiling. Broadcast cost does not rise with the number of homes. Likely buyers are health services, councils, social landlords and insurers, with delivery through pharmacies, meal services or existing home visits. The main barrier is institutional: weather, broadcasting and care organisations must agree who runs the service each summer.

## Risk & Counterarguments
The gravest failure is a missed dangerous night. Causes include poor placement, unusual rooms, sudden behaviour change or forecast error. Cautious percentiles, multiple survivors, fail-blank tiles and a present-temperature alarm reduce this risk but do not remove it. Too many false alarms could breed indifference, so thresholds need field tuning. A tick must never discourage someone who feels unwell from seeking help. The code can hint at window habits and, when registered, sits beside an address, so sharing must be voluntary and records protected. Spoofed broadcasts are possible; digital signatures should be added. Regulators may also ask whether health claims make the card a medical device.

## Open Questions & Future Research Directions
How many classes are needed before added detail stops improving warnings? Which weather patterns best separate them, and can a card tell residents when recognition is complete? Trials should measure missed nights, false alarms and lead time, not merely average temperature error. Humidity deserves study: the library could estimate indoor moisture from outdoor air, or the card could add a sensor. Other questions include electrochromic fade consistency at 25–35 °C, performance in shared or subdivided housing, and whether residents understand blank tiles. Digital radio, longwave time signals and cell broadcast should be compared as alternative carriers.

## Novelty Threshold Justification
**Medium Novelty:** a cross-domain synthesis with a distinct central mechanism. The closest art is the [self-learning dwelling warning system](https://discovery.ucl.ac.uk/id/eprint/10087236/), which trains on each room, and [generic-building warnings](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8701436/), which do not identify a resident's match. [EP1715254A1](https://patents.google.com/patent/EP1715254A1/en) combines building inertia with forecasts, but for heating control. New here are: (1) broadcasting simulated pasts as a recognition key alongside futures; (2) local elimination by a receive-only card; (3) a once-spoken code that converts public data into dated visits; and (4) display memories matched to information lifetime. RC models, RDS and set elimination are individually known. Only search excerpts were reviewed, so this is not a legal clearance.

## References & Prior Art Checks
- Dwelling-specific: [Gustin et al.](https://www.sciencedirect.com/science/article/pii/S0360132318304530); [indoor warning system](https://discovery.ucl.ac.uk/id/eprint/10087236/); [Early Heat Warning](https://ieeexplore.ieee.org/document/11685608/)
- Generic buildings: [residential model](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8701436/); [German system](https://researchgate.net/publication/339657523_Das_Hitzewarnsystem_des_Deutschen_Wetterdienstes_DWD)
- Patents: [EP0980034B1](https://patents.google.com/patent/EP0980034B1/en); [EP1715254A1](https://patents.google.com/patent/EP1715254A1/en); [EP2866117A1](https://patents.google.com/patent/EP2866117A1/und)
- Recall only: IEC 62106 (RDS); Meteotime weather data on DCF77; wax-wick time-temperature labels
- Unread lead: US20120259470A1, a forecast-receiving temperature controller

**Prior art searched:**
1. "heat warning system forecast indoor temperature individual dwellings days ahead archetype building simulation library matched to measured indoor temperature heatwave". Used: Gustin et al., indoor warning system, residential model, German system.
2. "patent one-way broadcast receiver indoor temperature sensor selects precomputed building thermal model from library to predict overheating alert without internet FM RDS". Used: Early Heat Warning, EP0980034B1.
3. "patent thermostat or display device receives broadcast weather forecast via radio data system RDS or DCF77 one-way, selects building thermal class by comparing measured indoor temperature with broadcast simulated temperatures". Used: EP1715254A1, EP2866117A1.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/broadcast-library-of-building-futures-matched-by-receive-only-indoor-heat-warning-cards)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-broadcast-library-of-building-futures-matched-by-receive-only-indoor-heat-warning-cards)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-broadcast-library-of-building-futures-matched-by-receive-only-indoor-heat-warning-cards)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Broadcast-Library-of-Building-Futures-Matched-by-Receive-Only-Indoor-Heat-Warning-Cards.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Broadcast-Library-of-Building-Futures-Matched-by-Receive-Only-Indoor-H.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Broadcast-Library-of-Building-Futures-Matched-by-Receive-Only-Indoor.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/37cQrt6SKPZdVrUOcIfyz1U4ExMlSTF77DsmO-0LyZY)
- [View Implementation Guide on Arweave](https://arweave.net/9q53xtqsRn_nPVzYXww5bHoVYnSVBhJ4pcNwNP1u5Cs)

**Suggested Citation:**
> Unpatentable.org (2026). *Broadcast Library of Building Futures Matched by Receive-Only Indoor Heat Warning Cards.* Defensive Publication Series.
> https://unpatentable.org/innovation/broadcast-library-of-building-futures-matched-by-receive-only-indoor-heat-warning-cards

---

```json
{
  "domain": "Social & Organizational Systems",
  "subdomain": "Futures Literacy",
  "published": "2026-12-22",
  "arweave_main_tx": "37cQrt6SKPZdVrUOcIfyz1U4ExMlSTF77DsmO-0LyZY",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "9q53xtqsRn_nPVzYXww5bHoVYnSVBhJ4pcNwNP1u5Cs",
  "value_unlocked": "$1.7B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
