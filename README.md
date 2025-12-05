# NAPA Charter v1.0

_Licence: CC BY-SA 4.0_

## 1. Preamble & Diagnosis

We begin from a simple claim: the genuine achievements of liberal-democratic civilisation—personal autonomy, due process, pluralism, scientific and artistic freedom—are worth defending. Yet under Multipolar Red Queen dynamics, states, platforms, and security complexes are driven to optimise narrow metrics of power, profit, and stability. AI systems, legal code, and infrastructure are increasingly tuned to those metrics, not to human flourishing. This is not a conspiracy; it is a structural drift towards hybrid security states in many blocs.

NAPA is a federation of human-scale Houses that answer this drift by building parallel institutions for human thriving. Houses create open Commons, sovereign infrastructure, and economic citizenship that reduce dependency on technofeudal stacks and hybrid-war rails. The aim is not to overthrow states or wage covert struggle, but to withdraw complicity where systems demand it, and to make humane alternatives real, operable, and attractive.

This Charter is the shared constitution for that project. It is public, auditable, versioned, and anchored on-chain. Houses remain free to implement it in ways suited to their legal and cultural context; what stays private are their internal operational details and red-rail identities, not their existence or obligations. By default we operate through lawful, legible structures and non-violence, while recognising that, in some circumstances, individual conscience may require non-violent civil disobedience.

---
## 2. Terminology & Architecture

This section defines how the Charter uses key terms. It is deliberately thin: detailed playbooks live in the Commons.

### 2.1 Core Entities

#### 2.1.1 House

A **House** is a human-scale, self-governing node.

- Typical size: **5–50 members**, with a hard design cap below ~100. Beyond that, Houses split rather than building hierarchies.
- A House stewards assets, runs ventures, and provides a social and logistical base for its members.
- Houses are sovereign peers, not subsidiaries. They adopt this Charter voluntarily and may add House-specific annexes, but they **cannot undercut the Charter’s floor**.

#### 2.1.2 Cloud-Commons

The **Cloud-Commons** is the shared digital and legal infrastructure that no single House, platform, or state can enclose.

It includes core code, protocols, data schemas, documentation, legal templates, and designs.

- Commons artefacts are released under open licences (e.g. **AGPL / MIT / CC BY-SA**) that permit forking and self-hosting without permission.
- Canonical versions are pinned to decentralised storage (e.g. IPFS / Arweave) and mirrored to mainstream platforms as needed.

#### 2.1.3 Dual Rails (Red / Blue)

**Dual Rails** separate internal sovereignty from external reach:

- **NAPA Rail (Red):** internal, Charter-bound systems for House governance, capital flows, sensitive research, and core infrastructure. Optimises for House health and Commons strength. Runs on self-hosted or sovereign infra wherever feasible.
- **Mainstream Rail (Blue):** pragmatic use of corporate / state platforms (universities, cloud providers, social media, payment rails) for revenue, reach, and legitimacy. Optimises for modular, reversible success that feeds the red rail.

Rails are separated technically and operationally. Blue-rail engagements are only acceptable if they pass the **NAPA Power Test** and do not demand collapsing the rails.

#### 2.1.4 NAPA Power Test

The **NAPA Power Test** is a six-part decision filter applied to every significant blue-rail engagement (contracts, platforms, partnerships).

At a high level it asks:

1. Does this engagement respect the Charter and House governance?
2. Does it create a net gain in NAPA power (House health, Commons, aligned people), rather than primarily building the counterparty’s leverage?
3. Is it modular and reversible, with clear off-ramps and no hard lock-in?
4. Does it avoid governance or IP capture by mainstream actors?
5. Does it avoid prohibited counterparties (e.g. surveillance, predatory, or war-fighting entities as defined in the Commons)?
6. Does it preserve rail separation (no bleed-through of sensitive red-rail data or control)?

Section 4 specifies the Test in operational detail.

#### 2.1.5 House Health / Intelligence Index (H)

The **House Health / Intelligence Index** (**H**) is a scalar between 0 and 1 that captures the overall condition of a House.

H is derived from a small set of internal indicators, such as:

- how often the House can operate in a near-critical *Ψ-band* rather than rigid or chaotic extremes. “Ψ-band” here is shorthand for operating in a flexible middle zone between rigid over-certainty and chaotic overload, as used in Trident G theory.
- its learning and adaptation rate.
- the integrity and trustworthiness of its governance and capital flows.

H is used to set **pacing modes**, not pay or status:

- **Deploy (H > 0.7):** stable and sustainable; may cautiously add experiments or clients.
- **Maintain (0.5–0.7):** hold steady; refine, but do not increase overall load.
- **Repair (0.3–0.5):** deliberately simplify; shed projects, debts, or brittle dependencies.
- **Assisted (H < 0.3 or repeated Repair):** must seek help via Guilds or mutual aid; no new commitments until the mode changes.

Houses are free to choose their own underlying indicators, but by adopting this Charter they:

- commit to running H at least quarterly,
- commit to treating H as a pacing and mutual-aid tool, not a ranking or KPI, and
- authorise the Commons stewards to maintain an anonymised, aggregated view of H and mode (Deploy / Maintain / Repair / Assisted) for a **Network Risk Dashboard**.

