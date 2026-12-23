# osebni-skills

Osebni skilli (zasebno, project »Operations«, brez JCC). Poslovni skilli so v repu `jnt-skills`.
Repozitorij je marketplace vtičnikov – enaka struktura kot `jnt-skills`:

```
.claude-plugin/marketplace.json
plugins/<ime>/.claude-plugin/plugin.json
plugins/<ime>/skills/<ime>/SKILL.md
```

| Skill | Za kaj |
|---|---|
| `gmail-arhiviranje` | Gmail: arhivirana nit vedno dobi oznako Finished |

Objava: push na `main` = objava (claude.ai »Sync automatically«). **Ob vsaki spremembi skilla dvigni `version` v `plugin.json`.**
Nov skill: mapa `plugins/<ime>/` + vrstica v `marketplace.json` in tej tabeli; pred pushem `claude plugin validate .`.
