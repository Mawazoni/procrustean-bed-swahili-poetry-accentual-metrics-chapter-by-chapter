---
title: "Quick Reference Guide: Matrices and Algebraic Expressions of Swahili Classical Meters"
author: Mathieu Roy
book: "The Procrustean Bed: The Fallacy of Accentual Metrics in Swahili Poetry"
pages: 33-43
publisher: DL2A Buluu Publishing, Paris, 2026
isbn: 978-1-291-70670-3
doi_of_this_part: https://doi.org/10.5281/zenodo.25618704
doi_of_the_book: https://doi.org/10.5281/zenodo.21720211
table_of_contents: https://doi.org/10.5281/zenodo.25618708
references: https://doi.org/10.5281/zenodo.25618672
license: CC BY 4.0
---

[← Introduction: The Root Misconception of Exogenous Accentual Metrics](introduction.md) | [Contents](README.md) | [Chapter 1. Epistemological Preliminaries: Datasets and the Exo-African Postulate →](chapter_01.md)

PDF and archived text on Zenodo: https://doi.org/10.5281/zenodo.25618704

Text of pages 33 to 43 of the book. The mark [p. N] shows where printed page N begins. To cite a passage, cite the book with its page: Roy, M. (2026). *The Procrustean Bed: The fallacy of accentual metrics in Swahili poetry. A manifesto for data-driven models for the utenzi, wimbo, and shairi meters*. DL2A Buluu Publishing. https://doi.org/10.5281/zenodo.21720211

[p. 33]

# Quick Reference Guide: Matrices and Algebraic Expressions of Swahili Classical Meters

**Note to the reader:** This guide is placed here as a tool for quick consultation during the reading of the formal and empirical chapters (Chapters 8 through 10) as well as a quick reference for readers seeking an immediate overview of the Swahili classical meters. It is not necessary to master these matrices and algebraic equations to read Chapters 1 through 7.

## QRG.1. The Symbolic Alphabet

$L$**:** Represents a discrete formal line of verse *(mshororo)*.

$L_n$**:** Represents the sequential rank or position of the line within a stanza (*ubeti*).

$n_{\max}$**:** The parameter representing the upper bound of the possible values for $L_n$; its value defines the meter's formal limit.

$H$**:** The number of hemistiches (*vipande*) per line $L$.

$[ N ]$**:** The absolute number of syllables (*mizani*) within a specific segment or hemistich.

$S$**:** The total syllable count (*mizani*) per line $L$. It is defined as the sum of all $[ N]$ segments within the line ($S = [ N_1 ] + [ N_2 ]\ldots + [ N_H ]$).

**> (hierarchical dominance between two forms of one variable):** Placed between two indexed forms of the same metrical variable, this symbol records that the form on its left is the stronger condition and the one tested first. Written **Fˢ > Fᵛ**, it asserts two things at once. Logically, satisfying the left-hand form entails satisfying the right-hand one, while the converse does not hold: the two are nested and not alternative, and a corpus that meets the stronger condition automatically meets the weaker. Procedurally, the order of testing follows the symbol: the left-hand form is confronted with the corpus first, and the right-hand form is examined only where the left-hand one has been contradicted, the contradicting lines being reported. The symbol is therefore not decorative. It prevents a weaker form from [p. 34] being declared as a convenience, since declaring it presupposes a published failure of the stronger.

**a, b, c… (lowercase) - Local rhymes (*vina*):** Whose scope is limited to the individual stanza, and which change from one stanza to the next, binding the lines of a single strophic unit. A matrix is written with the variable unresolved, as *a*: the model states the parameter, and the corpus determines its form.

Inductive modeling of the classical corpus establishes that a local rhyme is attested in two forms, which stand in the hierarchy:

aˢ > aᵛ

**aˢ**, the *syllabic local rhyme*, requires that the lines it binds close on the same full consonant-vowel sequence, onset and vowel alike.

**aᵛ**, the *vocalic local rhyme*, requires the identity of the terminal vowel alone, the syllabic onset being free to vary: closings on *-a*, *-ya* and *-wa* satisfy it, since all three end on the same vowel.

The two are not alternative conventions on the same level. aˢ is the rule of the tradition. aᵛ is a license, taken where the lexicon offers no syllabically rhyming word of the required meaning and measure, and it is by its rarity that it is recognized as one: a form employed in a handful of stanzas out of forty is a derogation from a rule, not a second rule.

Because a local rhyme is renewed at each stanza, the license may be taken in one stanza and not in the next, and the result is therefore reported as a count of stanzas. A corpus is described as employing aˢ in so many stanzas and aᵛ in so many, and the second figure measures the lexical pressure the composer met, stanza by stanza.