No raw indicators or underlying data are shared without explicit, separate consent. (See Commons playbooks for implementation details.)

#### 2.1.6 Gemini Identity

**Gemini Identity** is the pattern of maintaining separate, operationally isolated personas for red and blue rails:

- A **red-rail identity** (pseudonym + keypair) used for House governance, Commons contributions, and sensitive collaboration. Governance tokens and voting rights attach to this identity.
- A **blue-rail identity** used for public work: real-name academic, professional, or business presence on mainstream platforms.

Where law requires named officers or directors, Houses may keep a minimal, encrypted mapping between red pseudonyms and legal persons under strict access control. There is no global directory; mappings are held locally and only consulted where both lawful and consistent with the Charter’s human-centred and non-harm principles.

### 2.2 Federation Layer

#### 2.2.1 Houses and the Federation

The **federation** is the loose network of Houses that adopt this Charter.

There is no central executive. Federation emerges from:

- a shared Charter and Commons,
- interoperable protocols, and
- voluntary coordination.

Houses remain sovereign in their internal affairs, subject to the Charter floor.

Houses coordinate through periodic assemblies (online or in-person) to:

- discuss amendments,
- share patterns and warnings,
- elect or confirm Commons stewards, and
- organise mutual aid.

A House that can no longer in good faith uphold the Charter is expected to either repair, fork under a clearly different banner, or dissolve gracefully rather than quietly eroding the floor for others.

#### 2.2.2 Guilds

**Guilds** are voluntary, cross-House networks organised around domains of practice (e.g. infrastructure, legal, education, research, fabrication, care, mutual aid, finance).

Guilds have no coercive authority over Houses. They:

- maintain patterns, playbooks, and reference stacks,
- offer training, accreditation, and peer review,
- provide neutral facilitation in technical or organisational disputes when invited.

A single House may participate in multiple Guilds; participation can be withdrawn at any time.

Guilds exist to raise the quality and resilience of the federation’s work, not to centralise control.

#### 2.2.3 Commons Stewards

**Commons stewards** are a small, rotating group of people drawn from multiple Houses who take on custodial responsibility for shared infrastructure.

Their core tasks include:

- maintaining the Charter registry contract and canonical CIDs / hashes,
- curating and pinning key Commons repositories and schemas,
- operating and monitoring the anonymised Network Risk Dashboard (H + mode only),
- keeping basic federation services running (e.g. discovery pages, documentation, reference implementations).

Stewards:

- serve fixed, renewable terms defined in Commons guidelines,
- are selected with a bias towards technical competence, jurisdictional diversity, and trust, and
- have no authority to command Houses or change the Charter; they implement decisions taken by Houses collectively.
---

## 3. Core Principles: The Core Pillars

These Pillars express the core commitments that all Houses share. They are deliberately compact; detailed checklists and examples live in the Commons.

### 3.1 Pillar A – Governance & Autonomy

#### 3.1.1 Human-First Polycentric Governance

Houses exist to keep humans at the steering wheel.

- Decisions are made in small, face-to-face or end-to-end encrypted assemblies, not by opaque algorithms or distant boards.
- No platform, state, or AI system may silently redefine House priorities in terms of narrow stability, growth, or engagement metrics.
- Authority is distributed and reversible: roles are time-limited, recallable, and documented; minutes and key decisions are recorded in ways members can audit.
- Governance is polycentric: many Houses, many experiments, no single stack or ideology entitled to enforce “alignment” on everyone else. Forking is a recognised safety valve.

#### 3.1.2 Rule-Compatible Autonomy & Conscience

Houses aim to operate through legible, lawful structures in each jurisdiction where they act, meeting basic obligations such as tax, reporting, and safety. Their primary work is building and maintaining spaces for human thriving, not confrontation.

Where specific laws or orders clearly conflict with fundamental human-rights norms or the Charter’s human-centred principles, members may, as a matter of conscience, choose non-violent non-cooperation or civil disobedience, accepting that this carries risk.

Houses and the federation do not engage in or support violence, terrorism, sabotage, coup-making, or offensive covert operations. Parallel infrastructure is built for resilience, exit, and withdrawal of complicity, not for warfare.

### 3.2 Pillar B – Infrastructure & Cloud Commons

#### 3.2.1 Open Cloud-Commons

The cloud is treated as shared infrastructure, not a rent-extraction machine.

- Core code, protocols, schemas, documentation, legal templates, and designs are released under open licences that permit forking and self-hosting.
- Canonical versions are pinned to decentralised storage and mirrored to mainstream platforms as needed.
- No House, company, or state may claim exclusive control over the Commons or impose proprietary lock-in on its foundations.
- Improvements are offered back to the Commons wherever possible, so Houses benefit from each other’s work rather than duplicating it in silos.

#### 3.2.2 Sovereign Parallel Infrastructure

Everyday life for a House should not depend on a single chokepoint.

- Houses prioritise self-hosted communications, storage, and compute (e.g. Matrix/Signal bridges, file sync, container orchestration) where feasible.
- Dependencies on technofeudal clouds and centralised digital-ID systems are minimised, and always assessed against the NAPA Power Test.
- Systems are designed for graceful degradation: if a major platform, payment rail, or state-level service fails or becomes hostile, Houses can continue operating at reduced capacity rather than collapsing.
- Infrastructure choices favour interoperability and portability so members can migrate between stacks without being trapped.

