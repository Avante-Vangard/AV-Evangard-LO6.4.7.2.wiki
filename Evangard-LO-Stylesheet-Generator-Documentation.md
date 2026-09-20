# Evangard Stylesheet Generator

This was a set of tables I used when working out how to interleave the components in Evangard into LibreOffice Writer Styles.  

### Contents
1. Opentype features
2. Text Styles
3. Paragraph Styles
4. Fixed Styles
5. Section Styles
6. Page Styles
7. LibreWriter Config

### Opentype Features
| Opentype Features                |      |   |      |      |      |      |                    |
| -------------------------------- | ---- | - | ---- | ---- | ---- | ---- | ------------------ |
| Description                      | Tag  | U | AVWT | AVXT | AVZT | AVFT | Notes              |
| Historical forms                 | hist | W | A    | X    | Z    | F    |                    |
| Localized Forms                  | locl | W | A    | X    | Z    |      |                    |
| Ornaments                        | ornm | W | A    | X    | Z    |      |                    |
| Required Variation Alternates    | rvrn | W | A    | X    | Z    |      |                    |
| Swash Forms                      | swsh | X | A    | X    |      |      |                    |
| Alternate Glyphs                 | _    | W | A    |      |      |      |                    |
| Contextual alternates            | calt | W | A    |      |      |      |                    |
| Dotless forms                    | dtls | W | A    |      |      | F    |                    |
| Math Script Style Alternates     | ssty | W | A    |      |      | F    |                    |
| Randomize                        | rand | W | A    |      |      |      |                    |
| Stylistic Alternates             | salt | W | A    |      |      |      |                    |
| Alternate Capitals               | _    | W | C    |      |      |      |                    |
| Capital spacing                  | cpsp | W | C    |      |      |      |                    |
| Case sensitive punctuation       | case | W | C    |      |      |      |                    |
| Petite Capitals                  | pcap | W | C    |      |      |      |                    |
| Petite Capitals from Capitals    | c2pc | W | C    |      |      |      |                    |
| Small Capital Forms              | smcp | W | C    |      |      |      |                    |
| Small capitals from capitals     | c2sc | W | C    |      |      |      |                    |
| Title Forms                      | titl | W | C    |      |      |      |                    |
| Unicase Forms                    | unic | W | C    |      |      |      |                    |
| Alternate Figures                | _    | W | F    |      |      |      |                    |
| Alternative Fractions            | afrc | W | F    |      |      | F    |                    |
| Lining Figures                   | lnum | W | F    |      |      | F    |                    |
| Oldstyle Figures                 | onum | W | F    |      |      | F    |                    |
| Proportional Figures             | pnum | W | F    |      |      | F    |                    |
| Slashed Zero Form                | zero | W | F    |      |      | F    |                    |
| Tabular Figure Forms             | tnum | W | F    |      |      | F    |                    |
| Kerning                          | kern | W | J    | X    | Z    |      |                    |
| Right Bounds                     | rtbd | W | J    | X    | Z    |      |                    |
| Justification Alternates         | jalt | W | J    | X    |      |      |                    |
| Alternate Spacing                | _    | W | J    |      |      |      |                    |
| Full widths                      | fwid | W | J    |      |      |      |                    |
| Left Bounds                      | lfbd | W | J    |      |      |      |                    |
| Optical Bounds                   | opbd | Ю | J    |      |      |      | Deprecated         |
| Historical Ligatures             | hlig | W | L    | X    | Z    |      |                    |
| Discretionary ligatures          | dlig | W | L    |      | Z    |      |                    |
| Ligatures                        | _    | W | L    |      |      |      |                    |
| Contextual ligatures             | clig | W | L    |      |      |      |                    |
| Fractions                        | frac | W | L    |      |      | F    |                    |
| Standard Ligatures               | liga | W | L    |      |      |      |                    |
| Positional                       | _    | W | S    |      |      |      |                    |
| Denominators                     | dnom | W | S    |      |      | F    |                    |
| Numerator Forms                  | numr | W | S    |      |      | F    |                    |
| Ordinal Forms                    | ordn | W | S    |      |      | F    |                    |
| Scientific Inferiors             | sinf | W | S    |      |      | F    |                    |
| Subscript Forms                  | subs | W | S    |      |      |      |                    |
| Superscript Forms                | sups | W | S    |      |      |      |                    |
| Contextual Swash                 | cswh | X | U    | X    |      |      |                    |
| Stylistic Sets                   | _    | W | U    |      |      |      |                    |
| Stylistic Set 01                 | ss01 | W | U    |      |      |      |                    |
| Stylistic Set 02                 | ss02 | W | U    |      |      |      |                    |
| Stylistic Set 03                 | ss03 | W | U    |      |      |      |                    |
| Stylistic Set 04                 | ss04 | W | U    |      |      |      |                    |
| Stylistic Set 05                 | ss05 | W | U    |      |      |      |                    |
| Stylistic Set 06                 | ss06 | W | U    |      |      |      |                    |
| Stylistic Set 07                 | ss07 | W | U    |      |      |      |                    |
| Stylistic Set 08                 | ss08 | W | U    |      |      |      |                    |
| Stylistic Set 09                 | ss09 | W | U    |      |      |      |                    |
| Stylistic Set 10                 | ss10 | W | U    |      |      |      |                    |
| Stylistic Set 11                 | ss11 | W | U    |      |      |      |                    |
| Stylistic Set 12                 | ss12 | W | U    |      |      |      |                    |
| Stylistic Set 13                 | ss13 | W | U    |      |      |      |                    |
| Stylistic Set 14                 | ss14 | W | U    |      |      |      |                    |
| Stylistic Set 15                 | ss15 | W | U    |      |      |      |                    |
| Stylistic Set 16                 | ss16 | W | U    |      |      |      |                    |
| Stylistic Set 17                 | ss17 | W | U    |      |      |      |                    |
| Stylistic Set 18                 | ss18 | W | U    |      |      |      |                    |
| Stylistic Set 19                 | ss19 | W | U    |      |      |      |                    |
| Stylistic Set 20                 | ss20 | W | U    |      |      |      |                    |
| Character Variant 01             | cv01 | W | V    | X    | Z    |      |                    |
| Character Variant 02             | cv02 | W | V    | X    | Z    |      |                    |
| Character Variant 03             | cv03 | W | V    | X    | Z    |      |                    |
| Character Variant 04             | cv04 | W | V    | X    | Z    |      |                    |
| Character Variant 05             | cv05 | W | V    | X    | Z    |      |                    |
| Character Variant 06             | cv06 | W | V    | X    | Z    |      |                    |
| Character Variant 07             | cv07 | W | V    | X    | Z    |      |                    |
| Character Variant 08             | cv08 | W | V    | X    | Z    |      |                    |
| Character Variant 09             | cv09 | W | V    | X    | Z    |      |                    |
| Character Variant 10             | cv10 | W | V    | X    | Z    |      |                    |
| Character Variant 11             | cv11 | W | V    | X    | Z    |      |                    |
| Character Variant 12             | cv12 | W | V    | X    | Z    |      |                    |
| Character Variant 13             | cv13 | W | V    | X    | Z    |      |                    |
| Character Variant 14             | cv14 | W | V    | X    | Z    |      |                    |
| Character Variant 15             | cv15 | W | V    | X    | Z    |      |                    |
| Character Variant 16             | cv16 | W | V    | X    | Z    |      |                    |
| Character Variant 17             | cv17 | W | V    | X    | Z    |      |                    |
| Character Variant 18             | cv18 | W | V    | X    | Z    |      |                    |
| Character Variant 19             | cv19 | W | V    | X    | Z    |      |                    |
| Character Variant 20             | cv20 | W | V    | X    | Z    |      |                    |
| Character Variant 21             | cv21 | W | V    | X    | Z    |      |                    |
| Character Variant 22             | cv22 | W | V    | X    | Z    |      |                    |
| Character Variant 23             | cv23 | W | V    | X    | Z    |      |                    |
| Character Variant 24             | cv24 | W | V    | X    | Z    |      |                    |
| Character Variant 25             | cv25 | W | V    | X    | Z    |      |                    |
| Character Variant 26             | cv26 | W | V    | X    | Z    |      |                    |
| Character Variant 27             | cv27 | W | V    | X    | Z    |      |                    |
| Character Variant 28             | cv28 | W | V    | X    | Z    |      |                    |
| Character Variant 29             | cv29 | W | V    | X    | Z    |      |                    |
| Character Variant 30             | cv30 | W | V    | X    | Z    |      |                    |
| Character Variant 31             | cv31 | W | V    | X    | Z    |      |                    |
| Character Variant 32             | cv32 | W | V    | X    | Z    |      |                    |
| Character Variant 33             | cv33 | W | V    | X    | Z    |      |                    |
| Character Variant 34             | cv34 | W | V    | X    | Z    |      |                    |
| Character Variant 35             | cv35 | W | V    | X    | Z    |      |                    |
| Character Variant 36             | cv36 | W | V    | X    | Z    |      |                    |
| Character Variant 37             | cv37 | W | V    | X    | Z    |      |                    |
| Character Variant 38             | cv38 | W | V    | X    | Z    |      |                    |
| Character Variant 39             | cv39 | W | V    | X    | Z    |      |                    |
| Character Variant 40             | cv40 | W | V    | X    | Z    |      |                    |
| Character Variant 41             | cv41 | W | V    | X    | Z    |      |                    |
| Character Variant 42             | cv42 | W | V    | X    | Z    |      |                    |
| Character Variant 43             | cv43 | W | V    | X    | Z    |      |                    |
| Character Variant 44             | cv44 | W | V    | X    | Z    |      |                    |
| Character Variant 45             | cv45 | W | V    | X    | Z    |      |                    |
| Character Variant 46             | cv46 | W | V    | X    | Z    |      |                    |
| Character Variant 47             | cv47 | W | V    | X    | Z    |      |                    |
| Character Variant 48             | cv48 | W | V    | X    | Z    |      |                    |
| Character Variant 49             | cv49 | W | V    | X    | Z    |      |                    |
| Character Variant 50             | cv50 | W | V    | X    | Z    |      |                    |
| Character Variant 51             | cv51 | W | V    | X    | Z    |      |                    |
| Character Variant 52             | cv52 | W | V    | X    | Z    |      |                    |
| Character Variant 53             | cv53 | W | V    | X    | Z    |      |                    |
| Character Variant 54             | cv54 | W | V    | X    | Z    |      |                    |
| Character Variant 55             | cv55 | W | V    | X    | Z    |      |                    |
| Character Variant 56             | cv56 | W | V    | X    | Z    |      |                    |
| Character Variant 57             | cv57 | W | V    | X    | Z    |      |                    |
| Character Variant 58             | cv58 | W | V    | X    | Z    |      |                    |
| Character Variant 59             | cv59 | W | V    | X    | Z    |      |                    |
| Character Variant 60             | cv60 | W | V    | X    | Z    |      |                    |
| Character Variant 61             | cv61 | W | V    | X    | Z    |      |                    |
| Character Variant 62             | cv62 | W | V    | X    | Z    |      |                    |
| Character Variant 63             | cv63 | W | V    | X    | Z    |      |                    |
| Character Variant 64             | cv64 | W | V    | X    | Z    |      |                    |
| Character Variant 65             | cv65 | W | V    | X    | Z    |      |                    |
| Character Variant 66             | cv66 | W | V    | X    | Z    |      |                    |
| Character Variant 67             | cv67 | W | V    | X    | Z    |      |                    |
| Character Variant 68             | cv68 | W | V    | X    | Z    |      |                    |
| Character Variant 69             | cv69 | W | V    | X    | Z    |      |                    |
| Character Variant 70             | cv70 | W | V    | X    | Z    |      |                    |
| Character Variant 71             | cv71 | W | V    | X    | Z    |      |                    |
| Character Variant 72             | cv72 | W | V    | X    | Z    |      |                    |
| Character Variant 73             | cv73 | W | V    | X    | Z    |      |                    |
| Character Variant 74             | cv74 | W | V    | X    | Z    |      |                    |
| Character Variant 75             | cv75 | W | V    | X    | Z    |      |                    |
| Character Variant 76             | cv76 | W | V    | X    | Z    |      |                    |
| Character Variant 77             | cv77 | W | V    | X    | Z    |      |                    |
| Character Variant 78             | cv78 | W | V    | X    | Z    |      |                    |
| Character Variant 79             | cv79 | W | V    | X    | Z    |      |                    |
| Character Variant 80             | cv80 | W | V    | X    | Z    |      |                    |
| Character Variant 81             | cv81 | W | V    | X    | Z    |      |                    |
| Character Variant 82             | cv82 | W | V    | X    | Z    |      |                    |
| Character Variant 83             | cv83 | W | V    | X    | Z    |      |                    |
| Character Variant 84             | cv84 | W | V    | X    | Z    |      |                    |
| Character Variant 85             | cv85 | W | V    | X    | Z    |      |                    |
| Character Variant 86             | cv86 | W | V    | X    | Z    |      |                    |
| Character Variant 87             | cv87 | W | V    | X    | Z    |      |                    |
| Character Variant 88             | cv88 | W | V    | X    | Z    |      |                    |
| Character Variant 89             | cv89 | W | V    | X    | Z    |      |                    |
| Character Variant 90             | cv90 | W | V    | X    | Z    |      |                    |
| Character Variant 91             | cv91 | W | V    | X    | Z    |      |                    |
| Character Variant 92             | cv92 | W | V    | X    | Z    |      |                    |
| Character Variant 93             | cv93 | W | V    | X    | Z    |      |                    |
| Character Variant 94             | cv94 | W | V    | X    | Z    |      |                    |
| Character Variant 95             | cv95 | W | V    | X    | Z    |      |                    |
| Character Variant 96             | cv96 | W | V    | X    | Z    |      |                    |
| Character Variant 97             | cv97 | W | V    | X    | Z    |      |                    |
| Character Variant 98             | cv98 | W | V    | X    | Z    |      |                    |
| Character Variant 99             | cv99 | W | V    | X    | Z    |      |                    |
| Variants                         | _    | W | V    |      |      |      |                    |
| Above base forms                 | abvf | X |      | X    |      |      |                    |
| Above base mark positioning      | abvm | X |      | X    |      |      |                    |
| Above Base Substitutions         | abvs | X |      | X    |      |      |                    |
| Akhand                           | akhn | X |      | X    |      |      |                    |
| Below base forms                 | blwf | X |      | X    |      |      |                    |
| Below base mark positioning      | blwm | X |      | X    |      |      |                    |
| Below base substitutions         | blws | X |      | X    |      |      |                    |
| Complex Script Features          | _    | X |      | X    |      |      |                    |
| Conjunct form after Ro           | cfar | X |      | X    |      |      |                    |
| Conjunct forms                   | cjct | X |      | X    |      |      |                    |
| Cursive positioning              | curs | X |      | X    |      |      |                    |
| Distances                        | dist | X |      | X    |      |      |                    |
| Final glyph on line alternates   | falt | X |      | X    |      |      |                    |
| Halant forms                     | haln | X |      | X    |      |      |                    |
| Half forms                       | half | X |      | X    |      |      |                    |
| Initial Forms                    | init | X |      | X    |      |      |                    |
| Isolated Forms                   | isol | X |      | X    |      |      |                    |
| Italics                          | ital | X |      | X    |      |      |                    |
| Left-to-right glyph alternates   | ltra | X |      | X    |      |      |                    |
| Left-to-right mirrored forms     | ltrm | X |      | X    |      |      |                    |
| Mark positioning                 | mark | X |      | X    |      |      |                    |
| Mark to Mark Positioning         | mkmk | X |      | X    |      |      |                    |
| Medial forms                     | medi | X |      | X    |      |      |                    |
| Medial forms 2                   | med2 | X |      | X    |      |      |                    |
| Nukta Forms                      | nukt | X |      | X    |      |      |                    |
| Post-base Forms                  | pstf | X |      | X    |      |      |                    |
| Post-base Substitutions          | psts | X |      | X    |      |      |                    |
| Pre-base Forms                   | pref | X |      | X    |      |      |                    |
| Pre-base Substitutions           | pres | X |      | X    |      |      |                    |
| Rakar Forms                      | rkrf | X |      | X    |      |      |                    |
| Reph Form                        | rphf | X |      | X    |      |      |                    |
| Required Contextual Alternates   | rclt | X |      | X    |      |      |                    |
| Required Ligatures               | rlig | X |      | X    |      |      |                    |
| Right-to-left Alternates         | rtla | X |      | X    |      |      |                    |
| Right-to-left Mirrored Forms     | rtlm | X |      | X    |      |      |                    |
| Stretching Glyph Decomposition   | stch | X |      | X    |      |      |                    |
| Terminal form 2                  | fin2 | X |      | X    |      |      |                    |
| Terminal form 3                  | fin3 | X |      | X    |      |      |                    |
| Terminal forms                   | fina | X |      | X    |      |      |                    |
| Vattu Variants                   | vatu | X |      | X    |      |      |                    |
| Alternate Annotation Forms       | nalt | Z |      |      | Z    |      |                    |
| Alternate half widths            | halt | Z |      |      | Z    |      |                    |
| Alternate Vertical Metrics       | valt | Z |      |      | Z    |      |                    |
| Asian Script Features            | _    | Z |      |      | Z    |      |                    |
| Centered punctuation             | cpct | Z |      |      | Z    |      |                    |
| Contextual Half-width Spacing    | chws |   |      |      | Z    |      |                    |
| Expert Forms                     | expt | Z |      |      | Z    |      |                    |
| Half widths                      | hwid | Z |      |      | Z    |      |                    |
| Hojo Kanji Forms                 | hojo | Z |      |      | Z    |      |                    |
| Horizontal Kana Alternates       | hkna | Z |      |      | Z    |      |                    |
| JIS2004 Forms                    | jp04 | Z |      |      | Z    |      |                    |
| JIS78 Forms                      | jp78 | Z |      |      | Z    |      |                    |
| JIS83 Forms                      | jp83 | Z |      |      | Z    |      |                    |
| JIS90 Forms                      | jp90 | Z |      |      | Z    |      |                    |
| Leading Jamo Forms               | ljmo | Z |      |      | Z    |      |                    |
| NLC Kanji Forms                  | nlck | Z |      |      | Z    |      |                    |
| Proportional Alternate Widths    | palt | Z |      |      | Z    |      |                    |
| Proportional Kana                | pkna | Z |      |      | Z    |      |                    |
| Proportional Widths              | pwid | Z |      |      | Z    |      |                    |
| Quarter Widths                   | qwid | Z |      |      | Z    |      |                    |
| Ruby Notation Forms              | ruby | Z |      |      | Z    |      |                    |
| Simplified Forms                 | smpl | Z |      |      | Z    |      |                    |
| Third Width Forms                | twid | Z |      |      | Z    |      |                    |
| Traditional Forms                | trad | Z |      |      | Z    |      |                    |
| Traditional Name Forms           | tnam | Z |      |      | Z    |      |                    |
| Trailing Jamo Forms              | tjmo | Z |      |      | Z    |      |                    |
| Vert Contextual Half Spacing     | vchw | Z |      |      | Z    |      |                    |
| Vert Proportional Alt Metrics    | vpal | Z |      |      | Z    |      |                    |
| Vertical Alternate Forms         | vert | Z |      |      | Z    |      |                    |
| Vertical Alternates and Rotation | vrt2 | Z |      |      | Z    |      |                    |
| Vertical Alternates for Rotation | vrtr | Z |      |      | Z    |      |                    |
| Vertical Half Metrics            | vhal | Z |      |      | Z    |      |                    |
| Vertical Kana Alternates         | vkna | Z |      |      | Z    |      |                    |
| Vertical Kerning                 | vkrn | Z |      |      | Z    |      |                    |
| Vowel Jamo Forms                 | vjmo | Z |      |      | Z    |      |                    |
| Access all alternates            | aalt | 1 |      |      |      |      | Diagnostic only.   |
| Flattened accent forms           | flac | 1 |      |      |      | F    |                    |
| Glyph composition/decomp         | ccmp | 1 |      |      |      |      |                    |
| Hangul                           | hngl | Ю |      |      |      |      | Deprecated         |
| Mathematical Greek               | mgrk | 1 |      |      |      | F    |                    |
| Microsoft Early Typography       | mset | Ю |      |      |      |      | Windows 95         |
| Optical Size                     | size | Ю |      |      |      |      | Superseded by STAT |

