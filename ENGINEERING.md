# ENG-001 · Product engineering

Applies to every new product, variant and revision. Start existing products at their next change. For software, document supported environments, compatibility, setup, rollback and recovery. Explain any inapplicable physical checks.

Record host, storage, peripherals and configuration versions. Verify restart and recovery after a module change. Exclude credentials.

## Revision record

Copy this section to engineering/<product>/<revision>.md. Keep prior records intact. Link shared evidence only where it covers this configuration. Use an approved private location for sensitive evidence.

Product / variant · revision · owner · date · previous record · source commit

For each section record Open, Pass, Fail or N/A with reason. Include the evidence location. Separate proposed values from verified measurements.

### Hardware specifications

List part IDs, quantities, materials, thread, length, insert and connector specifications, board revision and electrical requirements.

Status and evidence — Open

### Manufacturing tolerances

Record critical dimensions in mm, allowable limits, process, material, orientation, measuring tool and measured samples. Validate mating parts together.

Status and evidence — Open

### Product revisions

Identify product, variant, revision, predecessor, dated changes, source files, firmware and backward compatibility.

Status and evidence — Open

### Assembly procedures

List tools, prerequisites, ordered steps, orientation, routing, verified settings and intermediate checks.

Status and evidence — Open

### Quality assurance

Define acceptance criteria before testing. Record sample IDs, method, actual results, tester, date, failures, fixes and retest evidence.

Status and evidence — Open

### Replacement components

Map service part IDs to compatible revisions, files or supplier references, validated alternatives and unavailable parts.

Status and evidence — Open

### Repairability

Describe isolation, access, disassembly, replaceable modules, irreversible steps, reassembly and post-repair tests. Document service limits.

Status and evidence — Open

### Release decision

Hold by default. Resolve open and failed checks, verify applicable requirements and review exclusions before release. Record reviewer, date, decision and evidence. Reopen affected checks after a change. A completed form alone cannot establish physical performance.