Each form is falsifiable on its own terms. A stanza declared aˢ is contradicted by any bound line departing from the full syllable; one declared aᵛ is contradicted by any bound line departing from the vowel. Because the order of testing is fixed by the symbol, a stanza is never declared aᵛ without the failure of aˢ having been established and the contradicting lines named.

**X, Y, Z… (uppercase) - Global rhymes (*vina*):** Acting as macro-structural constants, they anchor specific structural boundaries — the terminal rhyme *bahari*, for instance — across every stanza throughout the entire poem. A matrix is written with the constant unresolved, as X: the model states the parameter, and the corpus determines its form.

Inductive modeling of the classical corpus establishes that a global constant is attested in two forms, which stand in the hierarchy:

Xˢ > Xᵛ

[p. 35]

**Xˢ**, the *syllabic global rhyme*, requires the identity of the full consonant-vowel sequence at the anchored boundary: every anchored line of the poem closes on the same syllable, onset and vowel alike.

**Xᵛ**, the *vocalic global rhyme*, requires the identity of the terminal vowel alone, the syllabic onset being free to vary.

The two are not alternative conventions on the same level. Xˢ is the rule of the tradition. Xᵛ is a license, taken where the lexicon offers no syllabically rhyming word of the required meaning and measure, and it is by its rarity that it is recognized as one.

Because a global constant governs every anchored line of the poem at once, a single license anywhere resolves the constant for the whole work, and the result is therefore reported for the corpus as a whole rather than stanza by stanza.

Each form is falsifiable on its own terms. A corpus declared Xˢ is contradicted by any anchored line departing from the full syllable; one declared Xᵛ is contradicted by any anchored line departing from the vowel. Because the order of testing is fixed by the symbol, a corpus is never declared Xᵛ without the failure of Xˢ having been established and the contradicting lines named.

$\mid$ **(Vertical bar):** The disjunction operator. It indicates a structural alternative or a mutually exclusive choice at a specific metric boundary.

An expression such as $( [ 8,a] + [ 8,b] ) \mid ( [ 8,b] + [ 8,X] )$ signifies that the poetic grammar allows the position to be legally instantiated by either the line $( [ 8,a] + [ 8,b] )$ OR the line $( [ 8,b] + [ 8,X] )$.

$+$**:** The abstract formal marker for the metric caesura separating hemistiches (*vipande*) within a single line.

$//$**:** The abstract formal marker for the external metric boundary, indicating the end of a full line (*mshororo*) and the structural transition to the following line within the stanza.

$\cdot$ **(Central dot):** The formal concatenation operator. It denotes the strict sequential chaining of structural units to generate a higher-level form. Its specific scope is relative to the metrical model being formalized: within the syllabic model, it concatenates independent lines to construct the complete stanza.

[p. 36]

## QRG.2. Utenzi Meter

### QRG.2.1. Standard Matrix and Algebraic Equation for One Stanza (*ubeti*)

To isolate the generative engine of the *utenzi*, we first present its abstract formal model, standardly formatted here according to Western typographical conventions (vertical stacking, left-to-right).

Formal Parameters:

$n_{\max} = 4$, $H = 1$, $N = S = 6~or~8~or~11$

The Matrix:

$L_1$: [ *N*, *a* ] //

$L_2$: [ *N*, *a* ] //

$L_3$: [ *N*, *a* ] //

$L_4$: [ *N*, *X* ] //

The Algebraic Equation:

