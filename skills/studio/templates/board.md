# Board

| id | task | owner | depends on | status | output |
|---|---|---|---|---|---|
| 1 | Research | studio-researcher | — | todo | research.md |
| 2 | Discovery | studio-product | — | todo | product.md §1 |
| 3 | Feasibility | studio-backend | — | todo | api.md §0 |
| 4 | Routes | studio-creative-director | 1, 2 | todo | direction.md §B, boards/ |
| 5 | Gate A | the owner or director | 4 | todo | direction.md §C |
| 6 | Brand + tokens | studio-brand | 5 | todo | brand/, tokens.json |
| 7 | IA, states, copy, wireframes | studio-product | 5 | todo | product.md §2, wireframes/ |
| 8 | API contract + schema | studio-backend | 3, 5 | todo | api.md |
| 9 | Threat model | studio-security | 8 | todo | threats.md |
| 10 | Frontend build | studio-frontend | 6, 7, 8 | todo | src/ |
| 11 | Backend build | studio-backend | 8, 9 | todo | api/, supabase/ |
| 12 | Verify | ui-qa, director, code-reviewer, studio-security | 10, 11 | todo | fixes.md |
| 13 | Final report | producer | 12 | todo | report |

Status: todo, doing, blocked (Q#), done. Drop rows 3, 8, 9, 11 for brand-only and site builds; drop 10 too for brand-only.
