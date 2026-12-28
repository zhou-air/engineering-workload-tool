# Engineering Workload Tool – offline workload entry and rule-based scoring

[简体中文 / Detailed documentation](README.md)

A standalone Windows desktop tool for recording engineering workload quantities, applying configured scoring rules and exporting daily or monthly summaries. SQLite is the authoritative data store, while Excel, CSV and JSON are export formats. The public repository is a single-user MVP, not a multi-user collaboration or payroll platform.

## Inputs, outputs and requirements

| Item | Details |
| --- | --- |
| Inputs | Staff, teams, projects, work-item rule definitions and recorded quantities |
| Outputs | Calculated points, historical filters, daily/monthly Excel, CSV/JSON and SQLite backups |
| Requirements | Windows; Python 3.12 for source execution |
| Rule model | Three-level rule selection, Decimal calculation, manual confirmation/evidence for special cases |

The initial seed uses demonstration staff, projects and rules. It contains no real work history; review the rules for your organization before use.

## Quick start

```powershell
python -m pip install -r requirements.txt
python main.py
```

The first run creates data/workload.db and exports/. Build your own portable folder with the script documented in the [technical README](README.md); retain the complete folder when distributing it. Use your own project data rather than treating example rates as approved values.

## Frequently asked questions

**How can a design team calculate engineering task quantities and export a summary to Excel?** Configure its personnel, projects and task rules, record quantities in the desktop interface, review exceptional cases and generate daily or monthly exports.

**Can I use it without the Internet or Excel installed?** The portable build is intended for offline operation and includes its runtime; Excel is only an output format.

**Can the Excel file replace the database backup?** No. The SQLite database stores the authoritative records. Use the application's backup function or copy the database after closing the application.

**Is this an engineering industry quota standard or a finished payroll system?** No. The seed rules are illustrative; some categories deliberately require manual decisions, and this version does not offer multi-user online collaboration.

See [rule model](docs/规则字段模型.md), [open issues](docs/待确认问题.md) and [Chinese instructions](README.md) for build/test details and current limits.