$$Utenzi = 3( N_a// ) \cdot N_X//$$

($N$ represents the chosen syllabic constant for the poem: 6, 8, or 11 syllables)

[p. 37]

## QRG.3. Wimbo Meter

### QRG.3.1. The Standard Bicolumnar Matrix and Algebraic Equation (Symmetrical and Asymmetrical)

The most common *wimbo* utilizes two hemistiches ($H = 2$), but the poet (*mtunzi*) is free to define the syllabic weight of each side of the caesura. They are numerous variations (*mikondo*), including the canonical 8+8 (*nane kwa nane*), but also strictly asymmetrical grids such as 4+8 (*nne kwa nane*), 8+4 (*nane kwa nne*), 6+4 (*sita kwa nne*), and 8+5 (*nane kwa tano*).

Formal Parameters:

$n_{\max} = 3$, $H = 2$, $S = N + M$ (allowing $N = M$ or $N \neq M$).

The Matrix:

$L_1$: [ *N*, *a* ] + [ *M*, *b* ] //

$L_2$: [ *N*, *a* ] + [ *M*, *b* ] //

$L_3$: [ *N*, *a* ] + [ *M*, *b* ] //

The Standard Algebraic Equation for the Bicolumnar *Wimbo*:

$$Wimbo_{bicolumnar} = 3( N_a + M_b// )$$

Note: Whether the measure is an even 6+6 or a highly uneven 8+5, the algebraic generator remains perfectly constant, locking the rhymes into an immutable spatial grid.

[p. 38]

### QRG.3.2. The Rupture Matrix: Vertical Asymmetry

The absolute sovereignty of the syllable count is demonstrated when the poet actively shifts the parameters of the grid within the same stanza. There is a specific *mkondo* where the first two lines operate on a 2+8 or 4+8 grid, but the final line dramatically expands to a symmetrical 8+8 grid.

Formal Parameters (e.g., the 2+8 or 4+8 shifting to 8+8 model):

$n_{\max} = 3$, $H = 2$, $S = N + 8$ and $N = 2~or~4$

The General Matrix:

$L_1$: [ *N*, *a* ] + [ 8, *b* ] //

$L_2$: [ *N*, *a* ] + [ 8, *b* ] //

$L_3$: [ 8, *a* ] + [ 8, *b* ] //

The Algebraic Equation for the Rupture *Wimbo*:

$$Wimbo_{rupture} = 2( N_a + 8_b// ) \cdot ( 8_a + 8_b// )$$

[p. 39]

### QRG.3.3. The Monocolumnar Matrix (*Wimbo wa Zina Zitoto*)

This variation is composed of a single, undivided 8-syllable block per line ($H = 1$, $S = 8$). In this *mkondo*, the internal caesura vanishes entirely, and the rhyme occurs exclusively at the terminal boundary.

Formal Parameters:

$n_{\max} = 3$, $H = 1$, $S = 8$

The Matrix:

$L_1$: [ 8, *a* ] //

$L_2$: [ 8, *a* ] //

$L_3$: [ 8, *a* ] //

The Algebraic Equation for Zina Zitoto:

$$Wimbo_{monocolumnar} = 3( 8_a// )$$

[p. 40]

### QRG.3.4. The Hyper-Fractionated Matrix

The written matrix grids are broken into three hemistiches (e.g., 6+6+4) and even four hemistiches per line. In this structure, the boundaries are dictated exclusively by the interlocking rhyme chains.

Note: It would be mathematically impossible to map a recurring accentual foot (like a trochee or iamb) across a single line that spasmodically shifts from a 6-syllable block to a 3-syllable block, then to a 4-syllable block, and finally to a 2-syllable block. We give an example of the most fractionated grid.

Formal Parameters for the 4-Hemistich *Wimbo*:

$n_{\max} = 3$, $H = 4$, $S = 6 + 3 + 4 + 2$

The Matrix:

$L_1$: [ 6, *a* ] + [ 3, *b* ] + [ 4, *c* ] + [ 2, *d* ] //

$L_2$: [ 6, *a* ] + [ 3, *b* ] + [ 4, *c* ] + [ 2, *d* ] //

$L_3$: [ 6, *a* ] + [ 3, *b* ] + [ 4, *c* ] + [ 2, *d* ] //

The Algebraic Equation for the Hyper-Fractionated *Wimbo*:

$$Wimbo_{hyper - fractionated} = 3( 6_a + 3_b + 4_c + 2_d// )$$

The *wimbo* grids explicitly demonstrate the division of labor inherent in classical Swahili poetical arts. The composer (*mtunzi*) resolves the formal equation on the page—whether constructing a simple $3( 8_a// )$ or a highly complex hyper-fractionated matrix. Once this formal blueprint is secured, the performer (*mghani*) is granted total melodic freedom (*mahadhi*). The singer may stretch vowels, introduce syncopation, or alter the tempo, precisely because the invariant *vina na mizani* grid guarantees that the verse will not collapse formally.

[p. 41]

## QRG.4. Shairi Meter

### QRG.4.1. 16-Syllable Shairi Meter: Generative Matrix for One Stanza (*ubeti*)

Formal Parameters:

$n_{\max} = 4$, $H = 2$, $S = 16$ (where $S = [ 8] + [ 8]$)

The Matrix:

$L_1$: [ 8, *a* ] + [ 8, *b* ] //

$L_2$: [ 8, *a* ] + [ 8, *b* ] //

$L_3$: [ 8, *a* ] + [ 8, *b* ] //

$L_4$: ( [ 8, *a* ] + [ 8, *b* ] ) |

( [ 8, *b* ] + [ 8, *X* ] ) |

( [ 8, *b* ] + [ 8, *a* ] ) |

( [ 8, *X* ] + [ 8, *Y* ] ) //

The Algebraic Equation for the 16-syllable *shairi* stanza:

$$Shairi_{16 - syllable} = 3( 8_a + 8_b// ) \cdot ( ( 8_a + 8_b ) \mid ( 8_b + 8_X ) \mid ( 8_b + 8_a ) \mid ( 8_X + 8_Y )// )$$

Note: While the four-line stanza operates as a highly prominent configuration—particularly within the printed romanized corpus—it does not constitute an absolute formal limit. The classical Swahili metrical system accommodates incremental architectural expansion, as formalized in the general matrix (see QRG.4.2), which admits *n_{max}* ≥ 4.

The structural alternatives in the final line ($L_4$) correspond to specific rhyme patterns, each explicitly designated by an endogenous Swahili term. The option $( [ 8,a] + [ 8,b] )$ represents *kushuka* (a descending continuation of the stanza's main rhymes); $( [ 8,b] + [ 8,X] )$ corresponds to *kupindua kina kimoja* (the permutation of a single rhyme); $( [ 8,b] + [ 8,a] )$ illustrates *kupindua* (the complete inversion of both rhymes); and finally, $( [ 8,X] + [ 8,Y] )$ designates *kurejelea* (the recurrence, where the final line repeats as a refrain throughout the poem).

[p. 42]

### QRG.4.2. Shairi Meter: General Generative Matrix for One Stanza (*ubeti*)

Formal Parameters:

$n_{\max} \geq 4$, $H = 2$, $S = N + M$ (where $S = [ N] + [ M]$) (allowing either $N = M$ or $N \neq M$)

The Matrix:

$L_1$: [ *N*, *a* ] + [ *M*, *b* ] //

$L_2$: [ *N*, *a* ] + [ *M*, *b* ] //

$L_3$: [ *N*, *a* ] + [ *M*, *b* ] //

[...]

$L_{n_{\max}}$: ( [ *N*, *a* ] + [ *M*, *b* ] ) |

( [ *N*, *b* ] + [ *M*, *X* ] ) |

( [ *N*, *b* ] + [ *M*, *a* ] ) |

( [ *N*, *X* ] + [ *M*, *Y* ] ) //

The General Algebraic Equation for the *shairi* stanza:

$$Shairi_{general} = ( n_{\max} - 1 )( N_a + M_b// ) \cdot ( ( N_a + M_b ) \mid ( N_b + M_X ) \mid ( N_b + M_a ) \mid ( N_X + M_Y )// )$$

[p. 43]

### QRG.4.3. Shairi Meter: The Stanzaic Chaining Matrix (*Mashairi* *ya Vidato*)

In the specific chaining structure known as *Mashairi ya Vidato*, the traditional isolation of the stanza is broken to introduce a structural interlocking. This submeter traces back to the compositions of the Swahili poet Muyaka bin Haji al-Ghassaniy (1776–1840) (Hichens, 1940, pp. 92-93). The rhyme of the second hemistich of lines 1, 2, and 3 in stanza $U_i$ permutes to the first hemistich position in the fourth line of the same stanza. This specific rhyme then functions as the first hemistich rhyme for the lines 1, 2, and 3 of the subsequent stanza $U_{i + 1}$, sequentially chaining the stanzas across the entire poem.

To accurately model this stanzaic chaining, we abandon the static variables ($a,b$) used for independent stanzas and introduce an indexed mathematical sequence of variables $R = ( r_0,r_1,r_2,\ldots,r_k )$. For any stanza of index $i \geq 1$, the stanza inherits the first-hemistich rhyme $r_{i - 1}$ from the preceding stanza (or from an initialization variable $r_0$) and introduces a new second-hemistich rhyme $r_i$.

Formal Parameters:

*n_{max}* = 4, *H* = 2, *S* = 16 (where *S* = [ *8* ] + [ *8* ])

The Matrix for Stanza $U_i$:

$L_1$: [ 8, *r_{i-1}* ] + [ 8, *r_i*] //

$L_2$: [ 8, *r_{i-1}* ] + [ 8, *r_i* ] //

$L_3$: [ 8, *r_{i-1}* ] + [ 8, *r_i* ] //

$L_4$: [ 8, *r_i* ] + [ 8, *X* ] //

The Algebraic Equation for Stanza $U_i$:

$$U_i = 3( 8_{r_{i - 1}} + 8_{r_i}// ) \cdot ( 8_{r_i} + 8_X// )$$

The Algebraic Equation for the Complete Poem $P$:

$$P = \sum_{i = 1}^k[ 3( 8_{r_{i - 1}} + 8_{r_i}// ) \cdot ( 8_{r_i} + 8_X// ) ]$$

To model the complete poem P of *k* stanzas, the equation defines a sequential concatenation over the index *i*. This formalization shows that the classical Swahili grid can function as a highly sophisticated generative algorithm capable of high structural complexity.

---

[← Introduction: The Root Misconception of Exogenous Accentual Metrics](introduction.md) | [Contents](README.md) | [Chapter 1. Epistemological Preliminaries: Datasets and the Exo-African Postulate →](chapter_01.md)
