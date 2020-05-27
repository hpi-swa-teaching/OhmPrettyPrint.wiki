# Git
## Branchname
Branchnamen sollten dem folgenden Schema folgen: `<type>/<issue-number>-<short-description>`, z.B. `feature/03-blank-line-method-title`. Der `type` ist entweder `feature`, `refactoring` oder `bugfix`. Falls die Issuenummer kleiner `10` ist, wird eine `0` vorangestellt. Das Thema der geplanten Änderung sollte in wenig Worten (2 bis 4) zusammengefasst werden, wobei die Worte mit `-` getrennt werden und klein geschrieben werden.

## Commit Message
Eine Commit Message sollte niemals beschreiben, wie etwas implementiert wurde (`git diff` ist dafür völlig ausreichend), sondern sollte sich darauf fokussieren, was die Änderung ist und warum diese eingeführt wird. Eine Commit Message besteht aus zwei Teilen: Subject und Body.

### Subject
- das Subject sollte immer folgenden Satz vervollständigen ('Imperative Mood'): If applied, this commit will `subject`
- maximal 50 Zeichen lang
- startet mit einem Großbuchstaben
- kein Punkt am Ende des Subjects
- fasst die Änderung kurz zusammen

## Body
- optional
- durch eine Leerzeile abgetrennt
- nach 72 Zeichen einen Zeilen umbruch -> rechteckige Form

Für weitere Informationen und Beispiele ist [dieser Blogpost](https://chris.beams.io/posts/git-commit/) empfehlenswert.

# GitHub
## Name von Pull Requests
- startet mit Großbuchstaben
- Beschreibung des Themas mit wenigen Worten (ähnlich zum Branchnamen, aber auch ein paar Worte mehr möglich)
- Label für `user story` / `bug` / `refactoring` hinzufügen
- deutsch

## Beschreibung von Pull Requests
- durch `closes #<issue>` auf das entsprechende Issue referenzieren
- deutsch
- falls nötig kurze Beschreibung, warum diese Änderung vollzogen werden sollte

# Smalltalk
## Testing