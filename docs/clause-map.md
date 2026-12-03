# Clause-to-phase map

Unicode Standard Annex #9, Unicode Bidirectional Algorithm, revision 52, dated 2026-09-01, part of Unicode 18.0.0. The pinned copy is `references/tr9-52.html` (`https://www.unicode.org/reports/tr9/tr9-52.html`). The undated latest URL `https://www.unicode.org/reports/tr9/` is not the pin.

No corrigendum of this revision is pinned. Revision 51 is an earlier edition and is not imported.

## How this ontology refers to others

The queue edge is markup. The spine imports gUFO and markup only.

| Document | Cited edition | Ontology and modeled edition | Test and row |
|---|---|---|---|
| gUFO | gUFO 1.0.0 | `http://purl.org/nemo/gufo#` | Import. Not a reference-table choice. |
| markup | the middle ontology | `https://hiltonroscoe.com/ns/gufo/markup#` | Import. The queue edge. Publication, formal language, constraint, violation, amends, and alignsWith stay there. |
| UAX #9 | revision 52, 2026-09-01, Unicode 18.0.0 | this ontology | The pin. "Latest" is not a dated edition. |
| The Unicode Standard | Version 18.0.0. The annex is part of that version. Conformance clause C18, directionality, newline guidelines, Arabic digits, and bidi mirroring are the cited chapters | none | T4. Citation in the spine A-box. Not an import. |
| UAX #41 | revision 38, the common-references annex linked from the pinned HTML (`tr41-38.html`) | none. `gufo-uax41` has no ontology | T4. Citation. The bibliography of this annex is that document. Not an import. |
| Unicode Character Database | the database for Unicode 18.0.0, cited as [UCD], including `Bidi_Class`, `Bidi_Paired_Bracket`, `Bidi_Paired_Bracket_Type`, `Bidi_Mirrored`, and the bidi test files | none | T4. Citation. The algorithm reads that database. Not an import. Not a named shared owner. |
| UAX #14 | mentioned from the shaping note | none | Not incorporated. Not an import. |
| UAX #31 | mentioned from the plain-text note | none | Not incorporated. Not an import. |
| UTS #55 | mentioned from the higher-level-protocol examples and the plain-text note | none | Not incorporated. Not an import. |
| UTR #36 | mentioned as security background | none | Not incorporated. Not an import. |
| HTML5 and CSS writing modes | mentioned as markup that can stand in for explicit formatting characters | none | Not incorporated. Not an import. The example is not an element class. |
| RFC 5893 | mentioned in a note under the URL example | none | Not incorporated. Not an import. |

Private-use characters may be given a different value of an existing bidirectional type. That assignment does not add a type name and is not a second edition. Unassigned characters receive a strong type that a later version may change. Those assignments stay in the character database.

## Phases

| Phase | Module | Leaves |
|---|---|---|
| P1 | `ontology/foundational.ttl` | None. The spine declares no domain class. |
| P2 | `ontology/bidirectional-types.ttl` | `3-2-bidirectional-character-types` encoded. |
| P3 | `ontology/override-status.ttl` | `3-1-1-basics` encoded. |
| P4 | `ontology/rules.ttl` | `3-3-resolving-embedding-levels` encoded. `3-4-reordering-resolved-levels` encoded. `3-1-2-matching-explicit-directional-formatting-characters` recorded. `3-1-3-paired-brackets` recorded. |
| P5 | `ontology/higher-level-protocols.ttl` | `4-3-higher-level-protocols` encoded. |

The leaf enumeration is `ontology/clauses.ttl`. Coverage is `ontology/coverage.ttl`. One entry per leaf. Predicates are the `cov` vocabulary at `https://hiltonroscoe.com/ns/gufo/coverage#`. Individuals stay in this namespace, and coverage local names use `Coverage-`.

## Leaf rules

- `3-2-bidirectional-character-types` is the type inventory in Table 4. The twenty-three type names are one class of abstract individuals, closed by enumeration, and partitioned into strong, weak, neutral, and explicit formatting. BD8 and BD10 name two subsets of the explicit formatting types. The per-character assignment is the character database, not a class in this namespace.
- `3-1-1-basics` is BD6 and Table 2, the three directional override states, closed by enumeration. BD1 names the same type inventory as the preceding leaf. BD2, BD3, BD4, BD5, and BD7 quantify over a character sequence (a numeric depth bound, parity of a level, and a maximal run). They are not separate leaves and they are not a second class of characters.
- `3-3-resolving-embedding-levels` is the named resolving rules P1–P3, X1–X10 (including X5a, X5b, X5c, and X6a), W1–W7, N0–N2, and I1–I2. The child headings of that section are this leaf, not further leaves. Each rule is an abstract individual. The ontology names the rule. It does not compute the rewrite.
- `3-4-reordering-resolved-levels` is the named reordering rules L1–L4, the same way.
- `3-1-2-matching-explicit-directional-formatting-characters` is recorded. BD9 and BD11 are ordered counter scans.
- `3-1-3-paired-brackets` is recorded. BD14–BD16 and the bracket table in the character database are the pairing tables. They are not copied and they are not a SHACL shape over that file.
- `4-3-higher-level-protocols` is HL1–HL6. UAX9-C2 says these are the only permissible higher-level protocols. The examples under 4.3.1–4.3.3 are not separate leaves.
- Other sections of the annex are not leaves of this claim. Section 4.2 says conforming systems generally fall into four classes, which does not force a closed set. UAX9-C1 requires the display order of the named rules; it does not add a class beside those rules.
- Status is `encoded` or `recorded` for the leaves above.
- `recorded` needs `nonAxiomatizationRationale`. The rationale names the ordered scan or the character-database table. It does not use a boilerplate sentence.
- Pin the edition in `references/` before adding a leaf. The gate re-extracts each HTML file there. `ontology/extracted-manifest.txt` is that extraction. `ontology/provisions.tsv` is the requirement rows. This HTML has no uppercase RFC 2119 requirement word, so the provisions table is empty.
- Competency questions live in `cq/`. A negative is `cq:form` `inconsistency`. An expected count of 0 does not pass.

## Type / token

A bidirectional character type is an abstract individual, not a character and not a type of characters. The class is equivalent to the twenty-three names in Table 4. Particular: abstract individual. Stereotype: `gufo:AbstractIndividualType`.

A directional override state is an abstract individual. This revision defines three. Particular: abstract individual. Stereotype: `gufo:AbstractIndividualType`.

A named rule is an abstract individual. Applying the rule to a paragraph would be an event. That event is not this class, and this ontology does not declare it. Particular: abstract individual. Stereotype: `gufo:AbstractIndividualType`.

A higher-level protocol is an abstract individual. The six names are the only ones this revision permits. Applying one would be an event. That event is not this class. Particular: abstract individual. Stereotype: `gufo:AbstractIndividualType`.

The four inventories are pairwise disjoint. A type is not a rule, a protocol, or an override state.

The annex that states the algorithm is an individual of `markup:NormativePublication` in the host role. It is not a new publication kind.