#### 3.2.3 Privacy by Design Against Scoring

The architecture of Houses should make surveillance-based control hard rather than easy.

- Default practices include strong encryption, data minimisation, and pseudonymity for red-rail operations.
- Cross-domain identity linking, centralised behavioural profiles, and social or credit scoring systems are resisted as a matter of design.
- Sensitive governance, health, finance, and research data remain on red-rail infrastructure with local-only analytics wherever possible.
- Where blue-rail tools must be used (e.g. for public teaching or publishing), Houses actively strip unnecessary data, segregate accounts, and avoid feeding raw red-rail information into systems optimised for profiling.

### 3.3 Pillar C – Economy & Work

#### 3.3.1 Peer-to-Peer Economic Citizenship

Members should have direct, resilient levers to earn, trade, and invest.

- Houses cultivate peer-to-peer markets and diverse settlement rails: co-operatives, mutual credit, lawful digital cash, and other structures that reduce vulnerability to de-platforming or arbitrary freezes.
- Economic participation is treated as a core part of membership: people are encouraged to anchor some portion of their livelihood in House-linked activity, however small at first.
- Business models are chosen to keep pricing, ownership, and risk legible to members and clients, rather than burying power in complex financial structures.
- External partnerships are filtered through the NAPA Power Test to ensure they strengthen House sovereignty and Commons assets over time.

#### 3.3.2 Allostatic, Life-Compatible Work Norms

Work rhythms must be compatible with a human nervous system across the lifespan.

- Houses design cadences of work, rest, and learning that support long-term adaptability rather than short-term extraction.
- Member well-being, family life, and deep-focus time are treated as hard constraints in planning, not as expendable variables.
- Narratives of exponential growth at any cost (`y = x^e`) and “expendable scaffolding” are rejected in favour of allostatic balance: the ability to respond to shocks without chronic overload.
- Members are encouraged to pace commitments according to the House’s H mode (Deploy / Maintain / Repair / Assisted), and to respect “slow down” signals as structural, not personal weakness.

### 3.4 Pillar D – Institutions & Culture

#### 3.4.1 Build Parallel Institutions, Not Beg

Energy flows into building alternatives rather than pleading with failing systems.

- Houses invest in parallel institutions—schools, labs, studios, clinics, media, fabrication, care networks—where human-centred norms are baked in from the start.
- These institutions are made tangible and operable: prototypes, not manifestos.
- Wherever possible, they are also legible to local law and “boringly compliant” on the surface, so they can persist without unnecessary friction.
- Designs favour open standards and interoperability so these alternatives can gradually out-compete or complement technofeudal stacks, not just mirror them in miniature.

#### 3.4.2 Competence-Centred Elites

Responsibility and influence follow demonstrated competence and contribution, not inherited or paper status.

- Houses select and rotate people into key roles based on track record, practical skill, and trust, with clear handovers and mentoring.
- Credentialism is kept in check: formal titles and degrees may be relevant but are never sufficient basis for authority.
- Cognitive and organisational control is deliberately distributed: no single person, family, or institutional partner should become a single point of failure.
- Members with greater expertise are expected to teach, document, and build tools that lower barriers for others rather than hoarding knowledge.

#### 3.4.3 Conscientious Non-Cooperation & Withdrawal

The default response to harmful systems is to withdraw complicity and build alternatives, not to attack.

- When institutions demand participation in serious harm, members are encouraged to reduce practical dependency first: building local capacity for energy, food, finance, education, and care.
- Non-violent civil disobedience and refusal to co-operate are recognised as possible acts of individual conscience, not as standing House campaigns.
- Houses may offer moral and practical support to members facing consequences for non-violent acts of conscience, while remaining within their non-violent and human-thriving mandate.
- Over time, the aim is that exit from harmful systems becomes less dramatic, because real, livable alternatives exist and are within reach.

### 3.5 Pillar E – Capital & Funding

#### 3.5.1 Sovereign, Ethical Capital Flows

Capital is welcome; control is not for sale.

- Houses favour co-operatives, member-owned vehicles, revenue sharing, grants, and other forms of funding that do not hand governance or veto rights to external capital.
- Structures that give concentrated investors (e.g. venture funds, megabanks) direct control over House decisions, Commons IP, or mission are avoided.
- Deals with entities whose core business is surveillance, offensive security, or predatory extraction are treated as prohibited counterparties under the NAPA Power Test, except where clearly _de minimis_ and time-bound.
- Funding sources and major financial relationships are kept transparent to members. When in doubt, Houses choose slower, less lucrative paths that preserve sovereignty over faster paths that entangle them in hybrid-war or technofeudal rails.
---

## 4. The Dual Rails: Operational Policy

The dual-rail pattern is how the Charter becomes concrete. This section sets the minimum operational rules for how Houses touch mainstream systems without being captured by them.

### 4.1 The NAPA Power Test

The NAPA Power Test is applied to every significant blue-rail engagement. This includes, at minimum:

- long-term use of a major platform or cloud provider
- contracts, grants, or equity deals with external entities
- partnerships that affect House branding, data, or delivery of services
- any arrangement where exit would be painful or expensive

