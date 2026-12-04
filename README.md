# minerva-spec — Specialized

Teams and data products for the **Specialized** area (`SPEC`) of Minerva. Every team and every data product lives here as files, and every change arrives as a pull request. Snowflake (`MINERVA_AGENTIC.TEAM_SETUP`) holds the same records; each can rebuild the other's history.

## Layout

```
teams/<TEAM_NAME>/
├── team.json                        members, roles, GitHub usernames
├── README.md                        generated team page
└── products/<PRODUCT_NAME>/
    ├── product.json                 data product registration
    ├── README.md                    generated data product card
    └── models/                      the team's dbt / SQL code
CODEOWNERS                           each team folder -> @Minerva-Agentic/<team-slug>
.minerva/                            managed copy of the shared rules (from minerva-teams)
```

- Team folder = team name, e.g. `SPEC_EXAMPLE` → Snowflake `SPEC_EXAMPLE_DB`, `SPEC_EXAMPLE_WH`, roles `SPEC_EXAMPLE_READER/ENGINEER/OWNER`.
- Product folder = product name, e.g. `INCIDENT_METRICS` → schema `SPEC_EXAMPLE_DB.INCIDENT_METRICS`. A product has exactly one owning team.
- Confidential and Restricted products carry the Data Owner's approval in `product.json`.

## How changes arrive

**Agent path.** The n8n Team Setup form and Data Product agent write to Snowflake, then open an `agent/<request_id>` PR labeled `agent-created`. It merges itself when `validate-minerva` passes.

**Human path.** Edit `team.json` or `product.json` on a branch and open a PR; the team's GitHub team is requested as reviewer. On merge the change syncs into Snowflake with this PR's number and commit. Deleting a file retires the team or product.