### Text Styles

| Horiz | Vert | Other | Composer | Order | Parameter | Code                                 | Allowed Values                   | Note                                                                   |
| ----- | ---- | ----- | -------- | ----- | --------- | ------------------------------------ | -------------------------------- | ---------------------------------------------------------------------- |
|       |      | x     |          | I     |           | Text Properties                      | <style:text-properties ... >     |                                                                        |                                                  |
|       |      | x     |          |       | a.        | Font name                            | style:font-name                  | [name]                                                                 |                                                  |
|       |      | x     |          |       | b.        | Font family                          | fo:font-family                   | [name]                                                                 |                                                  |
|       |      | x     |          |       | c.        | Font typeface                        | style:font-style-name            | [name]                                                                 |                                                  |
|       |      | x     |          |       |           | Font style                           | fo:font-style                    | normal, italic, oblique                                                |                                                  |
|       |      | x     |          |       |           | Font weight                          | fo:font-weight                   | normal, bold, 100, 200, 300, 400, 500, 600, 700, 800, 900              |                                                  |
|       |      | x     |          |       | d.        | Font pitch                           | style:font-pitch                 | ″[variable, fixed]″                                                    |                                                  |
|       | x    |       |          |       | e.        | Font size                            | fo:font-size                     | ″[n]pt″                                                                |                                                  |
|       |      |       | C        |       | f.        | Language                             | fo:language                      | ″[ISO639]”                                                             |                                                  |
|       |      |       | C        |       | g.        | Country                              | fo:country                       | “[ISO3166]”                                                            |                                                  |
|       |      | x     |          |       | h.        | Font color                           | fo:color                         | ″[#html]                                                               |                                                  |
|       |      | x     |          |       | i.        | Small Cap effect                     | fo:font-variant                  | ″[small-caps, normal]                                                  | without, Capitals, Lower case, Title, Small Caps |
|       |      | x     |          |       | g.        | Text Cap effects                     | fo:text-transform                | "[none, uppercase, lowercase, capitalize]"                             |                                                  |
|       |      | x     |          |       | h.        | Relief                               | style:font-relief                | ″[embossed,?]″ without, embossed, engraved                             |                                                  |
|       |      | x     |          |       | i.        | Outline                              | style:text-outline               | ″[true, false]″                                                        |                                                  |
|       |      | x     |          |       | j.        | Shadow                               | fo:text-shadow                   | ″[n]pt [n]pt″                                                          |                                                  |
|       |      | x     |          |       | k.        | Blinking                             | style:text-blinking              | ″[true, false]″                                                        |                                                  |
|       |      | x     |          |       | l.        | Hidden                               | text:display                     | ″[none, true, conditional]″                                            |                                                  |
|       |      | x     |          |       | m.        | Overline style                       | style:text-overline-style        | ″[none, dash, dot-dash, dot-dot-dash, dotted, long-dash, solid, wave]″ |                                                  |
|       |      | x     |          |       | n.        | Overline width                       | style:text-overline-width        | ″[auto, bold, n%]″                                                     |                                                  |
|       |      | x     |          |       | o.        | Overline color                       | style:text-overline-color        | ″#[html]″                                                              |                                                  |
|       |      | x     |          |       | p.        | Overline mode                        | style:text-overline-mode         | ″[continuous, skip-whitespace]″                                        |                                                  |
|       |      | x     |          |       | q.        | Strikethrough style                  | style:text-line-through-style    | ″[solid,?]″                                                            |                                                  |
|       |      | x     |          |       | r.        | Strikethrough type                   | style:text-line-through-type     | ″[double,?]″                                                           |                                                  |
|       |      | x     |          |       | s.        | Strikethrough mode                   | style:text-overline-mode         | ″[continuous, skip-whitespace]″                                        |                                                  |
|       |      | x     |          |       | t.        | Underline style                      | style:text-underline-style       | ″[none, dash, dot-dash, dot-dot-dash, dotted, long-dash, solid, wave]″ |                                                  |
|       |      | x     |          |       | u.        | Underline width                      | style:text-underline-width       | ″[auto, bold, n%]″                                                     |                                                  |
|       |      | x     |          |       | v.        | Underline color                      | style:text-underline-color       | ″#[html]″                                                              |                                                  |
|       |      | x     |          |       | w.        | Underline mode                       | style:text-underline-mode        | ″[continuous, skip-whitespace]″                                        |                                                  |
|       | x    | x     |          |       | x.        | Text Position                        | style:text-position              | ″[n]% [n]%″ or ″[sub, super] [n]%″                                     |                                                  |
|       |      | x     |          |       | y.        | Text Scale width                     | style:text-scale                 | ″[n]%″                                                                 |                                                  |
|       |      | x     |          |       | z.        | Text Rotation angle                  | style:text-rotation-angle        | ″[0,90,180]″                                                           |                                                  |
|       |      | x     |          |       | za.       | Text Rotation scale                  | style:text-rotation-scale        | ″[fixed, line-height]″                                                 |                                                  |
|       |      |       | C        |       | zc.       | Text Spacing                         | fo:letter-spacing                | ″[normal], [n]em, [n]pt″                                               |                                                  |
|       |      |       | C        |       | zd.       | Text Pair Kerning                    | style:letter-kerning             | ″[true, false]″                                                        |                                                  |
|       |      |       | C        |       | ze.       | Hyphenation                          | fo:hyphenate                     | ″[true, false]″                                                        |                                                  |
|       |      |       | C        |       | zf        | Hyphenation Characters at line end   | fo:hyphenation-remain-char-count | ″[n]″                                                                  |                                                  |
|       |      |       | C        |       | zg.       | Hyphenation Characters at line begin | fo:hyphenation-push-char-count   | ″[n]″                                                                  |                                                  |

### Paragraph Styles

| Horiz | Vert | Other | Composer | Order | Parameter | Code                        | Allowed Values                                                                                                | Note                                              |
| ----- | ---- | ----- | -------- | ----- | --------- | --------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------- |
|       |      |       |          | I.    |           | Style Definition            | <style:style ... >                                                                                            |                                                   | Items in this section are parameters within the style: tag                                                                                      |
|       |      | x     |          | I.    | a.        | Name                        | style:name                                                                                                    | ″[name]″                                          |                                                                                                                                                 |
|       |      |       |          | I.    | b.        | Display Name                | style:display-name                                                                                            | "[name]"                                          |                                                                                                                                                 |
|       |      | x     |          | I.    | c.        | Type                        | style:family                                                                                                  | [″paragraph″,″text″,"section"]                    | text styles contain only text parameters<br>paragraph styles contain paragraph and text parameters<br>section styles contain section parameters |
|       |      | x     |          | I.    | d.        | Autoupdate                  | style:auto-update                                                                                             | [″true″, ″false″]                                 |                                                                                                                                                 |
|       |      | x     |          | I.    | e.        | Next style                  | style:next-style-name                                                                                         | ″[name]″                                          |                                                                                                                                                 |
|       |      | x     |          | I.    | f.        | Inherit from                | style:parent-style-name                                                                                       | ″[name]″                                          |                                                                                                                                                 |
|       |      | x     |          | I.    | g.        | Category                    | style:class                                                                                                   | ″text″                                            |                                                                                                                                                 |
|       |      | x     |          | I.    | h         | Master Page                 | style:master-page-name                                                                                        | "[name]"                                          |                                                                                                                                                 |
|       |      |       |          | II.   |           | Background                  | <loext:graphic-properties ... />                                                                              |                                                   | parameters within the background tag                                                                                                            |
|       |      | x     |          | II.   | a.        | Background type             | draw:fill                                                                                                     | ″[none, solid, gradient, bitmap, pattern, hatch]″ |                                                                                                                                                 |
|       |      | x     |          | II.   |           | Solid Color Background      |                                                                                                               |                                                   |                                                                                                                                                 |
|       |      | x     |          | II.   | b.        | Background color            | draw:fill-color                                                                                               | ″[#html]″                                         |                                                                                                                                                 |
|       |      | x     |          | II.   |           | 3\. ″gradient″              |                                                                                                               |                                                   |                                                                                                                                                 |
|       |      | x     |          | II.   |           | 4\. ″bitmap″                |                                                                                                               |                                                   |                                                                                                                                                 |
|       |      | x     |          | II.   |           | 5\. ″pattern″               |                                                                                                               |                                                   |                                                                                                                                                 |
|       |      | x     |          | II.   | c.        | Background image            | draw:fill-image-name                                                                                          | ″[name]″                                          |                                                                                                                                                 |
|       |      | x     |          | II.   |           | 6\. ″hatch″                 |                                                                                                               |                                                   |                                                                                                                                                 |
|       |      |       |          | III.  |           | Paragraph properties        | <style:paragraph-properties ... >                                                                             |                                                   | parameters within the paragraph properties tag                                                                                                  |
| x     |      |       |          | III.  | a.        | Indent before text          | fo:margin-left                                                                                                | ″[n]pt″                                           |                                                                                                                                                 |
| x     |      |       |          | III.  | b.        | Indent after text           | fo:margin-right                                                                                               | ″[n]pt″                                           |                                                                                                                                                 |
| x     |      |       |          | III.  | c.        | Indent first line           | fo:text-indent                                                                                                | ″[n]pt″                                           |                                                                                                                                                 |
| x     |      |       |          | III.  | d.        | Indent Automatic            | style:auto-text-indent                                                                                        | ″[true, false]″                                   |                                                                                                                                                 |
|       | x    |       |          | III.  | e.        | Spacing above paragraph     | fo:margin-top                                                                                                 | ″[n]pt″                                           |                                                                                                                                                 |
|       | x    |       |          | III.  | f.        | Spacing below paragraph     | fo:margin-bottom                                                                                              | ″[n]pt″                                           |                                                                                                                                                 |
|       | x    |       |          | III.  | g.        | Compress similar paragraphs | loext:contextual-spacing                                                                                      | ″[true, false]″                                   |                                                                                                                                                 |
|       | x    |       |          | III.  | h.        | Line spacing                | fo:line-height                                                                                                | ″[n]pt″                                           |                                                                                                                                                 |
|       | x    |       |          | III.  | i.        | Register-true               | style:register-true                                                                                           | ″[true, false]″                                   |                                                                                                                                                 |
|       |      |       |          | III.  | j.        | Register to style name      | style:register-truth-ref-style-name                                                                           | "[name]"                                          |                                                                                                                                                 |
| x     |      |       |          | III.  | k.        | Alignment options           | fo:text-align                                                                                                 | ″[left, right, center, justified]                 |                                                                                                                                                 |
| x     |      |       |          | III.  | l.        | Alignment last line         | fo:text-align-last                                                                                            | ″[start, center, justify]″                        |                                                                                                                                                 |
| x     |      |       |          | III.  | m.        | Expand single word          | style:justify-single-word                                                                                     | ″[true, false]                                    |                                                                                                                                                 |
|       | ?    |       |          | III.  | n.        | Snap to text grid           | style:register-true                                                                                           | ″[true, false]″                                   |                                                                                                                                                 |
|       |      |       | C        | III.  | o.        | Text-to-text alignment      | style:vertical-align                                                                                          | ″[auto, baseline, top, middle, bottom]            |                                                                                                                                                 |
|       |      |       | C        | III.  | p.        | Text Direction              | style:writing-mode                                                                                            | ″[page, lr-tb, rl-tb]″                            |                                                                                                                                                 |
|       |      |       | C        | III.  | q.        | Max consecutive hyphens     | fo:hyphenation-ladder-count                                                                                   | [n]                                               |                                                                                                                                                 |
|       | x    |       |          | III.  | r.        | Insert break before         | fo:break-before                                                                                               | ″[auto, page, column]″                            |                                                                                                                                                 |
|       | x    |       |          | III.  | s.        | Insert break after          | fo:break-after                                                                                                | ″[auto, page, column]″                            |                                                                                                                                                 |
|       | x    |       |          | III.  | t.        | Do not split paragraph      | fo:keep-together                                                                                              | ″[auto,always]″                                   |                                                                                                                                                 |
|       | x    |       |          | III.  | u.        | Keep with next paragraph    | fo:keep-with-next                                                                                             | ″[auto, always]″                                  |                                                                                                                                                 |
|       |      |       | C        | III.  | v.        | Orphan control              | fo:orphans                                                                                                    | ″[n]″                                             | lines                                                                                                                                           |
|       |      |       | C        | III.  | w.        | Widow control               | fo:widows                                                                                                     | ″[n]″                                             | lines                                                                                                                                           |
|       |      | x     |          | IV.   |           | Drop cap                    | <style:drop-cap … />                                                                                          |                                                   |                                                                                                                                                 |
|       |      | x     |          | IV.   | a.        | Drop cap lines              | style:lines                                                                                                   | ″[n]″                                             | lines                                                                                                                                           |
|       |      | x     |          | IV.   | b.        | Space after drop cap        | style:distance                                                                                                | ″[n]pt″                                           |                                                                                                                                                 |
|       |      | x     |          | IV.   | c.        | Length                      | style:length                                                                                                  |                                                   |                                                                                                                                                 |
|       |      | x     |          | IV.   | c.        | Drop cap style              | ″[n]pt″ style:style-name                                                                                      | ″[name]″                                          |                                                                                                                                                 |
| x     |      |       |          | V.    |           | Tab stops                   | <style:tab-stops> ... </style:tab-stops>                                                                      |                                                   |                                                                                                                                                 |
| x     |      |       |          | V.    | a.        | Left align tab              | <style:tab-stop style:position=″[n]pt″/ style:type=″left″>                                                    |                                                   |                                                                                                                                                 |
| x     |      |       |          | V.    | b.        | Right align tab             | <style:tab-stop style:position=″[n]pt″/ style:type=″right″>                                                   |                                                   |                                                                                                                                                 |
| x     |      |       |          | V.    | c.        | Center align tab            | <style:tab-stop style:position=″[n]pt″/ style:type=″center″/>                                                 |                                                   |                                                                                                                                                 |
| x     |      |       |          | V.    | d.        | Number align tab            | <style:tab-stop style:position=″[n]pt″ style:type=″char″ style:char=″.″/>                                     |                                                   |                                                                                                                                                 |
| x     |      |       |          | V.    | e.        | Leader tab                  | <style:tab-stop style:position=″[n]pt″ style:type=″right″ style:leader-style=″dotted″ style:leader-text=″.″/> |                                                   |                                                                                                                                                 |

### Fixed Styles
| Order | Parameter              | Allowed Values                                                                                                                                    | Note                                |
| ----- | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------- |
| I.    | Footnotes              | <text:notes-configuration ... />                                                                                                                  |                                     |       |
|       | Type                   | text:note-class                                                                                                                                   | "footnote"                          |       |
|       | Format                 | style:num-format                                                                                                                                  | "[a,A,1,i,I]"                       |       |
|       | Start Value            | text:start-value                                                                                                                                  | "[n]"                               |       |
|       | Position               | text:footnotes-position                                                                                                                           | "[text, page, section or document]" |       |
|       | Restart numbering      | text:start-numbering-at="document"/>                                                                                                              | "[document, chapter, page]"         |       |
|       | Footnote Anchor        | <style:style style:name="Footnote_20_anchor" style:display-name="Footnote anchor" style:family="text" style:hidden="true"> <style:text-properties |                                     |       |
|       | Anchor text styles     | {{insert text style here}}                                                                                                                        |                                     |       |
|       |                        | \>                                                                                                                                                |                                     |       |
|       | Footnote Symbol        | <style:style style:name="Footnote_20_Symbol" style:display-name="Footnote Symbol" style:family="text" style:hidden="true"><style:text-properties  |                                     |       |
|       | Symbol text styles     | {{insert text style here}}                                                                                                                        |                                     |       |
|       |                        | \></style:style>                                                                                                                                  |                                     |       |
| II.   | EndNotes               | <text:notes-configuration                                                                                                                         |                                     |       |
|       |                        | text:note-class="endnote"                                                                                                                         |                                     |       |
|       |                        | style:num-format="i"                                                                                                                              |                                     |       |
|       |                        | text:start-value="0"/>                                                                                                                            |                                     |       |
|       | Endnote Anchor         | <style:style style:name="Endnote_20_anchor" style:display-name="Endnote anchor" style:family="text" style:hidden="true"><style:text-properties    |                                     |       |
|       | Anchor Text properties | style:text-position="super 58%"/>                                                                                                                 |                                     |       |
|       |                        | </style:style>                                                                                                                                    |                                     |       |
|       | Endnote Symbol         | <style:style style:name="Endnote_20_Symbol" style:display-name="Endnote Symbol" style:family="text" style:hidden="true"><style:text-properties    |                                     |       |
|       |                        |                                                                                                                                                   |                                     |       |
|       |                        | \></style:style>                                                                                                                                  |                                     |       |

###Section Styles

| Order | Parameter | Code                | Allowed Values                            | Note                            |
| ----- | --------- | ------------------- | ----------------------------------------- | ------------------------------- |
| I.    |           | Section ID          | <style:style ... >                        |                                 |                                   |
|       | a.        | Section name        | style:name                                | "[name]"                        |                                   |
|       | b.        | Style type          | style:family                              | "section"                       |                                   |
| II.   |           | Section Properties  | <style:section-properties ... >           |                                 |                                   |
|       | a.        | Don't Balance Cols  | text:dont-balance-text-columns            | "[true,false]"                  |                                   |
|       | b.        | Left Margin         | fo:margin-left                            | "[n]pts"                        |                                   |
|       | c.        | Right Margin        | fo:margin-right                           | "[n]pts"                        |                                   |
|       | c.        | Background Color    | fo:background-color                       | "[#html]"                       |                                   |
|       | f.        | Protected           | style:protect                             |                                 |                                   |
|       | g.        | Text Direction      | style:writing-mode                        | "[lr-tb,rl-tb]"                 |                                   |
|       | h.        |                     | text:condition                            | ?                               |                                   |
|       | i.        |                     | text:is-hidden                            | "[true,false]"                  |                                   |
|       | d.        | Open to Edit        | style:editable                            | "[true,false]"                  |                                   |
| III.  |           | Gen Columns         | <style:columns ... />                     |                                 |                                   |
|       | a.        | Number of Cols      | fo:column-count                           | "[n]"                           |                                   |
|       | b.        | Gutter              | fo:column-gap                             | "[n]pts"                        |                                   |
| IV.   |           | Separator           | <style:column-sep ... />"                 |                                 |                                   |
|       | a.        | Separator Style     | style:style                               | "[none, solid, dotted, dashed]" |                                   |
|       | b.        | Separator Width     | style:width                               | "[n]pts"                        |                                   |
|       | c.        | Separator Height    | style:height                              | "[n]%"                          |                                   |
|       | d.        | Separator Color     | style:color                               | "[HTML]"                        |                                   |
|       | e.        |                     | style:vertical-align                      | [?]                             |                                   |
| V.    |           | Column n            | <style:column ... />                      |                                 | Repeat for each column            |
|       | a.        | Column width        | style:rel-width                           | "[n]\*"                         | (appears to be % \*100, 10000=all |
|       | b.        |                     | fo:space-before                           |                                 |                                   |
|       | c.        |                     | fo:space-after                            |                                 |                                   |
|       | d.        | Starting margin (L) | fo:start-indent                           | "[n]pt"                         |                                   |
|       | e.        | Ending Margin (R)   | fo:end-indent                             | "[n]pt"                         |                                   |
| VI.   |           | Footnotes           | <text:notes-configuration ... />          |                                 |                                   |
|       | a.        | Annotation type     | text:note-class                           | "footnote"                      |                                   |
|       | b.        | Starting value      | text:start-value                          | "[n]"                           | next foot note numeric            |
|       | c.        | Prefix              | style:num-prefix                          | "[x]"                           |                                   |
|       | d.        | Suffix              | style:num-suffix                          | "[x]"                           |                                   |
|       | e.        | Format              | style:num-format                          | "[1,a,A,?]"                     |                                   |
| VII.  |           | End Notes           | <text:notes-configuration ... />          |                                 |                                   |
|       | a.        | Annotation type     | text:note-class                           | "footnote"                      |                                   |
|       | b.        | Starting value      | text:start-value                          | "[n]"                           |                                   |
|       | c.        | Prefix              | style:num-prefix                          | "[x]"                           |                                   |
|       | d.        | Suffix              | style:num-suffix                          | "[x]"                           |                                   |
|       | e.        | Format              | style:num-format                          | "[1,a,A,?]"                     |                                   |
|       | f.        | Sync                | style:num-letter-sync="true"/>            | "[true,false]"                  |                                   |
|       |           |                     | </style:section-properties></style:style> |                                 |                                   |

### Page Styles

| Order | Parameter | Code                            | Allowed Values                                      | Note      |
| ----- | --------- | ------------------------------- | --------------------------------------------------- | --------- |
| I.    |           | Page ID                         | <style:page-layout ... >                            | pm9       |       |
|       |           | Name                            | style:name                                          | "[name]"  |       |
|       |           | Usage                           | style:page-usage                                    | mirrored> |       |
| II.   |           | Layout Properties               | <style:page-layout-properties                       |           |       |
|       |           | Width                           | fo:page-width                                       | 432pt     |       |
|       |           | Height                          | fo:page-height                                      | 648pt     |       |
|       |           | Number format                   | style:num-format                                    | 1         |       |
|       |           | Orientation                     | style:print-orientation                             | portrait  |       |
|       |           | Top Margin                      | fo:margin-top                                       | 29.99pt   |       |
|       |           | Bot Margin                      | fo:margin-bottom                                    | 29.99pt   |       |
|       |           | Left Margin                     | fo:margin-left                                      | 40pt      |       |
|       |           | Right Margin                    | fo:margin-right                                     | 29.99pt   |       |
|       |           | Background                      | fo:background-color                                 | #fffff0   |       |
|       |           | Registered Text Reference Style | style:register-truth-ref-style-name                 | m         |       |
|       |           | Text Direction                  | style:writing-mode                                  | lr-tb     |       |
|       |           | Grid Mode                       | style:layout-grid-mode                              | none      |       |
|       |           | Grid Color                      | style:layout-grid-color                             | #c0c0c0   |       |
|       |           | Grid Lines                      | style:layout-grid-lines                             | 44        |       |
|       |           | Grid Base Height                | style:layout-grid-base-height                       | 15.59pt   |       |
|       |           | Grid Ruby Height                | style:layout-grid-ruby-height                       | 0pt       |       |
|       |           | Ruby Layout below               | style:layout-grid-ruby-below                        | FALSE     |       |
|       |           | Print Grid                      | style:layout-grid-print                             | TRUE      |       |
|       |           | Display Grid                    | style:layout-grid-display                           | TRUE      |       |
|       |           | Grid Width                      | style:layout-grid-base-width                        | 10.49pt   |       |
|       |           | Snap to Grid                    | style:layout-grid-snap-to                           | TRUE      |       |
|       |           | Background Type                 | draw:fill                                           | solid     |       |
|       |           | Background Color                | draw:fill-color                                     | #fffff0   |       |
|       |           | Footnote Max                    | style:footnote-max-height                           | 0pt>      |       |
| III.  |           | Column Settings                 | <style:columns                                      |           |       |
|       |           | Number of Columns               | fo:column-count                                     | 1         |       |
|       |           | Gutter                          | fo:column-gap                                       | 0pt/>     |       |
| IV.   |           | Footnote Settings               | <style:footnote-sep                                 |           |       |
|       |           | Footnote Separator Weight       | style:width                                         | 0.26pt    |       |
|       |           | Footnote Separator Style        | style:line-style="solid"                            |           |       |
|       |           | Footnote Separator Alignment    | style:adjustment="center"                           |           |       |
|       |           | Footnote Separator Length       | style:rel-width="99%"                               |           |       |
|       |           | Footnot Separator Color         | style:color="#000000"                               |           |       |
|       |           |                                 | /></style:page-layout-properties>                   |           |       |
| V.    |           | Header Properties               | <style:header-style><style:header-footer-properties |           |       |
|       |           |                                 | svg:height="2.89pt"                                 |           |       |
|       |           | Left Margin                     | fo:margin-left="2.01pt"                             |           |       |
|       |           | Right Margin                    | fo:margin-right="2.01pt"                            |           |       |
|       |           | Bottom Margin                   | fo:margin-bottom="0pt"                              |           |       |
|       |           | Top Frame Style                 | fo:border-top="none"                                |           |       |
|       |           | Bottom Frame Style              | fo:border-bottom="0.06pt solid #000000"             |           |       |
|       |           | Left Frame Style                | fo:border-left="none"                               |           |       |
|       |           | Right Frame Style               | fo:border-right="none"                              |           |       |
|       |           | Padding                         | fo:padding="1.39pt"                                 |           |       |
|       |           | Background Color                | fo:background-color="#ffe4e1"                       |           |       |
|       |           | Dynamic Spacing                 | style:dynamic-spacing="false"                       |           |       |
|       |           | Backgrount Type                 | draw:fill="solid"                                   |           |       |
|       |           | Background Color                | draw:fill-color="#ffe4e1"                           |           |       |
|       |           | Background Opacity              | draw:opacity="40%"                                  |           |       |
|       |           |                                 | /></style:header-style>                             |           |       |
|       | VI.       | Footer Properties               | <style:footer-style><style:header-footer-properties |           |       |
|       |           |                                 | svg:height="2.89pt"                                 |           |       |
|       |           | Left Margin                     | fo:margin-left="0.99pt"                             |           |       |
|       |           | Right Margin                    | fo:margin-right="0.99pt"                            |           |       |
|       |           | Top Margin                      | fo:margin-top="0pt"                                 |           |       |
|       |           | Top Frame Style                 | fo:border-top="0.06pt solid #000000"                |           |       |
|       |           | Bottom Frame Style              | fo:border-bottom="none"                             |           |       |
|       |           | Left Frame Style                | fo:border-left="none"                               |           |       |
|       |           | Right Frame Style               | fo:border-right="none"                              |           |       |
|       |           | Padding                         | fo:padding-top="2.01pt"                             |           |       |
|       |           | Padding Bottom                  | fo:padding-bottom="0.99pt"                          |           |       |
|       |           | Padding left                    | fo:padding-left="0.99pt"                            |           |       |
|       |           | Padding right                   | fo:padding-right="2.01pt"                           |           |       |
|       |           | Background color                | fo:background-color="#fff8dc"                       |           |       |
|       |           | Dynamic Spacing                 | style:dynamic-spacing="false"                       |           |       |
|       |           | Background type                 | draw:fill="solid"                                   |           |       |
|       |           | Background Color                | draw:fill-color="#fff8dc"                           |           |       |
|       |           |                                 | /></style:footer-style>                             |           |       |
|       |           |                                 | </style:page-layout>                                |           |       |

### LibreWriter Config

| oo  | no | T  | Desc | config:name                            | Inside of                      | config:type  | Found           | Range | Comp | Section              | Type              | Evangard 22 Prompt      | Evangard 23 Prompt              | Evangard 23 Default | Evangard Tooltip                             | LO Dialog                   | LO 7.4 Prompt                              |
| --- | -- | -- | ---- | -------------------------------------- | ------------------------------ | ------------ | --------------- | ----- | ---- | -------------------- | ----------------- | ----------------------- | ------------------------------- | ------------------- | -------------------------------------------- | --------------------------- | ------------------------------------------ |
| 37  | 1  |    |      | DoNotResetParaAttrsForNumFont          | <"ooo:configuration-settings"> | boolean      | FALSE           |       |      | Advanced Composition | Character Styles  |                         |                                 |                     |                                              |                             |                                            |
| 27  | 2  |    |      | SmallCapsPercentage66                  | <"ooo:configuration-settings"> | boolean      | FALSE           |       | X    | Advanced Composition | Character Styles  |                         | Legacy small caps               |                     |                                              |                             |                                            |
| 38  | 3  |    |      | StylesNoDefault                        | <"ooo:configuration-settings"> | boolean      | FALSE           |       | X    | Advanced Composition | Typography        |                         | No default style                |                     |                                              |                             |                                            |
| 64  | 4  |    |      | IsKernAsianPunctuation                 | <"ooo:configuration-settings"> | boolean      | TRUE            |       | X    | Composition          | Complex           |                         | Kern asian punctuation          |                     |                                              |                             |                                            |
| 76  | 5  |    |      | PrintProspectRTL                       | <"ooo:configuration-settings"> | boolean      | FALSE           |       |      | Composition          | Complex           |                         | Print prospect RTL              |                     |                                              |                             |                                            |
| 86  | 6  |    |      | ChartAutoUpdate                        | <"ooo:configuration-settings"> | boolean      | TRUE            |       |      | Composition          | Content           |                         | Auto update charts              | false               |                                              | Options LOW General         | Auto Update Charts                         |
| 17  | 7  | e. |      | EmbedFonts                             | <"ooo:configuration-settings"> | boolean      | FALSE           |       | X    | Composition          | Content           |                         | Embed Fonts                     | false               |                                              |                             |                                            |
| 23  | 8  |    |      | EmbedSystemFonts                       | <"ooo:configuration-settings"> | boolean      | FALSE           |       | X    | Composition          | Content           |                         | Embed system fonts              | false               |                                              |                             |                                            |
| 5   | 9  | c. |      | PrintAnnotationMode                    | <"ooo:configuration-settings"> | short        | 0               |       |      | Composition          | Content           |                         | Print comments                  | 0                   | 0-None, 1-Only, 2-Document, 3-Page, 4-Margin | Options Print (Comments)    | Comments (location) [0-4]                  |
| 66  | 10 |    |      | PrintBlackFonts                        | <"ooo:configuration-settings"> | boolean      | TRUE            |       | X    | Composition          | Content           |                         | Print text in black             |                     |                                              | Options Print (Contents)    | Print text in black                        |
| 48  | 11 |    |      | PrintDrawings                          | <"ooo:configuration-settings"> | boolean      | TRUE            |       |      | Composition          | Content           |                         | Print drawings                  |                     |                                              |                             |                                            |
| 77  | 12 |    |      | PrintEmptyPages                        | <"ooo:configuration-settings"> | boolean      | FALSE           |       | X    | Composition          | Content           |                         | Print blank pages               |                     |                                              | Options Print (Other)       | Print automatically inserted blank pages   |
| 6   | 13 | d. |      | PrintGraphics                          | <"ooo:configuration-settings"> | boolean      | TRUE            |       |      | Composition          | Content           |                         | Print graphics                  |                     |                                              | Options Print (Contents)    | Images and objects                         |
| 82  | 14 |    |      | PrintHiddenText                        | <"ooo:configuration-settings"> | boolean      | FALSE           |       | X    | Composition          | Content           |                         | Print hidden text               |                     |                                              | Options Print (Contents)    | Hidden Text                                |
| 7   | 15 | e. |      | PrintLeftPages                         | <"ooo:configuration-settings"> | boolean      | TRUE            |       |      | Composition          | Content           |                         | Print left pages only           |                     |                                              | Options Print (Pages)       | Left Pages                                 |
| 4   | 16 | b. |      | PrintPageBackground                    | <"ooo:configuration-settings"> | boolean      | TRUE            |       |      | Composition          | Content           |                         | Print background                |                     |                                              | Options Print (Contents)    | Page Background                            |
| 8   | 17 | f. |      | PrintProspect                          | <"ooo:configuration-settings"> | boolean      | FALSE           |       |      | Composition          | Content           |                         | Print prospect                  |                     |                                              |                             |                                            |
| 15  | 18 | c. |      | PrintReversed                          | <"ooo:configuration-settings"> | boolean      | FALSE           |       |      | Composition          | Content           |                         | Print reverse order             |                     |                                              |                             |                                            |
| 9   | 19 | h. |      | PrintRightPages                        | <"ooo:configuration-settings"> | boolean      | TRUE            |       |      | Composition          | Content           |                         | Print right pages only          |                     |                                              | Options Print (Pages)       | Right Pages                                |
| 25  | 20 |    |      | PrintTables                            | <"ooo:configuration-settings"> | boolean      | TRUE            |       |      | Composition          | Content           |                         | Print tables                    |                     |                                              |                             |                                            |
| 12  | 21 | e. |      | PrintTextPlaceholder                   | <"ooo:configuration-settings"> | boolean      | FALSE           |       |      | Composition          | Content           |                         | Placeholder text                |                     |                                              |                             |                                            |
| 80  | 22 |    |      | FieldAutoUpdate                        | <"ooo:configuration-settings"> | boolean      | TRUE            |       |      | Composition          | Contents, Headers |                         | Update TOC                      | false               |                                              | Options LOW General         | Auto Update Fields                         |
| 40  | 23 |    |      | LinkUpdateMode                         | <"ooo:configuration-settings"> | short        | 1               | 0-2   |      | Composition          | Graphics          |                         | Update links                    |                     |                                              | Options LOW General         | Update links when loading                  |
| 19  | 24 |    |      | BackgroundParaOverDrawings             | <"ooo:configuration-settings"> | boolean      | FALSE           |       | X    | Composition          | Graphics          |                         |                                 |                     |                                              |                             |                                            |
| 20  | 25 |    |      | ClippedPictures                        | <"ooo:configuration-settings"> | boolean      | FALSE           |       |      | Composition          | Graphics          |                         | Picture Clipping                |                     |                                              |                             |                                            |
| 81  | 26 |    |      | UseFormerObjectPositioning             | <"ooo:configuration-settings"> | boolean      | FALSE           |       | X    | Composition          | Graphics          | Legacy Positioning      | Legacy positioning              |                     |                                              |                             |                                            |
| 61  | 27 |    |      | IgnoreFirstLineIndentInNumbering       | <"ooo:configuration-settings"> | boolean      | FALSE           |       |      | Composition          | List              |                         | Ignore indent numbers           |                     |                                              |                             |                                            |
| 62  | 28 |    |      | OutlineLevelYieldsNumbering            | <"ooo:configuration-settings"> | boolean      | FALSE           |       |      | Composition          | List              |                         | Outline numbers                 |                     |                                              |                             |                                            |
| 45  | 29 |    |      | TabAtLeftIndentForParagraphsInList     | <"ooo:configuration-settings"> | boolean      | FALSE           |       |      | Composition          | List              |                         | Lists use tabs                  |                     |                                              |                             |                                            |
| 79  | 30 |    |      | UseOldNumbering                        | <"ooo:configuration-settings"> | boolean      | FALSE           |       |      | Composition          | List              |                         | Legacy numbered list            |                     |                                              |                             |                                            |
| 14  | 31 | b. |      | ApplyParagraphMarkFormatToNumbering    | <"ooo:configuration-settings"> | boolean      | FALSE           |       |      | Composition          | List              |                         | Use dropcap style for number    |                     |                                              |                             |                                            |
| 22  | 32 |    |      | UnbreakableNumberings                  | <"ooo:configuration-settings"> | boolean      | FALSE           |       |      | Composition          | List              |                         | Unbreakable numbers             |                     |                                              |                             |                                            |
| 32  | 33 |    |      | CurrentDatabaseCommand                 | <"ooo:configuration-settings"> | string       |                 |       |      | Composition          | Merge             |                         | DB command                      |                     |                                              |                             |                                            |
| 35  | 34 |    |      | CurrentDatabaseCommandType             | <"ooo:configuration-settings"> | int          | 0               |       |      | Composition          | Merge             |                         | DB query type                   |                     |                                              |                             |                                            |
| 50  | 35 |    |      | CurrentDatabaseDataSource              | <"ooo:configuration-settings"> | string       |                 |       |      | Composition          | Merge             |                         | DB source                       |                     |                                              |                             |                                            |
| 69  | 36 |    |      | EmbeddedDatabaseName                   | <"ooo:configuration-settings"> | string       |                 |       |      | Composition          | Merge             |                         | DB embedded name                |                     |                                              |                             |                                            |
| 54  | 37 |    |      | AddExternalLeading                     | <"ooo:configuration-settings"> | boolean      | TRUE            |       | X    | Composition          | Row Height        |                         | Pad external leading            |                     |                                              |                             |                                            |
| 55  | 38 |    |      | AddVerticalFrameOffsets                | <"ooo:configuration-settings"> | boolean      | FALSE           |       | X    | Composition          | Row Height        |                         | Pad vertical frame spacing      |                     |                                              |                             |                                            |
| 43  | 39 |    |      | PropLineSpacingShrinksFirstLine        | <"ooo:configuration-settings"> | boolean      | TRUE            |       | X    | Composition          | Row Height        |                         | Line spacing shrinks first line |                     |                                              |                             |                                            |
| 47  | 40 |    |      | UnxForceZeroExtLeading                 | <"ooo:configuration-settings"> | boolean      | FALSE           |       | X    | Composition          | Row Height        |                         | Force zero extra leading        |                     |                                              |                             |                                            |
| 29  | 41 |    |      | UseFormerLineSpacing                   | <"ooo:configuration-settings"> | boolean      | FALSE           |       | X    | Composition          | Row Height        | Legacy line spacing     | Legacy line spacing             |                     |                                              | Options LOW Compatibility   |                                            |
| 58  | 42 |    |      | AddFrameOffsets                        | <"ooo:configuration-settings"> | boolean      | FALSE           |       | X    | Composition          | Spacing           |                         | Pad frame offsets               |                     |                                              |                             |                                            |
| 74  | 43 |    |      | InvertBorderSpacing                    | <"ooo:configuration-settings"> | boolean      | FALSE           |       |      | Composition          | Spacing           |                         | Inverse border spacing          |                     |                                              |                             |                                            |
| 56  | 44 |    |      | TreatSingleColumnBreakAsPageBreak      | <"ooo:configuration-settings"> | boolean      | FALSE           |       |      | Composition          | Spacing           |                         | Column breaks to page           |                     |                                              |                             |                                            |
| 53  | 45 |    |      | AddParaSpacingToTableCells             | <"ooo:configuration-settings"> | boolean      | TRUE            |       | X    | Composition          | Tables            |                         | Pad table cells                 |                     |                                              |                             |                                            |
| 87  | 46 |    |      | AddParaTableSpacing                    | <"ooo:configuration-settings"> | boolean      | TRUE            |       | X    | Composition          | Tables            |                         | Pad tables                      |                     |                                              |                             |                                            |
| 83  | 47 |    |      | AddParaTableSpacingAtStart             | <"ooo:configuration-settings"> | boolean      | TRUE            |       | X    | Composition          | Tables            |                         | Pad table start                 |                     |                                              |                             |                                            |
| 28  | 48 |    |      | CollapseEmptyCellPara                  | <"ooo:configuration-settings"> | boolean      | TRUE            |       |      | Composition          | Tables            |                         | Collapse empy cells             |                     |                                              |                             |                                            |
| 67  | 49 |    |      | TableRowKeep                           | <"ooo:configuration-settings"> | boolean      | FALSE           |       |      | Composition          | Tables            |                         | Keep table row                  |                     |                                              |                             |                                            |
| 39  | 50 |    |      | AlignTabStopPosition                   | <"ooo:configuration-settings"> | boolean      | TRUE            |       |      | Composition          | Tabs              |                         | Align tabstop pos               |                     |                                              |                             |                                            |
| 24  | 51 |    |      | TabOverflow                            | <"ooo:configuration-settings"> | boolean      | TRUE            |       |      | Composition          | Tabs              |                         | Tab overflow                    |                     |                                              |                             |                                            |
| 16  | 52 | d. |      | TabOverMargin                          | <"ooo:configuration-settings"> | boolean      | FALSE           |       | X    | Composition          | Tabs              |                         | Tab over margin                 |                     |                                              |                             |                                            |
| 71  | 53 |    |      | TabsRelativeToIndent                   | <"ooo:configuration-settings"> | boolean      | TRUE            |       |      | Composition          | Tabs              |                         | Indent Tabs                     |                     |                                              |                             |                                            |
| 33  | 54 |    |      | ClipAsCharacterAnchoredWriterFlyFrames | <"ooo:configuration-settings"> | boolean      | FALSE           |       | X    | Composition          | Wrap              |                         | Clip frames anchored as char    |                     |                                              |                             |                                            |
| 44  | 55 |    |      | ConsiderTextWrapOnObjPos               | <"ooo:configuration-settings"> | boolean      | FALSE           |       | X    | Composition          | Wrap              |                         | Obj considers text snap         |                     |                                              |                             |                                            |
| 13  | 56 | a. |      | DisableOffPagePositioning              | <"ooo:configuration-settings"> | boolean      | FALSE           |       |      | Composition          | Wrap              |                         | Keep Positioning on page        |                     |                                              |                             |                                            |
| 41  | 57 |    |      | DoNotJustifyLinesWithManualBreak       | <"ooo:configuration-settings"> | boolean      | FALSE           |       | X    | Composition          | Wrap              |                         | Snap manual breaks              |                     |                                              |                             |                                            |
| 21  | 58 |    |      | FloattableNomargins                    | <"ooo:configuration-settings"> | boolean      | FALSE           |       |      | Composition          | Wrap              |                         |                                 |                     |                                              |                             |                                            |
| 73  | 59 |    |      | IgnoreTabsAndBlanksForLineCalculation  | <"ooo:configuration-settings"> | boolean      | FALSE           |       | X    | Composition          | Wrap              |                         | Ignore whitespace               |                     |                                              |                             |                                            |
| 57  | 60 |    |      | MathBaselineAlignment                  | <"ooo:configuration-settings"> | boolean      | TRUE            |       |      | Composition          | Wrap              |                         | Math baseline                   |                     |                                              | Options LOW Formatting Aids | Layout Assistance: Math Baseline Alignment |
| 60  | 61 |    |      | MsWordCompTrailingBlanks               | <"ooo:configuration-settings"> | boolean      | FALSE           |       |      | Composition          | Wrap              |                         | Compatible trailing space       |                     |                                              |                             |                                            |
| 65  | 62 |    |      | PrinterIndependentLayout               | <"ooo:configuration-settings"> | string       | high-resolution |       | X    | Composition          | Wrap              | Printer Indepent Layout | Printer Indepent Layout         |                     |                                              |                             |                                            |
| 52  | 63 |    |      | SubtractFlysAnchoredAtFlys             | <"ooo:configuration-settings"> | boolean      | FALSE           |       | X    | Composition          | Wrap              |                         |                                 |                     |                                              |                             |                                            |
| 18  | 64 | a. |      | SurroundTextWrapSmall                  | <"ooo:configuration-settings"> | boolean      | FALSE           |       | X    | Composition          | Wrap              |                         |                                 |                     |                                              |                             |                                            |
| 49  | 65 |    |      | UseFormerTextWrapping                  | <"ooo:configuration-settings"> | boolean      | FALSE           |       | X    | Composition          | Wrap              | Legacy wrapping         | Legacy wrap                     |                     |                                              | Options LOW Compatibility   |                                            |
| 72  | 66 |    |      | UseOldPrinterMetrics                   | <"ooo:configuration-settings"> | boolean      | FALSE           |       | X    | Composition          | Wrap              | Legacy Print Metrics    | Legacy print metrics            |                     |                                              |                             |                                            |
| 78  | 67 |    |      | ApplyUserData                          | <"ooo:configuration-settings"> | boolean      | TRUE            |       |      | Output               | File Definition   |                         | Apply user data                 |                     |                                              |                             |                                            |
| 84  | 68 |    |      | CharacterCompressionType               | <"ooo:configuration-settings"> | short        | 0               |       | X    | Output               | File Definition   |                         | Compression type                |                     |                                              |                             |                                            |
| 101 | 69 |    |      | encoding                               |                                |              | UTF-8           |       |      | Output               | File Definition   |                         | Encoding                        |                     |                                              |                             |                                            |
| 36  | 70 |    |      | LoadReadonly                           | <"ooo:configuration-settings"> | boolean      | FALSE           |       |      | Output               | File Definition   |                         | Read only                       |                     |                                              |                             |                                            |
| 102 | 71 |    |      | office:version                         |                                |              | 1.2             |       |      | Output               | File Definition   |                         | ODF version                     |                     |                                              |                             |                                            |
| 70  | 72 |    |      | Rsid                                   | <"ooo:configuration-settings"> | int          | 1204945         |       |      | Output               | File Definition   |                         |                                 |                     |                                              |                             |                                            |
| 42  | 73 |    |      | RsidRoot                               | <"ooo:configuration-settings"> | int          | 228262          |       |      | Output               | File Definition   |                         |                                 |                     |                                              |                             |                                            |
| 75  | 74 |    |      | SaveGlobalDocumentLinks                | <"ooo:configuration-settings"> | boolean      | FALSE           |       |      | Output               | File Definition   |                         | Save relative links             |                     |                                              |                             |                                            |
| 85  | 75 |    |      | SaveVersionOnClose                     | <"ooo:configuration-settings"> | boolean      | FALSE           |       |      | Output               | File Definition   |                         |                                 |                     |                                              |                             |                                            |
| 68  | 76 |    |      | UpdateFromTemplate                     | <"ooo:configuration-settings"> | boolean      | TRUE            |       |      | Output               | File Definition   |                         | Update from template            |                     |                                              |                             |                                            |
| 100 | 77 |    |      | version                                | <?xml                          |              | 1.0             |       |      | Output               | File Definition   |                         | XML version                     |                     |                                              |                             |                                            |
| 30  | 78 |    |      | ProtectForm                            | <"ooo:configuration-settings"> | boolean      | FALSE           |       |      | Output               | File Defnition    |                         |                                 |                     |                                              |                             |                                            |
| 51  | 79 |    |      | AllowPrintJobCancel                    | <"ooo:configuration-settings"> | boolean      | TRUE            |       |      | Output               | Printer Config    |                         | Print allow cancel              |                     |                                              |                             |                                            |
| 59  | 80 |    |      | IsLabelDocument                        | <"ooo:configuration-settings"> | boolean      | FALSE           |       |      | Output               | Printer Config    |                         | Label Document                  |                     |                                              |                             |                                            |
| 3   | 81 | a. |      | PrintControls                          | <"ooo:configuration-settings"> | boolean      | TRUE            |       |      | Output               | Printer Config    |                         |                                 |                     |                                              | Options Print (Contents)    | Form Controls                              |
| 63  | 82 |    |      | PrinterName                            | <"ooo:configuration-settings"> | string       |                 |       | X    | Output               | Printer Config    |                         |                                 |                     |                                              |                             |                                            |
| 31  | 83 |    |      | PrinterSetup                           | <"ooo:configuration-settings"> | base64Binary |                 |       |      | Output               | Printer Config    |                         |                                 |                     |                                              |                             |                                            |
| 10  | 84 | c. |      | PrintFaxName                           | <"ooo:configuration-settings"> | string       |                 |       |      | Output               | Printer Config    |                         | Fax name                        |                     |                                              | Options Print (Other)       | Fax:                                       |
| 11  | 85 | d. |      | PrintPaperFromSetup                    | <"ooo:configuration-settings"> | boolean      | FALSE           |       |      | Output               | Printer Config    |                         | Paper from setup                |                     |                                              |                             |                                            |
| 26  | 86 |    |      | PrintSingleJobs                        | <"ooo:configuration-settings"> | boolean      | TRUE            |       |      | Output               | Printer Config    |                         | Print as single pages           |                     |                                              |                             |                                            |
| 34  | 87 |    |      | DoNotCaptureDrawObjsOnPage             | <"ooo:configuration-settings"> | boolean      | FALSE           |       |      | UI                   | UI                |                         |                                 |                     |                                              |                             |                                            |
| 46  | 88 |    |      | RedlineProtectionKey                   | <"ooo:configuration-settings"> | base64Binary |                 |       |      |                      |                   |                         |                                 |                     |                                              |                             |                                            |

###Frame Styles

| Horiz | Vert | Other | Composer | Order | Parameter | Code                      | Allowed Values            | Found Value                                                                                                                                                                                          | Note                                  |
| ----- | ---- | ----- | -------- | ----- | --------- | ------------------------- | ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- |
|       |      |       |          | I.    |           | <style:style              | <style:style ... >        |                                                                                                                                                                                                      |                                       | Items in this section are parameters within the style: tag |
|       |      |       |          |       |           | Name                      | style:name                | ″[name]″                                                                                                                                                                                             | ″[name]″                              |                                                            |
|       |      |       |          |       |           | Family                    | style:family              |                                                                                                                                                                                                      | graphic                               |                                                            |
|       |      |       |          |       |           | Parent Style              | style:parent-style-name   | ″[name]″                                                                                                                                                                                             | Graphics                              |                                                            |
|       |      |       |          | II.   |           | <style:graphic-properties | <style:graphic-properties |                                                                                                                                                                                                      |                                       |                                                            |
|       |      |       |          |       |           | Wrap                      | style:wrap                | ["biggest", "dynamic", "left", "none", "parallel", "right", "run-through"]                                                                                                                           | none                                  |                                                            |
|       |      |       |          |       |           | V Position                | style:vertical-pos        | top, middle, bottom, from-top, below                                                                                                                                                                 | middle                                |                                                            |
|       |      |       |          |       |           | V Relation to             | style:vertical-rel        | baseline, char, frame, frame-content, line, page, page-content, paragraph, paragraph-content, text                                                                                                   | page-content                          |                                                            |
|       |      |       |          |       |           | V Relative Size           | loext:rel-height-rel      |                                                                                                                                                                                                      | paragraph                             |                                                            |
|       |      |       |          |       |           | H Position                | style:horizontal-pos      | center, from-inside, from-left, left, right, inside, outside                                                                                                                                         | center                                |                                                            |
|       |      |       |          |       |           | H Relative position       | style:horizontal-rel      | char, frame, frame-content, frame-end-margin, frame-start-margin, page, page-content, page-end-margin, page-start-margin, paragraph, paragraph-content, paragraph-end-margin, paragraph-start-margin | page-content                          |                                                            |
|       |      |       |          |       |           | H Relative size           | loext:rel-width-rel       |                                                                                                                                                                                                      | paragraph                             |                                                            |
|       |      |       |          |       |           | Mirror                    | style:mirror              | none, horizontal, horizontal-on-odd, horizontal-on-even, vertical                                                                                                                                    | none                                  |                                                            |
|       |      |       |          |       |           | Border                    | fo:border                 |                                                                                                                                                                                                      | 2.01pt solid #666666                  | weight style color                                         |
|       |      |       |          |       |           | Padding                   | fo:padding                |                                                                                                                                                                                                      | 1.39pt                                |                                                            |
|       |      |       |          |       |           | Clipping                  | fo:clip                   | auto, {{XSL clip shape}} rect (<top>, <right>, <bottom>, <left>)                                                                                                                                     | rect(53.01pt, 32pt, 76.99pt, 46.01pt) |                                                            |
|       |      |       |          |       |           | Lum                       | draw:luminance            |                                                                                                                                                                                                      | 0%                                    |                                                            |
|       |      |       |          |       |           | Contrast                  | draw:contrast             | percent                                                                                                                                                                                              | 0%                                    |                                                            |
|       |      |       |          |       |           | Red                       | draw:red                  |                                                                                                                                                                                                      | 0%                                    |                                                            |
|       |      |       |          |       |           | Green                     | draw:green                |                                                                                                                                                                                                      | 0%                                    |                                                            |
|       |      |       |          |       |           | Blue                      | draw:blue                 |                                                                                                                                                                                                      | 0%                                    |                                                            |
|       |      |       |          |       |           | Gamma                     | draw:gamma                |                                                                                                                                                                                                      | 60%                                   |                                                            |
|       |      |       |          |       |           | Invert Color              | draw:color-inversion      | true, false                                                                                                                                                                                          | FALSE                                 |                                                            |
|       |      |       |          |       |           | Opacity                   | draw:image-opacity        |                                                                                                                                                                                                      | 100%                                  |                                                            |
|       |      |       |          |       |           | Color Mode                | draw:color-mode           | greyscale, mono, standard, watermark                                                                                                                                                                 | greyscale                             |                                                            |
|       |      |       |          |       |           | /><style:style/>          |                           |                                                                                                                                                                                                      |                                       |                                                            |