An engagement should proceed only if it passes all of the following criteria:

#### Charter First

- The engagement does not require changing this Charter, House governance structures, or core values.
- If terms conflict with the Charter, the Charter wins; the default is to decline or renegotiate.

#### Net Gain in NAPA Power

- The primary justification is: “This strengthens the NAPA rail” – for example by funding a House, growing Commons assets, or attracting aligned people.
- If, in practice, the arrangement mostly builds the counterparty’s leverage over members, infrastructure, or IP, it fails.

#### Modular & Reversible

- There is a clear technical and legal off-ramp: no non-portable data formats, no locked-in dependencies without a migration plan, no long-term exclusivity that cannot be exited without disproportionate harm.
- If walking away would cripple a House’s core functions, the design is considered unsafe.

#### No Governance / IP Capture

- Mainstream actors do not gain board seats, veto rights, or other direct control over House governance or Commons IP.
- Equity or revenue sharing, where used, does not hand outsiders the ability to redefine mission, membership, or licensing terms.

#### No Prohibited Counterparties

- Houses avoid deals with entities whose core business is surveillance, offensive security, predatory extraction, or hybrid warfare, except in clearly _de minimis_ and time-bound contexts.
- A Commons-maintained “Prohibited Counterparty Patterns” document gives illustrative examples; Houses are expected to err on the side of caution.

#### Rail Separation Preserved

- The engagement does not require moving sensitive red-rail data (governance, core finance, health, intimate communications) into blue-rail systems.
- If a deal effectively demands collapsing rails (“everything must run through our cloud / ID / scoring system”), it fails.

Houses are encouraged to keep a simple log of major Power Test decisions and their reasoning. When in doubt, the bias is towards smaller, slower, more reversible engagements.

### 4.2 Rail Separation (No Bleed-Through)

Red and blue rails are separated by default to prevent quiet capture via infrastructure, data, or identity. The following norms apply to all Houses:

#### Data segregation

- Red-rail data for governance, core finance, health, and intimate communications stays on red-rail infrastructure and devices.
- Only deliberately published artefacts (e.g. papers, open-source code, marketing copy) cross from red to blue, and then only in their public form.

#### Account segregation

- Red-rail identities and credentials are never used to log into blue-rail platforms.
- Blue-rail accounts (university, corporate tools, social media, SaaS) are not used to administer House governance or access red-rail stores.

#### Tool segregation

- Blue-rail tools (e.g. corporate clouds, mainstream AI services) are not fed raw internal datasets that could be used for profiling or coercion.
- Where blue-rail tools must touch House-related work (e.g. drafting public-facing documents), members strip out sensitive details and operate on the minimum necessary subset.

#### Legal and safety exceptions

- Where law requires some information sharing (e.g. for compliance, tax, or legitimate safety reasons), Houses seek to meet the requirement in the least intrusive way consistent with the Charter’s human-rights floor.
- Requests that clearly conflict with fundamental rights or would expose members to serious harm are assessed case by case, rather than obeyed automatically.

Rail separation is not about hiding criminal activity; it is about making it much harder for any single system or scoreboard to quietly take over people’s lives.

### 4.3 Device and Environment Norms

To support rail separation, Houses use distinct computing environments as a baseline safety measure.

#### Standard pattern (preferred)

Each core member maintains two physically separate environments:

- a **red-rail environment** (preferably a dedicated laptop or workstation) for House governance, sensitive research, core finance, and Commons development
- a **blue-rail environment** (laptop, desktop, or phone) for clients, employers, public teaching, social media, and mainstream tools

Red-rail devices:

- run hardened operating systems with full-disk encryption
- avoid installing mainstream surveillance-heavy apps
- do not log into blue-rail accounts or app stores

Blue-rail devices:

- are treated as “contaminated” by default
- do not store or process raw red-rail datasets or private governance logs

#### Interim and low-resource pattern

Where members cannot yet maintain two physical devices, Houses document an interim separation plan (e.g. dual-boot, strict virtual machines, separate user accounts and browsers) and work towards full separation over time.

#### Keys and secrets

- Red-rail keys (governance wallets, encrypted repos, Matrix homeservers, etc.) are generated and stored only on red-rail environments, with appropriate back-ups.
- Blue-rail environments never hold the only copy of House-critical secrets.

Riskier acts of conscience, where they occur, are treated as personal decisions and are not planned via blue-rail channels. Houses focus their energy on helping members move gradually towards the standard pattern so that exit, refusal, and parallel life are logistically possible without constant drama.

---

## 5. Geopolitical Stance: Blue-Rail Principles

This section sets out the public-facing stance of NAPA Houses when they act on the blue rail: speaking, publishing, trading, teaching, and partnering in the wider world. It does not prescribe private beliefs; it frames how we show up politically as a federation.

### 5.1 Pluralist Multipolar Order

NAPA assumes and affirms a multipolar world.

- We accept that there are, and will remain, multiple major power centres, cultures, and legal orders.
- We support the principle that states are juridically equal and bound, at least in principle, by norms of non-aggression and peaceful settlement of disputes (e.g. UN Charter, Bandung, Helsinki).
- We regard this pluralism as a feature to be navigated, not a temporary confusion to be crushed into a single empire or “end of history”.
- Houses keep their own convictions, but at federation level we commit to working across civilisational lines wherever this is compatible with human dignity and the Charter.

