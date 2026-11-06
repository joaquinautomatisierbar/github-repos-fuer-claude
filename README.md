# 6 GitHub-Repos für Claude, die sich lohnen

Aus dem Video «1'155 GitHub-Repos für Claude geprüft: Diese 6 sind die besten» von Automatisierbar.

Mein Mac mini hat eine Nacht lang die grössten Claude-Repos auf GitHub geprüft: 1'155 Kandidaten → 774 aktiv gepflegt → 491 mit über 1'000 Sternen → 182 nützlich fürs Geschäft → 6. Hier sind sie, mit Installation und einem Prompt zum Nachmachen.

> **Wichtig:** Installier nicht alle auf einmal. Wenn etwas kaputt geht, weisst du nicht, welches Repo schuld ist. Nimm das eine, das dein grösstes Problem löst.

---

## 1 · HyperFrames: Videos aus HTML
**Repo:** https://github.com/heygen-com/hyperframes
Claude schreibt eine Webseite, HyperFrames macht daraus ein Video. Jede Animation in meinem Video ist so entstanden.

```bash
claude plugin marketplace add heygen-com/hyperframes
claude plugin install hyperframes@hyperframes
```
**Prompt:**
> Mach aus diesem Clip ein Instagram-Reel im Hochformat mit grossen Untertiteln, unserem Logo am Schluss und einer kurzen Animation für das Angebot der Woche.

## 2 · Humanizer: Texte, die nicht nach KI klingen
**Repo:** https://github.com/blader/humanizer
Findet 26 typische KI-Muster («nicht nur … sondern auch», Dreierlisten, Gedankenstriche …) und schreibt sie um. Mein Test auf Deutsch: 36 Muster → 0, 146 → 68 Wörter, alle Fakten drin.

```
/plugin marketplace add blader/humanizer
/plugin install humanizer@humanizer
```
**Prompt:**
> Überarbeite diesen LinkedIn-Post mit dem Humanizer. Behalte alle Fakten und Zahlen, schreib auf Schweizer Hochdeutsch (ss statt ß) und zeig mir am Schluss, welche Muster du entfernt hast.

Meine Meinung: Oft wird der Text dadurch nicht besser, nur menschlicher. Sinnvoll ist er dort, wo es nicht nach KI klingen soll, z. B. auf LinkedIn.

## 3 · Superpowers: erst fragen, dann planen, dann bauen
**Repo:** https://github.com/obra/superpowers
Bevor Claude eine Zeile baut, stellt es Fragen, schreibt einen Plan in eine Datei und arbeitet ihn Schritt für Schritt ab, mit einem Test pro Schritt. Neuer Chat? Claude macht genau dort weiter.

```
/plugin install superpowers@claude-plugins-official
```
**Prompt:**
> Eine Bäckerei will Online-Bestellungen mit Anzahlung. Stell mir zuerst alle Fragen, die du brauchst (Stornierung, Feiertage, zwei Leute bestellen die letzte Torte …), dann schreib einen Plan und bau ihn Schritt für Schritt.

## 4 · n8n-MCP + n8n-Skills: Automationen bauen lassen
**Repos:** https://github.com/czlonkowski/n8n-mcp und https://github.com/czlonkowski/n8n-skills
Gibt Claude das Wissen über 3'400 n8n-Bausteine und über 2'000 Vorlagen, mit den richtigen Einstellungen statt erfundenen.

- n8n-MCP: am schnellsten über https://dashboard.n8n-mcp.com (Gratis-Stufe) oder selbst gehostet (Anleitung im Repo, `docs/CLAUDE_CODE_SETUP.md`)
- n8n-Skills:
```
/plugin install czlonkowski/n8n-skills
```
**Prompt:**
> Bau mir in n8n einen Ablauf: Jede neue Rechnung im Mailpostfach wird ausgelesen (Firma, Datum, Betrag, MwSt.) und in die Buchhaltung eingetragen. Prüf jeden Baustein, bevor du ihn einsetzt.

## 5 · Playwright CLI: Claude klickt deine Seite durch wie ein Kunde
**Repo:** https://github.com/microsoft/playwright-cli
Öffnet einen echten Browser und testet deine Seite. Mein Test: 2 versteckte Fehler in einer Bäckerei-Bestellseite, beide in 5 Minuten gefunden, plus 3 echte Zusatzfehler, am Schluss 10 Tests.

```bash
npm install -g @playwright/cli@latest
playwright-cli install --skills
```
**Prompt:**
> Teste meine Bestellseite wie ein Kunde: bestell verschiedene Mengen, prüf die Preise und teste alles auch in Handygrösse (390 × 844). Schreib mir jeden Fehler auf und am Schluss Tests, die ich nach jeder Änderung laufen lassen kann.

Tipp: Sag ausdrücklich «auch in Handygrösse». Ohne diesen Satz wurde der Handy-Fehler übersehen.

## 6 · Codeburn: wohin deine Tokens gehen
**Repo:** https://github.com/getagentseal/codeburn
Zeigt, wie viele Tokens du verbrauchst, was das zu API-Preisen kosten würde und wo du verschwendest. Bei mir: über 5 Milliarden Tokens in 30 Tagen, über 2'800 $ API-Gegenwert, Note F.

```bash
npx codeburn
npx codeburn optimize
```
**Prompt:**
> Lass Codeburn laufen und erklär mir in einfachen Worten: wo verschwende ich am meisten Tokens, welche angeschlossenen Tools nutze ich nie, und was soll ich als Erstes ändern?

---

## Die Auflösung: Sparen Token-Sparer wirklich?
- **Caveman** (https://github.com/JuliusBrussee/caveman) verspricht 65 % weniger Tokens.
- **RTK** (https://github.com/rtk-ai/rtk) verspricht 60–90 %.

Gemessen: 8 echte Büro-Aufgaben, je 3× ohne und 3× mit, 72 Durchläufe in Codex.
- Caveman kürzt die **Antworten** um 16 %, gespart hat es **insgesamt nur ~1 %**.
- RTK hat insgesamt sogar **~2 % mehr** verbraucht, sein eigener Zähler behauptete 68 % gespart.
- Grund: Die Antworten sind nur rund 1 % von allem. Der Rest ist das, was die KI liest.
- JetBrains kam bei Caveman ebenfalls nur auf 8,5 % statt 65 %.

**Was wirklich spart:** Neue Aufgabe, neuer Chat.

---
Mehr davon in der Automatisierbar-Community: https://www.skool.com/automatisierbar-community-6126
