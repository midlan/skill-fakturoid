# Pokyny pro agenta

## Git: pracuj přímo na `main`

Majitel repa trvale povolil commitovat a pushovat přímo do `main`, v tomto repu i ve svém soukromém repu se zvyklostmi (`$FAKTUROID_CONVENTIONS_REPO`).

- Když sezení začne na jiné větvi (např. automatické `claude/…`), před první změnou přejdi na aktuální `main`: `git fetch origin main && git checkout main && git pull --ff-only origin main`.
- Nezakládej pracovní větve ani pull requesty, pokud o ně uživatel nepožádá.
- Nikdy nepoužívej force-push. Když push odmítne server, stáhni změny, slouč je a pushni znovu. Když push do `main` nepovolí prostředí, řekni to uživateli a změny pushni na pracovní větev.

Toto repo je veřejné: žádné osobní ani účetní údaje.
