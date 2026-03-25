# saptime

Record, query, and submit employee time entries to SAP Business ByDesign via SOAP. Single-file Java 25 script with zero external dependencies.

Supports start/end time recording with minute precision for German labor law (Arbeitszeitgesetz) compliance.

## Prerequisites

- Java 25+
- SAP ByD tenant with **Time Administration Integration** communication arrangement

## Installation

```bash
chmod +x saptime
sudo ln -s $(pwd)/saptime /usr/local/bin/saptime
```

## SAP ByD Setup

1. Open **Application and User Management** > **Communication Arrangements**
2. Create a new arrangement with scenario **Time Administration Integration**
3. Assign a Communication System and Communication User (technical user with password)
4. Note the service URL, employee ID, and tenant name

## Configuration

Copy `config.properties.example` to `~/.config/sap-time/config.properties` and adjust:

```properties
sap.tenant=mycompany
sap.user=COM_USER
sap.employee.id=E10042
default.project=P-1001
default.task=DEV
default.hours=8
default.time.type=DE0010
default.break.minutes=0
```

Set the password via environment variable:

```bash
export SAP_PASSWORD=secret
```

All config keys are overridable by env vars (dots become underscores, uppercased: `sap.tenant` -> `SAP_TENANT`).

### Aliases

Map short names to ByD IDs:

```properties
project.alias.frontend=PRJ-20045
task.alias.dev=ZDEV
task.alias.meet=ZMEET
```

Use aliases on the command line: `saptime log -project frontend -task meet ...`

## Usage

```bash
# Plain working time -- just start, end, and description (no project needed)
saptime log -from 08:30 -to 17:00 -break 45 -desc "Regular working day"

# Half days
saptime log -from 09:00 -to 12:30 -desc "Morning shift"
saptime log -from 13:00 -to 17:30 -desc "Afternoon shift"

# Specific date
saptime log -date 2026-03-24 -from 8:00 -to 16:30 -break 30 -desc "Monday"

# With project and task
saptime log -project P-1001 -task DEV -from 08:30 -to 17:00 -desc "Feature X"

# With break deduction (08:30-17:00 minus 45min = 7.75h)
saptime log -project P-1001 -task DEV -from 08:30 -to 17:00 -break 45 -desc "Feature X"

# Log with flat duration (when exact times not needed)
saptime log -project P-1001 -task DEV -hours 8 -desc "Feature X"

# Using aliases from config
saptime log -project frontend -task meet -from 09:00 -to 11:00 -desc "Sprint planning"

# Query current week
saptime query

# Query date range
saptime query -from 2026-03-16 -to 2026-03-20

# Submit current week
saptime submit

# Preview without sending
saptime submit -week 12 -year 2026 -dry-run

# Verbose mode shows SOAP request/response
saptime log -from 08:30 -to 17:00 -desc "test" -verbose -dry-run
```

Project and task are optional. If omitted, config defaults (`default.project`, `default.task`) are used. If no defaults are configured, the time entry is logged without project/task reference -- useful for plain Normalarbeitszeit (time type code `DE0010`).

## Architecture

See [`architecture.drawio`](architecture.drawio) for a component diagram.

```mermaid
graph LR
    U[Terminal] --> CLI[CLI Boundary<br/>zargs]
    CLI --> C[Control]
    CFG[Config<br/>zcfg] -.-> C
    LOG[Logger<br/>zcl] -.-> C
    C --> SOAP[SOAP Boundary]
    SOAP -->|HTTPS| SAP[SAP ByD<br/>ManageTimeReport]
```

All code lives in a single file, organized by BCE layers as inner types:

| Layer | Contents |
|-------|----------|
| Entity | `TimeEntry`, `TimeSheet` records |
| Boundary (CLI) | `Command` enum, `Arg` enum (zargs pattern), `ParsedArgs` record |
| Boundary (SOAP) | SOAP envelope builder, `java.net.http` client, XML parser |
| Control | Log/query/submit dispatch, duration calculation, table formatting |
| Infra | `Log` enum (zcl), config loader (zcfg) |

## Design Choices

- **Single-file script** -- Java 25 unnamed classes keep the entire app in one file. No build tool needed. Promote to multi-file `java-cli-app` if it outgrows ~1200 lines.
- **Zero dependencies** -- Only JDK APIs: `java.net.http` for HTTP, `javax.xml` for XML, `java.util.Properties` for config. No Maven, no Gradle.
- **SOAP** -- ByD ManageTimeReport SOAP service provides the most complete time recording API. The facade design allows swapping to OData later.
- **BCE layering** -- Boundary/Control/Entity separation via inner types and comment sections. Same architectural discipline, lighter packaging.
- **zcfg** -- Properties file with env var overlay. Secrets stay in environment variables.
- **zargs** -- Enum-based CLI parsing. Each flag is an enum constant with metadata.
- **zcl** -- ANSI Solarized colour logger on stderr. Keeps stdout clean for piping.
- **ArbZG compliance** -- `-from HH:MM -to HH:MM` with minute-precision duration calculation and optional `-break` deduction. Default time type code `DE0010` (Normalarbeitszeit).
