# fint-core-information-model

The FINT core team's edition of the information model pipeline, forked
from [FINTLabs/fint-model](https://github.com/FINTLabs/fint-model)
(where the original Java/C# generator lives on). One repo owns the
whole chain:

```
EA XMI ─► metamodel.json ─► Kotlin library
```

## Layout

```
generator/   Go tool that parses the EA export and emits the sources
library/     the Kotlin library: generated sources (committed) + tests
```

Generated sources are committed, so every model bump and generator
change lands as a reviewable diff. CI keeps the stages welded
together: the committed XMI fixture must produce the golden
`metamodel.json` byte for byte, the committed Kotlin must match what
the same-commit generator produces (drift gate), and the library must
compile and pass its tests.

## Usage

```bash
cd generator

go run . -t f33dfb9e704d3fd31429e8c74f34ea4cbb5b88ac metamodel -o metamodel.json

go run . generate --from-json testdata/golden/programomrade-fag-f33dfb9e/metamodel.json \
  --out ../library/src/main/kotlin

gradle -p ../library build
```

## The library

One class per model type — no `Elev` / `ElevResource` split — with all
model metadata reachable statically, from instances, and from strings,
without reflection:

```kotlin
val meta = FintModel.byPath("utdanning", "elev", "elev") ?: throw NotFound()
meta.isIdField("systemid")

val elev: FintResource = deserialize(payload)
elev.visitIdentifikators { field, value -> index.put(field, value) }
elev.identifikatorverdi("systemid")
elev.idFor("S-1")
// ("systemId", "S-1")

mappe.visitNested { field, nested -> mapLinks(nested) }
mappe.removeSelfLinks()

val relation = Elev.relations.first { it.name == "person" }
relation.targetName
relation.targetIn(FintResourceRef.of("utdanning", "elev", "elev"))
// FintResourceRef("utdanning", "elev", "person")
relation.resolveLink("person/fodselsnummer/ABC%2FDEF")
// Link(idField = "fodselsnummer", idValue = "ABC%2FDEF")
```

The essentials:

- **Immutable**: attribute properties are `val`; the `links` map
  (`addLink`) is the only mutable surface. Cached entities are
  thread-safe. `equals`/`hashCode`/`copy()` deliberately ignore links.
- **Metadata companions** on every concrete type (`ref`, `attributes`;
  resources add `path`, `name`, `isCommon`, `idFields`, `relations`),
  plus the generated `FintModel` registry:
  `byPath(domainName, packageName, resourceName)` answers REST routing,
  and `byPath(ref)` does the same for a `FintResourceRef`;
  relations are walked via `relation.targetMetadata`.
- **Common resources have no path.** `felles:Person` is served under
  the domain and package of whoever links to it, so it reports
  `path = null`, `isCommon = true` — never an endpoint that doesn't
  exist. `Elev.Metadata.relationPath("person")` resolves it against the
  owner: `utdanning/elev/person`. When the owner is itself common, pass
  the path it was reached through:
  `Person.Metadata.relationPath("parorende", "utdanning/elev/person")`.
  `byPath` answers for common resources under every domain and package.
- **Relations carry baked data**: `targetPath` for link building (`null`
  when the target has no path of its own — use `relationPath`),
  `targetName` for which resource is on the other end,
  `multiplicity` with `required`/`many` flags, and
  `bidirectional` (`null` means unidirectional) with the inverse
  relation's multiplicity.
- **A relation is named for its role, not its target.** 125 of the
  registry's 500 relations disagree with the resource they point at:
  `elev` targets `elevforhold`, and `gruppemedlemskap` targets four
  different resources depending on who declares it. `name` reads links
  off a payload, `targetName` says what is on the other end. It is
  `null` for the two targets that are no resource of their own,
  Grepreferanse and Vigoreferanse, which are exactly the two whose
  `targetIdFields` is empty.
- **`FintResourceRef` is the typed serving location**: the three
  segments of `utdanning/elev/elev`, not to be confused with
  `FintTypeMetadata.ref` (`"utdanning-elev:Elev"`), which names a type
  rather than a location. `metadata.refIn(context)` and
  `relation.targetIn(context)` are the typed forms of `pathIn` and
  `relationPath`, so callers stop splitting path strings. `context` is
  where the resource declaring the relation is served, which is what a
  common target resolves against. Both answer `null` when no ref can be
  formed: a target outside the model, a resource served inside another
  one, or a path that is not three segments (`felles/kodeverk/iso/*`,
  which `byPath` cannot address either).
- **`FintResourceRef.of` makes a ref from three names.** It removes
  the whitespace around each name and makes each name lower case, so
  two spellings of the same resource give equal refs. The constructor
  is internal. Code outside the library uses `of`.
- **Identity reads both ways.** `identifikatorverdi(field)` gives the
  value held by a field; `idFor(value)` gives back the field and the
  value for a value you already hold, matched exactly, first id field
  in declared order when two hold the same one. Neither looks at
  nested resources.
- **Nested resources are reachable without reflection.** A resource
  held in a field carries links of its own —
  `Personalmappe.journalpost`, `.part`, `.skjerming`. `visitNested`
  hands each one to a visitor with its field name, lists element by
  element, unset fields skipped. It goes one level, so recurse through
  it to walk a whole tree.
- **`Link` stores the parsed form** (`idField` + `idValue`, or
  `unresolved` verbatim). Read hrefs with `relation.resolveLink(href)`:
  the id value is the last segment, the id field the one before it,
  validated against the target's declared id fields. Hrefs cross the
  wire percent-encoded, so an id value is exactly one segment and the id
  is positional, as in any other URL — the model doesn't find the id, it
  confirms it. An href naming no declared id field, like a Grep
  reference, stays unresolved instead of having one invented. There is
  no href-only parser: an id field is only an id field if the target
  declares it.
- **A malformed href is refused, not repaired.** A sender still writing
  `.../fodselsnummer/ABC/DEF` unencoded resolves to nothing rather than
  silently yielding `DEF`, so the fault surfaces at the sender. To tell
  that apart from an href that was never resolvable, check
  `link.unresolved != null && relation.targetIdFields.isNotEmpty()`.
- **The library holds no codec.** `resolveLink` never decodes and
  `href(baseUrl, path, encodedIdValue)` never encodes — which codec
  produced an href, and whether an ingress or gateway already decoded
  it, is knowledge the caller has and this library does not. The split
  has to happen while the value is still encoded anyway, or a `%2F`
  inside it would already have become a structural `/`. Pass `baseUrl`
  empty for a root-relative href.
- **Self links are rebuilt, not stored.** A self link says what
  `metadata.path` and the id fields already say, so storing one
  duplicates what is stored anyway — once per id field, and again for
  every node of a nested tree. `removeSelfLinks()` strips them on the
  way into storage, from the resource and everything held below it,
  however deep; build them again on the way out from `path` and
  `visitIdentifikators`. The relation name is `FintResource.SELF`, and
  no model type declares a relation by it.
- **Dates are `java.util.Date`**, for both `date` and `datetime`: the
  instant named by the documented wire format, ISO 8601
  `YYYY-MM-DDThh:mm:ssZ`. Jackson's default date handling reads any
  ISO 8601 form or epoch millis into it.
- **Zero runtime dependencies** beyond `kotlin-stdlib`.
  Deserialization is constructor-based, so consumers
  need `jackson-module-kotlin` (auto-registered in Spring Boot Kotlin
  apps).
- `abstrakt` model types are interfaces; everything else is a data
  class over the pre-flattened attribute list from the JSON.

## metamodel.json

Canonical, language-neutral snapshot of the model (schema 1.2):
components → types → pre-flattened attributes and relations,
`"component:Name"` cross-references, UML multiplicities shipped as
both the source string and the derived kind (`EXACTLY_ONE`,
`ZERO_OR_ONE`, `ONE_OR_MORE`, `ZERO_OR_MORE`). Dangling references
fail the build — a model that doesn't make sense never generates.
See `generator/testdata/golden/programomrade-fag-f33dfb9e/metamodel.json` for the real
thing and `generator/common/metamodel/schema.go` for the schema.

## Releases

Versions are plain semver starting at `0.x` while the API settles;
each release states which model version it was generated from.
Publishing goes to [repo.fintlabs.no](https://repo.fintlabs.no) as
`no.novari:fint-core-information-model`:

```kotlin
repositories {
    maven("https://repo.fintlabs.no/releases")
}
dependencies {
    implementation("no.novari:fint-core-information-model:<version>")
}
```

The release workflow re-verifies the drift gate and the full test
suite before publishing — a release is always exactly what's
committed.

## Author

[FINTLabs](https://fintlabs.no)
