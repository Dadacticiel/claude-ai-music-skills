@AGENTS.md

@reference/plugin-rules.md

@~/.claude/memory-global/INDEX-jeux.md

## Propre à Claude

- Les skills du plugin s'appellent par `/bitwize-music:<skill>` (index : `reference/SKILL_INDEX.md`) ; pour savoir quel skill fait quoi, les outils MCP `list_skills` et `get_skill`, pas les fichiers SKILL.md.
- Serveur MCP `bitwize-music-mcp` (`.mcp.json`) : outils de lecture de l'état ; `rebuild_state` si le cache est périmé.
- Mémoire du projet : `MEMORY.md` sous 8 Ko ; mémoires communes dans `~/.claude/memory-global/`.
