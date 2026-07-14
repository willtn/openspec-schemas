<!--
Delta spec template for a change.

This template demonstrates 4 delta section types; use them as needed:
- ADDED / MODIFIED / REMOVED / RENAMED
File name and location: openspec/changes/<change-name>/specs/<capability>/spec.md
(`<capability>` matches the openspec/specs/<capability>/ directory name)

Hard format rules (OpenSpec validates these):
- A Requirement sentence MUST contain `SHALL` or `MUST`
- Each Requirement MUST have at least one `#### Scenario:`
- Scenarios MUST use level-4 (`####`); level-3 or bullets will silently fail
-->

## ADDED Requirements

<!-- New behavior. List the new Requirements this change adds to the capability. -->

### Requirement: <!-- requirement name -->
<!-- requirement text — must contain SHALL or MUST -->

#### Scenario: <!-- scenario name -->
- **WHEN** <!-- condition -->
- **THEN** <!-- expected outcome -->

---

## MODIFIED Requirements

<!--
Modify an existing Requirement. **MUST use exactly the same normalized header as in
openspec/specs/<capability>/spec.md** (compared case-sensitively after trimming); otherwise
the delta apply at archive time will fail because it can't find the matching requirement.

**MUST paste the full modified content** (not just a diff), because OpenSpec archive
applies MODIFIED via full-text replacement.
-->

### Requirement: <!-- same header as in the existing spec -->
<!-- the full modified requirement text — contains SHALL or MUST -->

#### Scenario: <!-- scenario name (may be added or modified) -->
- **WHEN** <!-- condition -->
- **THEN** <!-- expected outcome -->

---

## REMOVED Requirements

<!--
Remove an existing Requirement. MUST include Reason and Migration notes so reviewers
understand why it's being removed and how existing references should migrate.
-->

### Requirement: <!-- the header to remove, identical to the existing spec -->

**Reason**: <!-- why it's being removed -->

**Migration**: <!-- how existing callers/dependents should adjust -->

---

## RENAMED Requirements

<!--
Rename a Requirement header. Fixed format: FROM / TO using code-fence headers.
If the name changes AND the content changes, list the name change under RENAMED **and**
write the full content again under MODIFIED using the **new** header.

Apply order at archive time: RENAMED → REMOVED → MODIFIED → ADDED
-->

- FROM: `### Requirement: <Old Name>`
- TO: `### Requirement: <New Name>`
