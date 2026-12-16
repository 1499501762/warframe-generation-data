# Warframe schedule data

Data-only tables (no code) for Warframe's daily Steel Path incursions, Tau daily incursion and
hourly Arbitration nodes, 2025-01-01 .. 2035-12-31 (UTC).

## Files

| File | Rows | Coverage (UTC) | Columns |
|---|---|---|---|
| `data/steel_path_incursions.csv` | 4017 days | 2025-01-01 .. 2035-12-31 | `date_utc, epoch_day, nodes` (`;`-separated node keys, 5 normal + 1 special) |
| `data/tau_daily_incursions.csv` | 4017 days | 2025-01-01 .. 2035-12-31 | `date_utc, epoch_day, tau_node` |
| `data/arbitration_hourly.csv` | 96408 hours | 2025-01-01 00:00Z .. 2035-12-31 23:00Z | `hour_utc, epoch_hour, node` |
| `data/arbitration-nodes.json` | - | - | node key -> display name |
| `data/arbitration-node-meta.json` | - | - | node key -> mission type/faction metadata |
| `data/ExportRegions.json` | - | - | star-chart nodes (node -> system, mission type, levels) |
| `data/perita_nodes.json` | - | - | Perita (Tau) node metadata (`value` / `enemy` / `type`) |

## Notes
- All times are UTC. Daily tables use the UTC day; the hourly table uses hour-start timestamps.
- Node keys are the game's internal identifiers (`SolNode14`, `ClanNode23`, `TauNode125`, ...).
- Publication rules are in [GUIDELINES.md](GUIDELINES.md).

## License

The repository's own files and presentation are MIT licensed — see [LICENSE](LICENSE).
Warframe game data, names, artwork, and related trademarks remain the property of
Digital Extremes Ltd. and are not covered by that license — see [NOTICE.md](NOTICE.md).

