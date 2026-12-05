---
trigger: model_decision
description: "Apply when creating or checking an Obsidian standard index, clause, table, drawing or study note against the Trinitec Bases schemas."
---

# Normative note schemas

## 3. Note Architecture & `.base` YAML Schemas

Every note must contain valid YAML frontmatter matching `Normy.base` / `Dyrektywy.base` / `PrawoPL.base`:
- **Quoted Wikilinks**: Wrap every YAML wikilink in double quotes (`index: ["[[_PN-EN ISO 13849-1]]"]`).
- **Exact Property Names**: Preserve exact keys required by `.base` views (including legacy `norm_in_possesion: true` with a single `s` in index notes).
- **CSS Classes (`cssclasses`)**:
  - All clause/point, table, and drawing notes must include `cssclasses: [doc-norm]`.
  - **CRITICAL**: The main index note (`_<NormNumber> - <Title>.md`) must **never** include `doc-norm`; it uses exclusively `cssclasses: [wide]`.
- **Heading Depth Identity Rule (Clause Notes Only)**: Match `#` count to numbering depth (`# 4 Title` / `# Annex A`, `## 4.1 Title`, `### 4.1.1 Title`, `#### 4.1.1.1 Title`).
- **No Markdown Headings in Table & Drawing Notes**: Table and drawing notes must **never** contain Markdown headings (`# Rysunek...`, `# Tablica...`) to prevent duplicate headers in transclusions (`![[...]]`).

### 3.1. Standard Index Note (`_<NormNumber> - <Title>.md`)
```yaml
---
tags:
  - Safety
index:
  - "[[Safety]]"
  - "[[1 - Trinitec MOC/Maszyny/Ocena Ryzyka|Ocena Ryzyka]]"
norm_number:
  - 13849-1
norm_title_PL: "Bezpieczeństwo maszyn. Elementy systemów sterowania..."
norm_title_ENG: "Safety of machinery..."
norm_year: "2016"
norm_year_new: "2023"
norm_status: aktualna # or: wycofana
norm_harmonized: true
norm_in_possesion: true # WARNING: Keep exact spelling for Normy.base compatibility!
norm_should_have: false
norm_comment: "Uwagi dotyczące wdrożenia lub nowelizacji"
norm_link: "https://sklep.pkn.pl/..."
norm_abstract: "Abstrakt / zakres normy..."
electrical_topic:
  - Bezpieczeństwo Maszyn
  - Ocena Ryzyka
cssclasses:
  - wide
---
# :luc_pointer: Punkty
![[Normy.base#Norma-punkty]]

# :luc_table: Tablice
![[Normy.base#Norma-tablice]]

# :luc_pencil: Rysunki
![[Normy.base#Norma-rysunki]]

---
# Pliki:
- [[PN-EN-ISO-13849-1_2016-02P.pdf]]
```

### 3.2. Clause / Point Note (`<PointNumber>. <PointTitle>.md`)
```yaml
---
tags:
  - Safety/OcenaRyzyka
index:
  - "[[_PN-EN ISO 13849-1 - bezpieczeństwo - systemy sterowania]]"
norm_number:
  - 13849-1
norm_point: "4.1"
norm_point_title: Cele bezpieczeństwa w projektowaniu
norm_title_PL: "Bezpieczeństwo maszyn. Elementy systemów sterowania związane z bezpieczeństwem. Część 1: Ogólne zasady projektowania."
norm_title_ENG: "Safety of machinery..."
norm_note:
related:
  - "[[4.3 - określenie PLr]]"
cssclasses:
  - doc-norm
---
## 4.1 Cele bezpieczeństwa w projektowaniu

Verbatim clause text... Zgodnie z [[_14119 - urządzenia ryglujące|ISO 14119]] oraz [[4.3. Określenie wymaganego PLr]].

![[13849-1 - RYSUNEK 1 - Schemat oceny ryzyka]]
![[13849-1 - TABLICA 2 - Poziomy zapewnienia bezpieczeństwa (PL)]]

#Safety/OcenaRyzyka/Parametry/PL
```

### 3.3. Table Note (`<NormNumber> - TABLICA <N> - <Title>.md`)
```yaml
---
tags:
  - Safety/OcenaRyzyka/Parametry/PL
index:
  - "[[_PN-EN ISO 13849-1 - bezpieczeństwo - systemy sterowania]]"
norm_number:
  - 13849-1
norm_table: "2"
norm_table_title: Poziomy zapewnienia bezpieczeństwa PL
norm_title_PL: "Bezpieczeństwo maszyn. Elementy systemów sterowania..."
norm_title_ENG: "Safety of machinery..."
norm_note:
related:
  - "[[4.3 - określenie PLr]]"
cssclasses:
  - doc-norm
---
![[13849-1 - TABLICA 2 - Poziomy zapewnienia bezpieczeństwa (PL).svg|ISO 13849-1 - Tablica 2 – Poziomy zapewnienia bezpieczeństwa (PL)]]

#Safety/OcenaRyzyka/Parametry/PL
```

### 3.4. Drawing / Figure Note (`<NormNumber> - RYSUNEK <N> - <Title>.md`)
```yaml
---
tags:
  - Safety/OcenaRyzyka
index:
  - "[[_PN-EN ISO 13849-1 - bezpieczeństwo - systemy sterowania]]"
norm_number:
  - 13849-1
norm_drawing: "1"
norm_drawing_title: Schemat oceny ryzyka/zmniejszania ryzyka
norm_title_PL: "Bezpieczeństwo maszyn. Elementy systemów sterowania..."
norm_title_ENG: "Safety of machinery..."
norm_note:
related:
  - "[[4.1 - zasady oceny ryzyka]]"
cssclasses:
  - doc-norm
---
![[Rysunek 1 - Schemat oceny ryzyka.svg|ISO 13849-1 - Rysunek 1 – Schemat oceny ryzyka/zmniejszania ryzyka]]

**Objaśnienia**
- a — Odwołanie do ISO 12100:2010
- b — Odwołanie do niniejszej części ISO 13849

#Safety/OcenaRyzyka
```

### 3.5. Authoring / Study Notes (`opracowania/*.md`)
- Place user-authored summaries and study notes inside `<NormFolder>/opracowania/`.
- Include standard YAML frontmatter (`tags`, `index`, `norm_number`, `norm_title_PL`, `norm_title_ENG`, `cssclasses: [doc-norm]`), **omitting** `norm_point`, `norm_table`, and `norm_drawing` so they do not pollute `Normy.base` table views.
- Embed them in the main standard index note (`_*.md`) under `# Opracowania` (e.g. collapsible callouts `> [!note]- [[Note]]` containing `![[Note]]`).