### 5.2 Peace Before Prestige

NAPA’s blue-rail stance is that peace and basic security come before prestige or dominance.

- We favour diplomacy, ceasefires, prisoner exchanges, and balance-of-power compromises over open-ended wars of choice.
- Use of force, where discussed, is treated as a last resort under strict conditions such as self-defence and genuine last-ditch protection of populations, not as a standard tool of regime change or commercial advantage.
- We recognise that great-power competition exists, but we do not celebrate it as an arena for glory; we treat it as a risk to be contained.
- Houses are encouraged to align their public projects and partnerships with de-escalatory, peace-building directions wherever they have influence.

### 5.3 Critique Blocs, Not Peoples

We reject culture-war narratives that demonise whole nations, blocs, or civilisations.

- Criticism is aimed at policies, doctrines, and power structures, not at ordinary people or broad cultural identities.
- Houses commit to language that distinguishes clearly between governments, corporate actors, and the populations they affect.
- We recognise that many people live under regimes or corporate systems they did not choose, including in our own countries.
- We are also alert to the way external powers can instrumentalise domestic grievances—funding, steering, or amplifying extreme factions, information campaigns, and “popular movements” to destabilise governments or force alignments.

This stance is not about neutrality; it is about preserving the possibility of cross-border solidarity and co-operation even when powers are in conflict, and about refusing narratives that turn entire peoples into tools or enemies.

### 5.4 Non-Alignment and Multi-Alignment

NAPA defends the right of Houses and states to avoid being locked into single-bloc loyalty.

- Non-alignment and multi-alignment are treated as legitimate strategies: maintaining co-operative ties East, West, and South without signing up to exclusive military or ideological camps.
- Houses are free to work with partners across blocs provided such work does not breach the Charter’s human-rights floor or entangle them in prohibited counterparties.
- Pressure to “pick a side or be treated as an enemy” is understood as a symptom of Multipolar Red Queen dynamics, not a moral imperative.
- Our goal is to keep multiple bridges open so that, as conditions change, there are always paths back towards de-escalation and co-operation.

### 5.5 Interdependence Without Strangulation

We favour dense, diverse interdependence but oppose using it as a weapon.

- Trade, knowledge exchange, and technical co-operation are seen as stabilising when they are mutual and non-coercive.
- We oppose the use of finance, sanctions, platforms, supply chains, or standards as tools of indiscriminate collective punishment or covert regime subversion.
- Houses seek to avoid becoming critical chokepoints in such strategies, and design their own infrastructure so that no single actor can strangle them either.
- The aim is a mesh of relationships that makes war less attractive, without turning basic infrastructure into permanent instruments of blackmail.

### 5.6 Human-Centred Tech & Hybrid-War Restraint

AI, cyber, and data systems should be governed by human-rights and non-intervention norms, not left as grey zones for hybrid warfare.

- Houses advocate, where they have a voice, for regulation and norms that constrain mass profiling, social scoring, and automated repression.
- We support international efforts to treat offensive cyber operations, autonomous weapons, and AI-driven information warfare as areas for strict restraint, transparency, and verification.
- We recognise that hybrid warfare also operates through covert support to coups, militias, polarising movements, and information operations that mobilise populations against governments to serve external interests.
- Houses do not build or operate systems whose primary purpose is offensive cyber, information, or kinetic operations for states, corporations, or armed groups.
- Our technical ambition is to make it easier to live a free, flourishing life under many regimes, not to upgrade anyone’s capacity for population control or manufactured upheaval.

### 5.7 Non-Subversion & Non-Violence

NAPA is not a militant or clandestine organisation.

- Houses and the federation do not conduct or support violent, clandestine, or coercive operations against any state or population. They do not act as militias, mercenary arms, or covert intelligence fronts.
- In particular, Houses do not serve as cut-outs, front organisations, or influence networks for externally orchestrated regime-change campaigns, “colour revolutions”, or manufactured coups, even when these are dressed as spontaneous popular movements.
- Public criticism, teaching, and civic engagement are pursued peacefully and, by default, within applicable law in each jurisdiction.
- Where laws demand active complicity in serious rights violations, members may, as a matter of individual conscience, choose non-violent civil disobedience or withdrawal of co-operation. Such acts are personal, not centrally planned campaigns.
- The primary geopolitical act of a NAPA House is to build and maintain parallel, humane institutions and to widen access to them, so that more people have real options for a dignified, de-escalatory life even in a turbulent, and sometimes manipulated, multipolar world.
---

## 6. Membership & Identity

This section sets the minimum pattern for how people enter, act within, and leave a House. Each House can add stricter or more detailed local rules, but not fall below this floor.

### 6.1 Gemini Identity Pattern

Houses follow the Gemini Identity pattern defined in §2.1.6:

- Every member has a **red-rail identity** (pseudonym + keypair) used for House governance, Commons contributions, and sensitive collaboration. Governance rights and voting attach to this identity.
- Members may also have one or more **blue-rail identities** (e.g. real-name academic, professional, business) used on mainstream platforms.

Additional membership-level norms:

- Houses treat red-rail identities as the anchor for rights and duties. One person = one red identity per House.
- Where law requires named officers or directors, Houses may keep a minimal, encrypted mapping between specific red pseudonyms and legal persons, under strict access control and with clear justification.
- There is no global directory. Requests to reveal mappings are assessed against the Charter’s human-rights and safety principles, not obeyed automatically.

### 6.2 Admission & Membership Paths

Joining a House is a deliberate, gated process, not casual sign-up.

#### Non-discrimination floor

- Admission procedures must respect a basic non-discrimination floor: no exclusion on the basis of ethnicity, sex, religion, or other protected status, consistent with internationally recognised human-rights norms.
- Houses are free to select for alignment, trust, and skill; they are not free to build discriminatory clubs.

#### Admission process (minimum pattern)

Each House defines its own process, but it must include at least:

- **Sponsorship or recommendation:** at least one existing member (preferably two) who can vouch for the candidate’s character and fit.
- **Conversation or interview:** a structured conversation with a small governance circle to explore expectations, boundaries, and alignment with the Charter.
- **Trial period:** a time-limited “provisional member” or collaborator phase, during which both sides can walk away easily.
- **Documented decision:** a short written note on why the candidate was accepted or declined, stored on the red rail.

#### Membership paths

Every House must maintain at least two concrete paths to membership, suited to different skills:

**Infrastructure path**

- The candidate deploys or stewards a self-hosted or Commons service (e.g. node, repo, training platform, treasury or monitoring tool) for at least one full cycle (e.g. a quarter), with documented handover.
- This path suits people who enjoy systems, security, engineering, or devops work.

**Operations & services path**

- The candidate takes responsibility for a House-relevant service or venture for at least one full cycle (e.g. tutoring, coaching, research, fabrication, permaculture, accounting, childcare, hospitality, local café, etc.), with peer review of their contribution.
- This path explicitly recognises that many of the most valuable members are not infrastructure specialists.

Houses may add further paths (e.g. research, pedagogy, design, mediation), but a House that only admits technical deployers is treated, at federation level, as a specialised Guild node, not a full House for governance purposes.

#### Attestation

- Full membership is attested by a non-transferable token (e.g. SBT) minted by the House to the member’s red-rail wallet.
- Provisional members and collaborators may have different markers with narrower rights and duties.

### 6.3 Member Rights

Every full member of a House has at least the following rights:

#### Voice in governance

- A meaningful say in major decisions affecting House direction, assets, and membership, via locally defined voting or deliberation processes.

#### Access to information

- Transparent access to House accounts, key governance decisions, and the current Charter version and annexes, subject to reasonable privacy constraints.

#### Fair process

- Clear, documented procedures for handling concerns, conflicts, and sanctions, with an opportunity to be heard and to respond.

#### Exit without punitive sanction

- The ability to leave the House and have membership markers updated without arbitrary fines, blacklists, or confiscation of personal property. Legitimate claims around shared assets and secrets may still apply.

#### Identity protection

- Protection of their red-rail identity consistent with the Charter’s privacy and human-rights principles. Houses seek to avoid unnecessary exposure of members to hybrid-security risks.

Houses may grant additional rights (e.g. income-sharing, housing access), but they cannot drop below this baseline.

### 6.4 Member Responsibilities & Conflicts of Interest

Membership carries concrete responsibilities. At minimum, members are expected to:

#### Maintain rail separation

- Use red-rail environments and identities for House governance and sensitive work, and avoid piping raw House data into blue-rail tools.

#### Protect operational security

- Handle keys, credentials, and sensitive information with care; follow agreed security practices; report breaches quickly.

#### Contribute in good faith

- Show up for agreed tasks, uphold House commitments, and participate in governance to the extent they can.

#### Respect the Charter floor

- Act in ways that are compatible with non-violence, human flourishing, and the protection of the Commons, even when under external pressure.

#### Conflicts of interest

Members must disclose, and where appropriate recuse themselves in relation to:

- roles, contracts, or investments that give external entities leverage over House decisions or data
- situations where personal gain is in direct tension with House or Commons interests
- close familial or romantic ties that could bias governance or hiring decisions

Each House defines a simple process for:

- registering conflicts on the red rail
- deciding when recusal or mitigation is required
- reviewing conflicts periodically.

### 6.5 Disputes & Repair

Disagreements are inevitable. The Charter favours mediation and repair, not punishment or exile, as the first response.

#### Minimum pattern

**Local first**

- Members are encouraged to resolve disputes informally where possible.
- When this fails, the issue is brought to a small, trusted group or circle designated for conflict handling.

**Documented, fair process**

Serious concerns (e.g. harassment, consistent non-performance, financial misconduct) are handled via a clear, written process with:

- a description of the concern
- a chance for all parties to be heard
- proposed remedies and time-frames
- records stored on the red rail

**Restorative bias**

- Wherever safe and appropriate, the goal is repair: clarifying expectations, making amends, adjusting roles or commitments, or agreeing to structured separation.

**Neutral help when needed**

- If a House cannot resolve a dispute internally, it may invite neutral facilitators from other Houses or relevant Guilds.
- In rare, cross-House conflicts, ad hoc panels can be convened with representatives from multiple Houses, guided by this Charter and local law.

