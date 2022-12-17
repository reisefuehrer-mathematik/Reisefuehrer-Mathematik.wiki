# LaTeX Sünden
 * `$$...$$` sollte nicht verwendet werden für displaymath. Stattdessen bitte `\[...\]` nutzen

# Relevante Befehle
Befehl | Beschreibung
-------|-------------
`\defas` | Setzt `:=` und ist für "ist definiert als" zu verwenden.
`\coord{x}{y}` | Setzt Koordinaten als `(x \| y)`.
`\enquote{<text>}` | Setzt den Parameter-Text in Anführungszeichen.
`\vec{v}` | Setzt einen Vektor mit einem Pfeil drüber.
`\calA`... `\calZ` | Für einzelne kaligrafische Buchstaben.

## Mengen
Befehl      | Menge
------------|------
`\Natural`  | ℕ
`\Integer`  | ℤ
`\Rational` | ℚ
`\Real`     | ℝ
`\Complex`  | ℂ
`\Prime`    | ℙ

# Relevante Environment
Environment | Beschreibung             | Beispiel
------------|--------------------------|---------
`cases`     | Für Fallunterscheidungen | `\begin{cases}A, & \text{Fall 1}\\ B,& \text{sonst} \end{cases}`

# Binäre Relationen
Binäre Relationen (wie zum Beispiel `\xor`), die LaTeX noch nicht kennt, mit Hilfe von `\mathbin` definieren.
Allgemeinnützliche Operationen sind in dem entsprechenden Abschnitt in [mathdef.sty](https://github.com/TrianguIator/reisefuehrer/blob/master/mathdef.sty) definiert.

# Funktionen und Operationen
`TODO`

# Umrahmende Symbole
`TODO`
