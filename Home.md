# 1. Why SHACL?

## 1.1 What problems it solves, typical use cases, who should use it

### 1.1.1 The problem SHACL solves (in plain terms)

RDF lets you say almost anything about anything. That freedom is powerful—but it also means your data can become messy, inconsistent, or incomplete. Teams end up asking:

* “Did every `ex:Person` get a name and a birth date?”
* “Are our identifiers IRIs, not strings?”
* “Did we accidentally use the wrong vocabulary term?”
* “Do phone numbers match our expected format?”

**SHACL (Shapes Constraint Language)** solves this by letting you **describe what “good” data looks like** and then **validate** any RDF graph against that description. Think of it as **unit tests for your data**:

* You define **shapes** (rules) for the nodes you care about.
* A validator checks your data graph and returns a **report** of warnings/errors.
* You can block bad data from moving further down your pipeline or help authors fix issues early.

### 1.1.2 Why not just use schemas, OWL, or documentation?

* **Documentation** explains intent but can’t enforce it.
* **OWL** is about **logical entailment** (what *follows* from your data) rather than strict data quality rules (e.g., “must have exactly one label in English”). OWL can’t comfortably express many pragmatic constraints you need in practice (exact cardinalities across properties, regex patterns, cross-field checks, “closed world” expectations).
* **SHEx** is a compact schema language that also validates RDF; many teams find **SHACL** fits better when they want:

  * Gradual adoption (start with a few property checks, scale up),
  * Integration with SPARQL and custom business rules,
  * Broad tooling support across Java, Python, and data platforms.

In short: **OWL reasons; SHACL validates.** They’re complementary, and often used together.

---

### 1.1.3 Typical use cases (with tangible wins)

1. **Ingest validation for data pipelines**
   Before new RDF lands in your triplestore or knowledge graph, run SHACL to catch:

   * Missing required fields (e.g., `rdfs:label`),
   * Wrong datatypes (e.g., string where a date is expected),
   * Out-of-vocabulary values (e.g., country codes must be from a controlled list).
     **Outcome:** fewer downstream surprises, easier debugging, higher trust in reports and analytics.

2. **Contract between publishers and consumers**
   Treat shapes as a **data contract**. Publishers validate before delivering; consumers validate on arrival.
   **Outcome:** predictable integrations, less back-and-forth about “what does valid mean?”

3. **Metadata quality for catalogs and FAIR data**
   Repositories and catalogs (research data, cultural heritage, gov open data) use SHACL to enforce minimal metadata: title, creator, license, access rights, identifiers.
   **Outcome:** better findability, compliance with FAIR/organizational policies.

4. **Interoperability across vocabularies**
   When blending vocabularies (schema.org, DCAT, PROV, OBO), SHACL checks your chosen profile: which properties are required/optional, what controlled terms are allowed.
   **Outcome:** consistent modeling across diverse sources.

5. **Authoring assistance in UIs**
   Form builders and editors use shapes to drive validation as users type: cardinalities, regex patterns (emails, phone numbers), language tags, and “closed” shapes (no unexpected properties).
   **Outcome:** fewer invalid records created in the first place.

6. **Governance & compliance gates**
   Plug SHACL into CI/CD (GitHub Actions, GitLab CI, Jenkins). Fail a build if data or shapes regress.
   **Outcome:** data quality becomes measurable and enforceable, not aspirational.

7. **Migration & refactoring safety net**
   When refactoring a model or migrating stores, run SHACL to ensure critical invariants still hold (e.g., “every `Project` still has a responsible `Agent`”).
   **Outcome:** confidence during change.

8. **Enrichment and rule-based checks** (advanced)
   With SHACL-SPARQL and SHACL Rules, express custom constraints (cross-field comparisons, “if A then B”) and even derive new triples.
   **Outcome:** encode business logic near the data, keep rules versioned and testable.

---

### 1.1.4 Concrete problems SHACL handles well

* **Cardinality:** `ex:Person` must have exactly one `foaf:name` (`sh:minCount = 1`, `sh:maxCount = 1`).
* **Datatypes:** `ex:birthDate` is an `xsd:date`, not a string.
* **Node kinds:** IDs must be IRIs, not blank nodes (or vice versa).
* **Class membership:** `ex:author` values must be instances of `schema:Person`.
* **Controlled lists:** `ex:countryCode` must be in `("GB","FR","RO", ...)`.
* **Patterns:** `ex:email` must match an email regex; `ex:identifier` follows a prefix rule.
* **Nested structure:** If a `Dataset` has a `distribution`, that distribution must itself satisfy a `DistributionShape` (via `sh:node`).
* **Closed shapes:** Disallow properties outside an approved set (with exceptions via `sh:ignoredProperties`).
* **Cross-property logic (with SHACL-SPARQL):** If `ex:startDate` exists, it must be before `ex:endDate`.

---

### 1.1.5 Who should use SHACL?

* **Data engineers / pipeline owners** who need hard quality gates before loading to production.
* **Knowledge graph modelers** who want a reproducible, testable way to encode modeling decisions.
* **Product teams building data-driven features** that depend on consistent shapes (search, recommendations, analytics).
* **Data stewards / governance leads** who must enforce policies and track conformance over time.
* **Researchers and archivists** curating metadata with community profiles (DCAT, schema.org, Dublin Core).
* **Tool and UI developers** who want instant feedback during data entry.

If you work with RDF (or will consume RDF from others), SHACL is a strong fit.

---

### 1.1.6 Quick mental model: how it feels in practice

* You maintain a **“shapes graph”** (your rules) alongside your **“data graph.”**
* You run a validator (CLI, library, or UI).
* You get a **validation report** listing **focus nodes**, **paths**, messages, and severities.
* You fix data (or the shape), re-run, and check green.
* You version shapes, review them like code, and automate in CI.

---

### 1.1.7 What you *don’t* need to decide now

* You don’t have to model everything day one. Start with the **80/20 constraints** (cardinality, datatype, class, patterns).
* You can adopt **gradual severities**: begin with **Warnings** to learn, then promote to **Violations** once the team is ready.
* You can mix SHACL with **OWL** reasoning and **SHEx** (some teams do).

---

### 1.1.8 TL;DR

Use SHACL when you want **consistent, trustworthy RDF**—with rules that are **explicit, testable, and automatable**. It turns “we hope the data is fine” into “we know it is,” and that confidence scales from a single dataset to an enterprise knowledge graph.