Houses are free to define stricter or more detailed procedures, provided they embody this bias towards mediation, documented fairness, and safety.

### 6.6 Exit & Continuity of Governance

People and Houses both need to be able to exit cleanly.

#### Member exit

Members may leave a House by following a locally defined exit process that includes:

- updating or burning their membership token
- handing back or transferring House-owned assets, keys, and roles
- agreeing how to handle any shared intellectual property or outstanding obligations

Houses may, as a last resort, revoke membership where there is persistent, serious breach of Charter or House rules, after following fair process.

#### Continuity of governance

To avoid governance paralysis or capture when people leave or are unavailable:

- No single member should be a sole keyholder for critical governance or treasury functions. At least two independent keyholders (or a threshold scheme) are required.
- Houses maintain simple continuity plans for:
  - replacing officers or stewards
  - recovering from loss of a keyholder (e.g. death, disappearance)
  - keeping basic operations running during internal conflict.

A House that can no longer maintain basic governance continuity, or cannot in good faith uphold the Charter, is expected to move into Repair or Assisted mode and seek help from peers and relevant Guilds. If recovery fails, dissolution procedures (see §8.5) should be followed rather than allowing a hollow or captured House to drift on.

---

## 7. Pre-House Implementation: Living the Charter Now

This section is for individuals and proto-groups who resonate with the Charter but do not yet have a formal House. It sets a light, practicable pattern for “living NAPA” inside existing jobs, institutions, and cities.

### 7.1 Personal Red / Blue Setup

The first step is to adopt a personal dual-rail pattern, scaled to your current resources.

#### Create a red-rail environment

- Ideally: obtain or repurpose a dedicated laptop or workstation as your red machine.
- Install a hardened operating system, enable full-disk encryption, and avoid installing mainstream surveillance-heavy apps.
- Use it only for: governance experiments, sensitive writing, research, Commons code, and early financial tools you control.

#### Keep a blue-rail environment

- Continue using your existing laptop / phone for university, employment, social media, and client work.
- Treat it as “contaminated by default”: do not store raw red-rail data or keys here.

#### If two devices are not yet possible

- Use dual-boot, strict virtual machines, or clearly separated user accounts and browsers as an interim measure.
- Document an upgrade path towards full physical separation when resources allow.

#### Identity separation

- Create a red-rail pseudonym and email / Matrix / Signal handle. Use only on the red environment.
- Keep your existing real-name identities as blue-rail. Do not cross-log-in between the two.

### 7.2 Early Commons & Capital Hygiene

Before any House is formalised, you can start behaving as if the Commons and your capital flows matter.

#### Commons seed

- Create a private Git repository or equivalent on your red-rail environment.
- Begin collecting and structuring:
  - code and tools you intend to share
  - documents (theory, protocols, templates)
  - diagrams and designs
- When ready, mirror selected artefacts to a public platform (e.g. GitHub) as read-only copies, keeping primary development and private notes on the red rail.

#### Platform hygiene

- Apply the NAPA Power Test in miniature to your current platforms: email, storage, payment processors, social media, cloud tools.
- Note which would be catastrophic to lose, and where there are healthier alternatives.
- Start small, reversible migrations away from the worst offenders (e.g. replacing one critical tool with a self-hosted or less extractive option).

#### Capital hygiene

- List your current funding and income streams on the red rail: employers, grants, platforms, clients.
- Flag any that depend heavily on surveillance, offensive security, predatory extraction, or hybrid-war rails.
- Sketch a 6–12 month roadmap to reduce reliance on those sources and increase income tied to teaching, making, care, or Commons-based services.

### 7.3 Self-Assessment & Health Tracking

Even before a House exists, you can use a simple analogue of the H index to pace your own life and commitments.

#### Quarterly self-review

Every few months, rate yourself on three axes from 0 to 1:

- how often you operate in a “Ψ-band” between rigidity and chaos
- how quickly you learn and adapt from feedback
- how much integrity you feel between your work, values, and relationships

Average these to get a personal H.

#### Mode as pacing tool

Use your H to choose a mode, echoing House modes:

- **Deploy (H > 0.7):** you can safely add one or two experiments (e.g. a new client, a small infra project).
- **Maintain (0.5–0.7):** hold steady; refine habits and systems; avoid big new obligations.
- **Repair (0.3–0.5):** simplify, say “no” more often, rest, and focus on basic health and infrastructure.
- **Assisted (H < 0.3):** actively seek help from trusted people, professionals, or proto-House peers; pause major changes.

This is not a moral score; it is a pacing instrument to reduce self-exploitation and overreach while you are building foundations.

### 7.4 Implementation Playbooks in the Commons

The Charter deliberately stays light on “how-to” detail. Practical recipes for living it sit in evolving Commons playbooks, including:

- device hardening and dual-rail set-up
- starting and funding proto-Houses within existing jobs and institutions
- red-rail collaboration patterns for research, teaching, fabrication, and care work
- migration guides away from fragile or extractive platforms
- templates for early governance, mutual-aid circles, and shared treasuries

Individuals and proto-Houses are encouraged to:

- adapt these playbooks to their context,
- document what works and what fails, and
- contribute improved versions back to the Commons, so that future Houses can start from a stronger, more humane baseline.
---

