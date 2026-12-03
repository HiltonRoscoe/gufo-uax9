# gUFO-Unicode Bidirectional Algorithm

A gUFO specification ontology. Namespace `https://hiltonroscoe.com/ns/gufo/uax9#`. Turtle prefix `uax9`.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary. Glossary generation, content-model automata, and infoset lowering are not part of the harness. Add them here only when this specification needs them.

## Edition

Unicode Standard Annex #9, Unicode Bidirectional Algorithm, revision 52, dated 2026-09-01, part of Unicode 18.0.0. The pinned copy is `references/tr9-52.html` (`https://www.unicode.org/reports/tr9/tr9-52.html`). The undated latest URL is not the pin.

The spine cites the Unicode Standard, Version 18.0.0, UAX #41 revision 38, and the Unicode Character Database for Unicode 18.0.0. None of those three is imported. UAX #14, UAX #31, UTS #55, UTR #36, HTML5, CSS writing modes, and RFC 5893 are mentioned and are not incorporated.

The gate re-extracts each `.html`, `.htm`, `.xhtml`, `.xml`, and `.txt` file in `references/` and compares it with `ontology/extracted-manifest.txt` and `ontology/provisions.tsv`. This HTML has no uppercase RFC 2119 requirement word, so the provisions table is empty. `gufo-harness-html` is already a test dependency. A PDF edition adds `com.hiltonroscoe.gufo:gufo-harness-pdf` and is not part of that comparison.

## Gate

```powershell
.\ci\gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the use-rules audit, the competency catalog, and a coverage entry for every leaf. The catalogs under `cq/` are the question list. A negative is an inconsistency probe. A phase passes only when all of them pass. The sibling checkout `../gufo-markup` supplies the markup import.

Definitions in the Turtle are original wording. `uax9:specQuote` is declared and unused.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.

## Layout

```
references/tr9-52.html                         pinned UAX #9 revision 52
ontology/foundational.ttl                      Phase 1 spine. Imports gUFO and markup. No domain class
ontology/foundational-abox.ttl                 citation individuals for the pin and the cited works
ontology/bidirectional-types.ttl               Phase 2. Twenty-three character types, closed enumeration
ontology/bidirectional-types-abox.ttl          no further individual; a twenty-fourth type is a probe
ontology/override-status.ttl                   Phase 3. Three directional override states
ontology/override-status-abox.ttl              no further individual; a fourth state is a probe
ontology/rules.ttl                             Phase 4. Thirty-three named rules
ontology/rules-abox.ttl                        no further individual; a thirty-fourth rule is a probe
ontology/higher-level-protocols.ttl            Phase 5. HL1 through HL6
ontology/higher-level-protocols-abox.ttl       no further individual; a seventh protocol is a probe
ontology/clauses.ttl                           seven leaves
ontology/coverage.ttl                          one Coverage- entry per leaf
ontology/extracted-manifest.txt                re-extraction of references/
ontology/provisions.tsv                        requirement rows from that extraction
cq/                                            competency-question catalogs the gate executes
docs/clause-map.md                             clause to phase map
tests are under src/test/java
skills/ontology-inconsistency-triage/
skills/ontologize-spec/
skills/eventb-spec-reading/
ci/gate.ps1
eventb/                                        Camille developments and eventb/coverage.ttl
```

The twenty-three bidirectional character types, the three override states, the thirty-three named rules, and the six higher-level protocols are abstract individuals. The initiator-matching scans and the bracket pairing table are recorded in the ontology: they are ordered scans over the character database, and this ontology does not copy that table. Modules of this specification import the spine. Do not add classes to another specification's namespace.

Each later phase is one module, one A-box, and one catalog. A normative production is encoded, or recorded with a rationale that names an expressivity limit.

## Event-B

The Bidirectional Algorithm is read as Camille under `eventb/`. Each directory is one development: a context, an abstract machine, and a concrete machine that adds a flag. `eventb/coverage.ttl` is the registry. It imports `https://hiltonroscoe.com/ns/gufo/eventb-coverage#` and the ontology does not import it. Rodin saves are not committed. `.github/workflows/eventb.yml` runs the proof.

A rule name stays an abstract individual. The machines do not reclassify it as an event. Levels, character classes, override state, counters, and bracket results are variables of the machine when the rules document does not import the module that names the corresponding class. Those constants are not the OWL individuals, and they do not add or drop a member of a closed enumeration.

Levels run from 0 through 126, one past max_depth. Least odd, least even, and the implicit steps are total functions with a ground axiom at each level. The overflow counts and the matching counters use the same finite successor and predecessor, with one top element for a count above max_depth. The bracket stack runs from empty through 63. A character sequence and an offset are variables, as in the UAX #29 walks: the scan is enabled when the offset lies in the sequence, and the event assigns the function of that pair. The directional status stack is a sequence plus a height from 0 through max_depth+2. L2 reverses the current line and steps a level cursor down toward the lowest odd level. HL1 through HL6 stay recorded where the annex allows more than one after-state. The visual placement left open by X9 stays recorded for the same reason.