## 8. Amendment, Interpretation, Emergency & Dissolution

This section explains how the Charter evolves, how to read it when clauses clash, and what happens in crises or when Houses end.

### 8.1 Canonical Version & Versioning

The authoritative Charter text exists as a versioned Markdown file: `NAPA_Charter_vX.Y.md`.

Each canonical version is:

- pinned to decentralised storage (e.g. IPFS / Arweave)
- hashed (e.g. SHA-256)
- registered in an on-chain Charter Registry with:
  - version number
  - content identifier (CID)
  - hash
  - `previousVersion`
  - ratification timestamp

Older versions remain immutable and publicly auditable; only one version at a time is recognised as current.

### 8.2 Amendment Process

Amendments exist to correct drift, not to chase fashion.

#### Proposal

- Any House may propose an amendment.
- Proposals are published as diffs against the current canonical text, with:
  - a short rationale
  - an MRQ impact note explaining how the change interacts with Multipolar Red Queen dynamics and hybrid security pressures, and why it does not introduce new capture points.

#### Deliberation

- Proposals are circulated to all registered Houses with a minimum deliberation period defined in Commons guidelines.
- Houses are encouraged to discuss proposals in assemblies and Guilds, and to publish their reasoning where safe.

#### Ratification

- Adoption requires at least a two-thirds supermajority of all registered Houses, with a minimum quorum defined in Commons guidelines (e.g. at least five Houses voting).
- Each House has one vote; federated sub-units do not multiply votes.

#### Registration

Once ratified, the new version is:

- uploaded to decentralised storage
- hashed
- registered in the Charter Registry, pointing to the previous version

Houses that cannot in good faith accept a ratified Charter may move into Repair, fork under a clearly different banner, or dissolve, but may not quietly ignore the change while still claiming NAPA alignment.

### 8.3 Interpretation Rule

No text can anticipate every edge case. When clauses seem to conflict or gaps appear, Houses interpret the Charter using the following compass:

- Prefer the reading that best protects:
  - human autonomy and agency
  - House sovereignty within a co-operative federation
  - the openness and integrity of the Commons
  - operational resilience and safety for members
- Prefer the reading that reduces capture by states, platforms, or concentrated capital, and that encourages peaceful, parallel experimentation rather than coercive uniformity.
- Where Houses diverge in interpretation on important points, they are encouraged to document their reasoning and, if needed, bring the issue to assemblies or Guilds as a candidate for explicit amendment.

This rule is guidance for good-faith actors, not a loophole for ignoring plain text.

### 8.4 Emergency Mode

Crises happen: legal attacks, platform failures, natural disasters, personal danger. The Charter allows Houses to bend some procedures without breaking core commitments.

#### Declaration

- A House may declare Emergency Mode when acute events make normal operation impossible or clearly unsafe.
- The declaration is recorded on the red rail with:
  - date and trigger
  - which procedures are being temporarily relaxed
  - who authorised the decision

#### Boundaries

Even in Emergency Mode, Houses may not breach core commitments to:

- non-violence
- protection of basic human dignity
- safeguarding the Commons and members from gross exploitation or betrayal

Emergency measures are about flexibility in process (quorums, timelines, technical requirements), not licence for abuse.

#### Time-boxing & review

- Emergency Mode is time-limited; a review point is set at declaration (e.g. 30–90 days).
- At review, the House either:
  - returns to normal procedures,
  - refines and re-declares Emergency Mode with updated justification, or
  - seeks help from other Houses or relevant Guilds.

#### External visibility

- Where safe, Houses in Emergency Mode are encouraged to quietly signal this to Commons stewards or trusted peers, so mutual aid and advice can be offered.

### 8.5 House Dissolution

Houses are meant to be resilient, not immortal. Dissolution is preferable to hollow drift or capture.

#### Decision to dissolve

- A House may decide to dissolve by a supermajority of its members, according to locally defined rules that respect this Charter.
- Dissolution is also considered when:
  - the House can no longer maintain basic governance or H tracking, or
  - it cannot in good faith uphold the Charter and chooses not to fork under a different banner.

#### Handling assets and liabilities

- Physical and financial assets are distributed according to the House’s legal wrapper and locally agreed rules, subject to applicable law.
- Personal property is returned to members; shared obligations are settled as far as possible.

#### Commons contributions

- Code, documentation, designs, and other contributions already placed in the Commons remain there under their existing open licences. They do not vanish with the House.
- Where safe and lawful, remaining useful artefacts are archived or transferred to other Houses or Guilds.

#### Records

- A concise dissolution report is recorded on the red rail and, where appropriate, in the Charter Registry or Commons docs, so others can learn from the experience.
- The wider federation persists as long as at least two Houses continue under this Charter.

### 8.6 Translations

The Charter is intended for use across languages and legal cultures.

- The canonical text is maintained in a single primary language. In case of conflict, this version governs.

Official translations are:

- stored separately, each with its own content identifier and hash
- registered in a simple mapping (`languageCode → translationCID, hash, ratificationTimestamp`)

Houses are encouraged to:

- translate the Charter into their working languages
- note any places where cultural or legal context makes wording awkward, and feed those back as candidates for clarification or amendment

Translations are treated as faithful renderings of the canonical text, not as opportunities to change its meaning locally.
