---
title: "Chapter 8. The Sovereign Grid: The Endogenous Logic of Swahili Syllabic Meter"
author: Mathieu Roy
book: "The Procrustean Bed: The Fallacy of Accentual Metrics in Swahili Poetry"
pages: 251-281
publisher: DL2A Buluu Publishing, Paris, 2026
isbn: 978-1-291-70670-3
doi_of_this_part: https://doi.org/10.5281/zenodo.25618684
doi_of_the_book: https://doi.org/10.5281/zenodo.21720211
table_of_contents: https://doi.org/10.5281/zenodo.25618708
references: https://doi.org/10.5281/zenodo.25618672
license: CC BY 4.0
---

[← Chapter 7. The Cost of Formal and Scientific Methods: Epistemological Rupture and Academic Inertia](chapter_07.md) | [Contents](README.md) | [Sections 9.1 to 9.2.3 →](chapter_09/9.1-9.2.3.md)

PDF and archived text on Zenodo: https://doi.org/10.5281/zenodo.25618684

Text of pages 251 to 281 of the book. The mark [p. N] shows where printed page N begins. To cite a passage, cite the book with its page: Roy, M. (2026). *The Procrustean Bed: The fallacy of accentual metrics in Swahili poetry. A manifesto for data-driven models for the utenzi, wimbo, and shairi meters*. DL2A Buluu Publishing. https://doi.org/10.5281/zenodo.21720211

[p. 251]

# Chapter 8. The Sovereign Grid: The Endogenous Logic of Swahili Syllabic Meter

To model the classical Swahili metrical system accurately, we must set aside the accentual notations imported into its study, which describe a line as a sequence of stressed beats. The classical Swahili poet (*mtunzi*) works within a rigid matrix governed exclusively by the syllable count (*mizani*) and the rhyme (*vina*).

## 8.1. The Epistemological Framework: From Data to Formalization and Tests

The formalization presented in this chapter aims to extract underlying structural regularities from the classical tradition and translate them into a rigorous generative model. Fundamentally inductive and data-driven, this approach operates through abstraction: it synthesizes the structural principles explicitly articulated by the poets and scholars writing in Swahili with the empirical reality observed in the manuscripts. The primary objective is to bring a strict analytical order to experimental verification, thereby significantly increasing the falsifiability of our metrical hypotheses. By defining exact structural boundaries, the model provides precise formal matrices and corresponding algebraic equations through which any classical poem can be analyzed. However, within a data-driven epistemology, independent empirical data remains the absolute judge of the theoretical model. We do not evaluate the validity of the poem based on its adherence to our rules; rather, the formalized rules themselves are tested against new texts, in strict accordance with the specified falsification conditions.

Methodologically, this formalization is deeply inspired by formal language theory and theoretical computer science—specifically the logic of regular expressions. Originally conceptualized to map the precise syllabic constraints (*mizani*) and rhymes (*vina*) of Swahili verse, our logic provides a powerful syntax for defining allowed sequences, permutations, and boundaries within a metric string.

[p. 252]

However, a metrical theory must remain legible and useful to a literary and philological audience. To bridge the gap between formal abstraction and literary analysis, this chapter adopts a dual presentation. First, we provide a spatial, two-dimensional representation of the matrices. These visual grids are specifically designed to map the stanzaic architecture as it appears in romanized printed texts, offering an intuitive typographical layout for the general scholarly public. Beneath these grids, we push the formalization further by extracting the corresponding algebraic equations. This symbolic reduction maximizes the model's concision and predictive power.

This algebraic approach is close to the formal metrics of the French linguist Benoît de Cornulier (1982, 1995). Cornulier's framework suits this endeavor because it defines meter not as a rhythmic flow but by the equality of syllable counts between lines, and by constraints on fixed positions such as the caesura—an apt lens for the isometry of classical Swahili poetry.

It is important to note that the formal matrices and algebraic equations modeling classical Swahili verse were initially developed independently, driven by both the endogenous descriptions of the tradition and early empirical observation, prior to our engagement with Cornulier’s theoretical work. Moreover, to capture the complexity of Swahili poetics, this model goes beyond Cornulier's framework on one point: the formalization of rhyme chains (*vina*) according to their scope, distinguishing local stanzaic variables from global poem-length constants. By distinguishing between local stanzaic variables and global poem-length constants, this augmented model successfully renders the unique generative constraints of the Swahili tradition.

## 8.2. Formal Notation and Symbolic Alphabet of the Metrical Grid

To formalize the Swahili meter, the following symbols are defined; they state the axioms of the written grid in a notation close to that of regular expressions:

**L:** Represents a discrete formal line of verse *(mshororo)*.

**L*n*:** Represents the sequential rank or position of the line within a stanza (*ubeti*).

***n_{ma}*_x:** The parameter representing the upper bound of the possible values for L*n*; its value defines the meter's formal limit.

[p. 253]

***H*:** The number of hemistiches (*vipande*) per line L.

**[ *N* ]:** The absolute number of syllables (*mizani*) within a specific segment or hemistich.

***S:*** The total syllable count (*mizani*) per line L. It is defined as the sum of all [ *N* ] segments within the line (*S* = [ *N1* ] + [ *N2* ] ... + [ *NH* ]).

**> (hierarchical dominance between two forms of one variable):** Placed between two indexed forms of the same metrical variable, this symbol records that the form on its left is the stronger condition and the one tested first. Written **Fˢ > Fᵛ**, it asserts two things at once. Logically, satisfying the left-hand form entails satisfying the right-hand one, while the converse does not hold: the two are nested and not alternative, and a corpus that meets the stronger condition automatically meets the weaker. Procedurally, the order of testing follows the symbol: the left-hand form is confronted with the corpus first, and the right-hand form is examined only where the left-hand one has been contradicted, the contradicting lines being reported. The symbol is therefore not decorative. It prevents a weaker form from being declared as a convenience, since declaring it presupposes a published failure of the stronger.

**a, b, c… (lowercase) - Local rhymes (*vina*):** Whose scope is limited to the individual stanza, and which change from one stanza to the next, binding the lines of a single strophic unit. A matrix is written with the variable unresolved, as *a*: the model states the parameter, and the corpus determines its form.

Inductive modeling of the classical corpus establishes that a local rhyme is attested in two forms, which stand in the hierarchy:

aˢ > aᵛ

**aˢ**, the *syllabic local rhyme*, requires that the lines it binds close on the same full consonant-vowel sequence, onset and vowel alike.

**aᵛ**, the *vocalic local rhyme*, requires the identity of the terminal vowel alone, the syllabic onset being free to vary: closings on *-a*, *-ya* and *-wa* satisfy it, since all three end on the same vowel.

The two are not alternative conventions on the same level. aˢ is the rule of the tradition. aᵛ is a license, taken where the lexicon offers no syllabically rhyming word of the required meaning and measure, and it is by its rarity that it is recognized as one: a form employed in a handful of stanzas out of forty is a derogation from a rule, not a second rule.

Because a local rhyme is renewed at each stanza, the license may be taken in one stanza and not in the next, and the result is therefore reported as a count of stanzas. A corpus is described as employing aˢ [p. 254] in so many stanzas and aᵛ in so many, and the second figure measures the lexical pressure the composer met, stanza by stanza.

Each form is falsifiable on its own terms. A stanza declared aˢ is contradicted by any bound line departing from the full syllable; one declared aᵛ is contradicted by any bound line departing from the vowel. Because the order of testing is fixed by the symbol, a stanza is never declared aᵛ without the failure of aˢ having been established and the contradicting lines named.

**X, Y, Z… (uppercase) - Global rhymes (*vina*):** Acting as macro-structural constants, they anchor specific structural boundaries — the terminal rhyme *bahari*, for instance — across every stanza throughout the entire poem. A matrix is written with the constant unresolved, as X: the model states the parameter, and the corpus determines its form.

Inductive modeling of the classical corpus establishes that a global constant is attested in two forms, which stand in the hierarchy:

Xˢ > Xᵛ

**Xˢ**, the *syllabic global rhyme*, requires the identity of the full consonant-vowel sequence at the anchored boundary: every anchored line of the poem closes on the same syllable, onset and vowel alike.

**Xᵛ**, the *vocalic global rhyme*, requires the identity of the terminal vowel alone, the syllabic onset being free to vary.

The two are not alternative conventions on the same level. Xˢ is the rule of the tradition. Xᵛ is a license, taken where the lexicon offers no syllabically rhyming word of the required meaning and measure, and it is by its rarity that it is recognized as one.

Because a global constant governs every anchored line of the poem at once, a single license anywhere resolves the constant for the whole work, and the result is therefore reported for the corpus as a whole rather than stanza by stanza.

Each form is falsifiable on its own terms. A corpus declared Xˢ is contradicted by any anchored line departing from the full syllable; one declared Xᵛ is contradicted by any anchored line departing from the vowel. Because the order of testing is fixed by the symbol, a corpus is never declared Xᵛ without the failure of Xˢ having been established and the contradicting lines named.

**| (Vertical bar):** The disjunction operator. It indicates a structural alternative or a mutually exclusive choice at a specific metric boundary.

[p. 255]

An expression such as ([8,*a*]+[8,*b*]) ∣ ([8,*b*]+[8,*X*]) signifies that the poetic grammar allows the position to be legally instantiated by either the line ([8,*a*]+[8,*b*]) OR the line ([8,*b*]+[8,*X*]).

**+:** The abstract formal marker for the metric caesura separating hemistiches (*vipande*) within a single line.

**(\*):** The graphic separator utilized in Ajami manuscripts. The drawn markers are identified as *intahā* symbols[^68], which are strategically placed to mark the caesuras (Parkar, 2021). It materializes the caesura between lines (*mishororo*) in *utenzi* and can also delineate the caesura between hemistiches (*vipande*) in other meters. It is essential to emphasize that scribal practice is not standardized; therefore, the notation is enclosed in parentheses to indicate that the physical marker is optional and exhibits significant graphical variation (e.g., spade-shaped symbols, three dots arranged in a triangle, stylized stars, flowers, etc.).

$//$**:** The abstract formal marker for the external metric boundary, indicating the end of a full line (*mshororo*) and the structural transition to the following line within the stanza.

$\cdot$ **(Central dot):** The formal concatenation operator. It denotes the strict sequential chaining of structural units to generate a higher-level form. Its specific scope is relative to the metrical model being formalized: within the syllabic model, it concatenates independent lines to construct the complete stanza.

[p. 256]

## 8.3. The Utenzi Meter

The *utenzi* (or *utendi* in northern dialects) is the engine of narrative and historical epics[^69]. It is designed for maximum density and narrative stamina. Its foundational architecture is a stanza (*ubeti*) composed of four short lines (*mishororo*) devoid of any internal caesura.[^70]

Before detailing the formal architecture of this meter, a brief methodological clarification is required regarding the epistemological flow of this chapter. The formal models presented in the following subsections (such as the matrices and algebraic equations) represent the final results of our empirical investigation of primary sources, not a priori theoretical assumptions. For pedagogical clarity, these abstract results are presented first, immediately followed by the empirical study of the graphic formalizations (the *ajami* manuscripts and romanized editions) that generated them.

The resulting abstract model is systematically presented through two complementary tools:

1. The Generative Matrix: A spatial representation of the stanza's architecture. It is important to acknowledge an inherent typographical bias here: for the sake of legibility within a modern printed book, these matrices are inevitably displayed using a vertical, romanized layout (one *mshororo* per line).

2. The Algebraic Equation: The ultimate symbolic reduction of the matrix. Unlike the matrix, this linear equation is entirely medium-agnostic. It transcends the romanized spatial bias and applies universally to both the vertical layout of Latin print and the continuous horizontal layout of endogenous *ajami* manuscripts.

This specific epistemological structure will govern the analysis of all three classical meters formalized in this chapter (*utenzi*, *wimbo*, and *shairi*). However, because *utenzi* is the first meter introduced, the [p. 257] step-by-step extraction of the abstract models from the raw physical layouts will be demonstrated exhaustively in this section. For the subsequent meters, the exact same inductive logic applies, but the formal results will be presented more directly. The reader is therefore encouraged to closely observe the methodological progression in this section, as it serves as the foundational blueprint for understanding the remainder of the metrical formalization.

### Focus 2: *Utenzi* and the Poetics of “Doing” — Translating the Word U*tenzi* in English

The Swahili noun *utenzi* derives from the verbal root *-tenda* meaning "to do" or "to act". Can we draw a conceptual parallel with the Greek *poiéō* or the Latin *gesta*? The analysis that follows establishes an etymological triangulation which resolves the conceptual scope of the term.

The noun *utenzi* belongs to the Swahili nominal class 11 (the *u-* class), which typically encompasses abstract concepts. In this case, the abstraction is built upon the Bantu verbal root *-tenda.* This semantic logic perfectly mirrors the conceptual foundation of the French term *poésie* (and its English counterpart poetry), which stems from the Ancient Greek verb ποιέω (*poiéō*), meaning "to make," "to manufacture," or "to create." Both the Swahili and the Greek terms thus point to the act of composition and artistic creation (*poïesis*). In the context of our current formal analysis, this specific semantic dimension perfectly echoes the structural sophistication and meticulous metrical crafting required to generate the *utenzi* matrices. It highlights the profound artistry of the poet, mastering the architecture of the verse through high intellectual creation.

However, the term *utenzi* also directly signifies "action" or "high deed." This invites a second, equally valid translation. Rather than viewing the work solely through the lens of Greek *poïesis* (the act of composing), *utenzi* echoes the Western medieval tradition of the *geste*. The term derives from the Latin *gesta*, the neuter plural of the past participle *gestus* (from the verb *gerere*: "to execute," "to accomplish"), literally designating "actions" or "things done" before it evolved to describe the epic narrative that recounts them. This semantic mapping is particularly fruitful for those classical *tenzi* (the plural form) dedicated to the narration of heroic exploits and historical battles—a major application for which the meter is perfectly suited.

The vitality of the *utenzi* rests precisely on this inherent versatility. It is not a fragmented concept, but a dual reality: it simultaneously [p. 258] embodies the *poiéō* (the architectural crafting of the poem) and the *gesta* (the heroic or moral action being executed). Because it bridges both formal poetic sophistication and the narration of consequential actions, the meter cannot be confined strictly to the epic. This dual nature explains why it has historically provided a privileged space for moral, didactic, and religious reflection. From the bedrock of social normativity—of which *Utenzi wa Mwana Kupona* is the paradigm—to philosophical inquiries, historical chronicles, and even contemporary political jousts, this semantic versatility allows the meter to remain the sovereign receptacle of a Swahili discourse capable of embracing all registers of human experience.

It must be emphatically stated that this triangulation with Greek and Latin is employed strictly in a heuristic capacity. There is no genetic, historical, or etymological relationship between the Bantu root *-tend-* and these classical European terms. Rather, this comparative exercise serves solely as a conceptual bridge—a pedagogical tool to illuminate the dual nature of the Swahili *utenzi* through the familiar frameworks of Western literary tradition.

With this epistemological precaution established, this framework provides a highly precise guide for translation. The English rendering of *utenzi* must remain dynamically attuned to which of these two semantic poles a given text activates. When a work leans into the Greek *poiéō*—emphasizing the structural crafting, the art of composition, and the profound intellectual creation of the verse—the most accurate translation is simply 'poem'. Conversely, when the text operates within the realm of the Latin *gesta*—narrating heroic exploits, historical conquests, or consequential actions—the term 'epic' becomes fully justified. Acknowledging this duality frees Swahili poetry from taxonomic rigidities, ensuring that didactic, moral, or philosophical *tenzi* are correctly understood as masterfully crafted poems, rather than being erroneously shoehorned into an epic mold. A paradigmatic illustration of this is the canonical *Utenzi wa Mwana Kupona* (1858). In this renowned text, a mother imparts intimate moral and matrimonial advice to her daughter for a happy life. Translating this didactic work as 'The Epic of Mwana Kupona' is conceptually nonsensical; guided by the logic of *poiéō*, it must be rendered accurately simply as 'The Poem of Mwana Kupona'. [^71]

[p. 259]

### 8.3.1. Utenzi Meter: Generative Matrix for One Stanza (*ubeti*)

To isolate the generative engine of the *utenzi*, we first present its abstract formal model, standardly formatted here according to Western typographical conventions (vertical stacking, left-to-right).

Formal Parameters:

*n_{max}* = 4, *H* = 1, *N*= *S* = 6 or 8 or 11

The Matrix:

L1: [ *N*, *a* ] //

L2: [ *N*, *a* ] //

L3: [ *N*, *a* ] //

L4: [ *N*, *X* ] //

As this is the first time we translate a spatial matrix into a linear algebraic equation in this study, a brief methodological clarification is in order. This symbolic reduction condenses the stanza into a single generative string. The structural transition at the end of a line is marked by the double slash (//). Furthermore, to connect independent macro-structural blocks sequentially within the equation, we employ the central dot (·), which serves as the standard formal language operator for concatenation ("followed by").

Following our typological rules (where '*a*' is the local variable and '*X*' the global constant), the generative equation for the *utenzi* stanza can be elegantly condensed as follows:

$$Utenzi = 3( N_a// ) \cdot N_X//$$

(where N represents the chosen syllabic constant for the poem: 6, 8, or 11 syllables).

### 8.3.2. The Evolution of Graphic Reason: Two Spatial Instantiations

The equation that closes section 8.3.1 is an abstraction, which the page realizes in more than one form: historically in two, horizontal in the *ajami* manuscripts and vertical in romanized print, each altering the spatial apprehension of the poem. The matrices that follow render each of them as it appears on the page. They therefore set aside the abstract boundary markers of the symbolic alphabet, such as + and //, [p. 260] and transcribe the demarcations between metrical units as the sources lay them out: line breaks follow the layout of the source, and adjacent segments are separated by a blank space or a typographical mark such as a comma. For *ajami* manuscripts, the generic character (\*), defined in the symbolic alphabet, stands for the intahā ("end") markers, whose graphic form varies widely and which separate both hemistiches and lines. The aim is to show the stanza as the sources present it, without reducing it to algebraic notation.

#### 1. The Ajami Manuscript Matrix

In the endogenous Arabic-script tradition, the *utenzi* stanza is frequently inscribed horizontally as a continuous ribbon across a single physical line of the page. The poet visually tracks the metric boundaries through graphic markers placed precisely after the rhymes. Graphically, the formal model is instantiated from *right to left* on a single continuous written line:

(\*) [ *X*, 8 ] :L4 (\*) [ *a*, 8] :L3 (\*) [ *a*, 8 ] :L2 (\*) [ *a*, 8 ] :L1

In this specific graphic layout, the generative algebraic equation of the stanza is mapped onto a strictly horizontal axis. Here, the four formal poetic lines (*mishororo*, represented by $L_1$ through $L_4$) are concatenated sequentially from right to left within a single physical graphic line (*mstari*). The abstract structural boundaries of the formal model are physically materialized on the page by the *intahā* markers (\*). This demonstrates how a complete four-line metric architecture is visually compressed into a continuous, unbroken ribbon of text, entirely bypassing the need for modern typographical line breaks.

To empirically verify this continuous horizontal instantiation of the formal model in *ajami* script, the reader is invited to consult the digitized 1858 manuscript of *Utenzi wa Mwana Kupona* (MS 34882). As institutions like the School of Oriental and African Studies (SOAS) gradually open their historical archives to online public access, scholars can directly observe the unbroken right-to-left deployment of the four 8-syllable lines (*mishororo*) across a single physical graphic line (*mstari*). The manuscript is currently hosted by the SOAS Digital Collections and is available for online consultation.[^72]

[p. 261]

#### 2. The Romanized Print Matrix

The late Sheikh Ahmed Nabhany describes two layouts for the romanized *utenzi* (Nabhany, 2006, p. [5]). It must be explicitly stated that the endogenous terminology used to describe these layouts is strictly Nabhany’s own. In his theoretical framework, he defines Style A (*mtindo A*) as a layout structured around two poetic lines—which he specifically designates as *mishororo*—that map directly onto two physical graphic lines. Conversely, he defines Style B (*mtindo B*) as a layout structured around four poetic lines—which he also designates as *mishororo*—that map onto four individual graphic lines.

At this juncture, a conscious methodological decision must be stated. As demonstrated, our generative matrix formally models the *utenzi* stanza as a strict architecture of four *mishororo*. This invariant foundation successfully unifies the *ajami* layout (four *mishororo* concatenated across a single graphic line) with the romanized Style B (four *mishororo* distributed across four graphic lines).

To explicitly illustrate the spatial malleability and structural polymorphism of this model, we can map the base algebraic equation onto these two distinct graphic instantiations using a standard realization of eight syllables ($N = 8$):

The Symbolic Algebraic Equation

$$Utenzi= 3( Na\ // )\cdotNX\ //$$

The *Ajami* Instantiation (Read Right-to-Left on a single line)

(\*) [ X, 8 ] :L4 (\*) [ a, 8 ] :L3 (\*) [ a, 8 ] :L2 (\*) [ a, 8 ] :L1

The Romanized Style B Instantiation (Read Left-to-Right, Top-to-Bottom)

L1: [ 8, a ]

L2: [ 8, a ]

L3: [ 8, a ]

L4: [ 8, X ]

Through these three equivalent representations, the polymorphism of the matrix becomes evident: a single abstract generative formula securely governs two radically different typographic realities without altering the underlying metrical architecture.

Consequently, the two-line layout of Style A is deliberately excluded from our primary formalization. This exclusion is an assumed operational choice, justified by two factors. First, the four-line layout [p. 262] represents the dominant typographic standard in the vast majority of transcribed romanized texts. Second, and most importantly, the empirical testing for the *utenzi* meter conducted in Chapter 9 relies exclusively on the recorded reading of an L1 Swahili speaker (Fatuma Shaaban) from standard romanized materials. Because her test materials are formatted in this exact four-line disposition, aligning the formal model with the four-line *mshororo* structure is a methodological necessity.

##### 2.a. Style A (*mtindo* A) — *Utenzi* with two lines *(mishororo)*

(Excluded from the formal model, but represented here for historical exhaustivity)

L1: [ 8, a ] , [ 8, a ]

L2: [ 8, a ] , [ 8, X ]

Shariff provides an example from a classical poem following Style A, albeit with a different syllable count (Shariff, 1988, p. 52):

L1: [ 6, a ] , [ 6, a ]

L2: [ 6, a ] , [ 6, X ]

##### 2.b. Style B (*mtindo* B) — *Utenzi* with four lines *(mishororo)*

L1: [ 8, a ]

L2: [ 8, a ]

L3: [ 8, a ]

L4: [ 8, X ]

Abedi provides some examples following Style B, albeit with a different syllable count. He also acknowledges *S*=8. (Abedi, 1954, p. 30-32):

L1: [ 6, a ]

L2: [ 6, a ]

L3: [ 6, a ]

L4: [ 6, X ]

[p. 263]

L1: [ 11, a ]

L2: [ 11, a ]

L3: [11, a ]

L4: [11, X ]

### 8.3.3. Methodological Note on the Data-Driven Model

It is essential to remember that this formal model of the *utenzi* is strictly data-driven, built upon an inductive methodology that requires a constant back-and-forth between abstract formalization and empirical reality. The generative matrix does not pre-exist the tradition; rather, it is directly derived both from the physical manuscripts and from the normative descriptions supplied by the poets themselves. Moving forward in this study, this abstract model will be consistently presented using the aforementioned romanized typographical conventions—specifically adhering to Style B—to maintain direct consistency with the physical format of the printed materials utilized in our empirical analysis. It is essential to remember that this formal model of the utenzi is strictly data-driven, built upon an inductive methodology that requires a constant back-and-forth between abstract formalization and empirical reality. The generative matrix does not pre-exist the tradition; rather, it is directly derived both from the physical manuscripts and from the normative descriptions supplied by the poets themselves. Moving forward in this study, this abstract model will be consistently presented using the aforementioned romanized typographical conventions—specifically adhering to Style B—to maintain direct consistency with the physical format of the printed materials utilized in our empirical analysis. Within this equation, N is a variable whose value is fixed for each poem. Abedi defines the *utenzi* as a line of fewer than twelve *mizani* (syllable measures) and documents three configurations, six, eight and eleven; these are the values retained here, and they generate the parameter N ∈ {6, 8, 11}. The parameter is therefore not read off the corpus tested in this study but taken from the endogenous definition, and the corpus is what tests it. Should attested poems fall outside this set, the matrix would have to be revised accordingly, as the inductive and iterative method of this study requires.

[p. 264]

Moreover, this methodological principle extends beyond the utenzi and applies to all the meters formalized in this study. It is important to clarify that this formalization is never merely an ad hoc summary extracted from the specific datasets being tested. By actively integrating the general descriptions and structural rules articulated by the poets and scholars writing in Swahili, the matrices function as robust endogenous models. It is precisely this deductive final step—formalizing the rules stated by the tradition and subsequently applying them to the physical corpus—that gives the model its true evidential weight and protects the verification process from circularity.The parameter is therefore not read off our corpus but taken from the endogenous definition, and the corpus is what tests it.

Moreover, this methodological principle extends beyond the *utenzi* and applies to all the meters formalized in this study. It is important to clarify that this formalization is never merely an ad hoc summary extracted from the specific datasets being tested. By actively integrating the general descriptions and structural rules articulated by the poets and scholars writing in Swahili, the matrices function as robust endogenous models. It is precisely this deductive final step—formalizing the rules stated by the tradition and subsequently applying them to the physical corpus—that gives the model its true evidential weight and protects the verification process from circularity.

## 8.4. The *Wimbo* Meter

Although the noun *wimbo* literally means "song" (deriving from the verbal root *-imba*, "to sing"), this etymology should not imply that it is the only poetic genre intended for vocal performance. Just like the *utenzi* and *shairi* meters, the *wimbo* is inherently written to be sung. Because of the varied melodic executions of these sung performances, the *wimbo* is frequently and erroneously cited by accentual theorists as a domain of "free rhythm."

In reality, it is distinguished from other meters not by its musicality, but by the rigor of its metrical grid. By adhering strictly to the endogenous taxonomy provided by Ibrahim Noor Shariff in *Tungo Zetu* (1988, pp. 45–49), we uncover a highly complex, arithmetically unyielding syllabic architecture. The *wimbo* stanza is formally constrained by a strict limit of exactly three lines ($n_{\max} = 3$); yet, within this inflexible boundary, the poet wields absolute architectural freedom.

[p. 265]

### 8.4.1. The Standard Bicolumnar Matrix and Algebraic Equation (Symmetrical and Asymmetrical)

The most common *wimbo* utilizes two hemistiches ($H = 2$), but the poet (*mtunzi*) is free to define the syllabic weight of each side of the caesura. Shariff documents numerous variations (*mikondo*), including the canonical 8+8 (*nane kwa nane*), but also strictly asymmetrical grids such as 4+8 (*nne kwa nane*), 8+4 (*nane kwa nne*), 6+4 (*sita kwa nne*), and 8+5 (*nane kwa tano*).

Formal Parameters:

$n_{\max} = 3$, $H = 2$, $S = N + M$ (allowing $N = M$ or $N \neq M$).

The Matrix:

$L_1:[ N,a] + [ M,b]$ //

$L_2:[ N,a] + [ M,b]$ //

$L_3:[ N,a] + [ M,b]$ //

The General Algebraic Equation for the Bicolumnar *Wimbo*:

$$Wimbo_{bicolumnar} = 3( Na + Mb~// )$$

Note: Whether the measure is an even $6 + 6$ or a highly uneven $8 + 5$, the algebraic generator remains perfectly constant, locking the rhymes into an immutable spatial grid.

### 8.4.2. The Rupture Matrix: Vertical Asymmetry

The absolute sovereignty of the syllable count is demonstrated when the poet actively shifts the parameters of the grid *within* the same stanza. Shariff highlights a specific *mkondo* where the first two lines operate on a 2+8 or 4+8 grid, but the final line dramatically expands to a symmetrical 8+8 grid. A metric governed by a rhythmic "beat" would collapse under this sudden structural expansion; the Swahili syllabic grid simply absorbs it as a calculated algebraic shift.

[p. 266]

Formal Parameters (e.g. the 2+8 or 4+8 shifting to 8+8 model):

$n_{\max} = 3$, $H = 2$, $S = N + 8$ and N = 2 or 4

The Matrix:

$L_1:[ N,a] + [ 8,b]$ //

$L_2:[ N,a] + [ 8,b]$ //

$L_3:[ 8,a] + [ 8,b]$ //

The Algebraic Equation for the Rupture *Wimbo*:

$$Wimbo_{rupture} = 2( Na + 8b~// ) \cdot ( 8a + 8b~// )$$

### 8.4.3. The Monocolumnar Matrix (*Wimbo wa Zina Zitoto*)

Shariff documents a rare but crucial variation composed of a single, undivided 8-syllable block per line ($H = 1$, $S = 8$). In this *mkondo*, the internal caesura vanishes entirely, and the rhyme occurs exclusively at the terminal boundary. Shariff notes that the final line of this specific variation is often permuted to become the first line of the subsequent stanza.

Formal Parameters:

$n_{\max} = 3$, $H = 1$, $S = 8$

The Matrix:

$L_1:[ 8,a]$ //

$L_2:[ 8,a]$ //

$L_3:[ 8,a]$ //

The Algebraic Equation for *Zina Zitoto*:

$$Wimbo_{monocolumnar} = 3( 8a~// )$$

### 8.4.4. The Hyper-Fractionated Matrix

The architectural complexity of the matrix is most evident in the hyper-fractionated *wimbo*. Shariff documents grids broken into three hemistiches (e.g., 6+6+4) and even four hemistiches per line. For instance, he provides a remarkable example of a four-hemistich *wimbo* generated by a highly asymmetrical 6+3+4+2 grid (*sita kwa tatu kwa nne kwa mbili*). In such structures, the internal boundaries [p. 267] of the matrix are dictated exclusively by the interlocking rhyme chains, creating a single poetic line that dynamically shifts from a six-syllable block to a three-syllable block, then to a four-syllable block, and finally to a two-syllable unit.

Formal Parameters for the 4-Hemistich *Wimbo*:

$n_{\max} = 3$, $H = 4$, $S = 6 + 3 + 4 + 2$

The Matrix:

$L_1:[ 6,a] + [ 3,b] + [ 4,c] + [ 2,d]$ //

$L_2:[ 6,a] + [ 3,b] + [ 4,c] + [ 2,d]$ //

$L_3:[ 6,a] + [ 3,b] + [ 4,c] + [ 2,d]$ //

The Algebraic Equation for the Hyper-Fractionated *Wimbo*:

$$Wimbo_{fractionated} = 3( 6a + 3b + 4c + 2d~// )$$

The *wimbo* grid explicitly demonstrates the division of labor inherent in classical Swahili oral arts. The composer (*mtunzi*) resolves the formal equation on the page—whether calculating a simple 3(8a //) or a highly complex fractionated matrix. Once this formal blueprint is secured, the performer (*mghani*) is granted total melodic freedom (*mahadhi*). The singer may stretch vowels, introduce syncopation, or alter the tempo, precisely because the invariant *vina na mizani* grid guarantees that the verse will not collapse formally.

## 8.5. The Shairi Meter: From the 16-Syllable Standard to the General Formal Grid

The *shairi* meter is the architectural pinnacle of classical Swahili poetics, requiring absolute mastery over a complex internal balance. Due to a distinct corpus bias—driven by the wide dissemination of printed literature in the twentieth century—the *shairi* meter is frequently reduced to its most popularized prototype: the tarbia[^73] (four lines, i.e., *n_{max}* = 4). While this specific form does not encompass the full structural diversity of the meter, it serves as the dominant [p. 268] matrix in published texts. Within this prototype, every single line *(mshororo)* is strictly composed of 16 syllables, obligatorily divided by a rhyme-generated caesura into two perfectly symmetrical 8-syllable hemistiches (*vipande).*

### 8.5.1. 16-Syllable Shairi Meter: Generative Matrix and Algebraic Equation for One Stanza (*ubeti*)

Formal Parameters:

*n_{max}* = 4, *H* = 2, *S* = 16 (where *S* = [ *8* ] + [ *8* ])

The Matrix:

L1: [ 8, *a* ] + [ 8, *b* ] //

L2: [ 8, *a* ] + [ 8, *b* ] //

L3: [ 8, *a* ] + [ 8, *b* ] //

L4: ( [ 8, *a*] + [ 8, *b*] ) |

( [ 8, *b*] + [ 8, *X*] ) |

( [ 8, *b*] + [ 8, *a*] ) |

( [ 8, *X*] + [ 8, *Y*] ) //

The Algebraic Equation for the 16-syllable *shairi* stanza:

$$Shairi_{16 - syllable} = 3( 8_a + 8_b// ) \cdot ( ( 8_a + 8_b ) \mid ( 8_b + 8_X ) \mid ( 8_b + 8_a ) \mid ( 8_X + 8_Y )// )$$

Note: The structural alternatives in the final line (*L₄*) correspond to specific rhyme patterns, each explicitly designated by an endogenous Swahili term. The option ([8,*a*]+[8,*b*]) represents *kushuka* (a descending continuation of the stanza's main rhymes); ([8,*b*]+[8,*X*]) corresponds to *kupindua kina kimoja* (the permutation of a single rhyme); ([8,*b*]+[8,*a*]) illustrates *kupindua* (the complete inversion of both rhymes); and finally, ([8,*X*]+[8,*Y*]) designates *kurejelea* (the recurrence, where the final line repeats as a refrain throughout the poem).

[p. 269]

### 8.5.2. Shairi Meter: General Generative Matrix for One Stanza (*ubeti*)

Drawing on Shariff’s (1988, pp. 49–51) work, we now propose a more general matrix for the *shairi* meter, one that can model forms with asymmetrical hemistiches, stanzas exceeding four lines *(mishororo)*, and other structural variations.

Formal Parameters:

*n_{max}* $\geq$ 4, *H* = 2, *S* = *N*+*M* (where *S* = [ *N* ] + [ *M* ]) (allowing either *N*=*M* or *N*≠*M*)

The Matrix:

L1: [ *N*, *a* ] + [ *M*, *b* ] //

L2: [ *N*, *a* ] + [ *M*, *b* ] //

L3: [ *N*, *a* ] + [ *M*, *b* ] //

[...]

L*n_{max}*: ( [ *N*, *a*] + [ *M*, *b*] ) | ( [ *N*, *b*] + [ *M*, *X*] ) | ( [ *N*, *b*] + [ *M*, *a*] ) | ( [ *N*, *X*] + [ *M*, *Y*] ) //

The General Algebraic Equation for the *shairi* stanza:

$$Shairi_{general} = ( n_{\max} - 1 )( N_a + M_b// ) \cdot ( ( N_a + M_b ) \mid ( N_b + M_X ) \mid ( N_b + M_a ) \mid ( N_X + M_Y )// )$$

Note: The upper bound of $n_{\max}$ is left formally open ($n_{\max} \geq 4$) to accurately reflect the structural flexibility explicitly codified in Swahili metrical theory. As Ibrahim Noor Shariff notes, while *shairi* stanzas of four lines are among the most well-known and frequently composed (*zenye kujulikana sana na kutungiwa sana*), a stanza consists of four lines "or more" (*mine au zaidi ya mine*) (Shariff, 1988, p. 49). He further specifies that the composer retains the sovereign freedom to expand the stanza incrementally to "five or six and so on" (*mitano au sita na kadhalika*) (Shariff, 1988, p. 50). This open parameter therefore records a generative capacity governed by the rules of the craft itself, rather than a theoretical license taken by the model. The formulation reflects a practical, incremental architectural expansion rather than a theoretical infinity. Like the syllabic variables $N$ and $M$, the precise value of $n_{\max}$ is deterministically resolved by the empirical text in each case study.

[p. 270]

### 8.5.3. The Evolution of Graphic Reason: Two Spatial Instantiations

#### 1. The Ajami Manuscript Matrix

In this section, we focus exclusively on the 16-syllable *shairi* with octosyllabic hemistiches. For this example, the rhyme scheme is also fixed, as the primary objective is to demonstrate the *ajami* spatial layout.

To verify the structural correspondence between the abstract formal model and its primary instantiations, the reader is invited to examine the poem *Kiswahili* by Mahmoud Ahmad Abdulkadir. By comparing the *ajami* manuscript (Abdulkadir & Frankl, 2013, pp. 11–13) with the romanized text provided in the same article (Abdulkadir & Frankl, 2013, pp. 5–8)—both of which display a clear bicolumnar spatialization of the 16-syllable line—one can observe two distinct spatial transpositions of the same underlying formal logic. In both scripts, the structural integrity of the caesura is maintained through a deliberate central blank space, demonstrating that a spatial reality echoes the metric division. The 16-syllable line unfolds horizontally. The caesura [+], in the specific composition under examination, is a physical spatial reality on the page—a deliberate blank space that separates the right and left hemistiches into a bicolumnar layout, without the need for a drawn graphic marker. The poet (*mtunzi*) mentally and visually weighs the balance of the line across this central void.

Graphically, the formal model is instantiated from right to left, with defined parameters (*n_{max}* = 4, *H* = 2, *S* = *16,* *N*=*M*=8):

[ b, 8 ] [ a, 8 ] :L1

[ b, 8 ] [ a, 8 ] :L2

[ b, 8 ] [ a, 8 ] :L3

[ X, 8 ] [ b, 8 ] :L4

Alternatively, the caesura [+] can be graphically rendered on the page. As Annachiara Raia (2020, p. 122) observes in some short devotional *shairi* poems she analyzes, each eight-syllable hemistich (*kipande*) is separated by three dots arranged in a triangle, marking the caesura between the hemistiches (*vipande*). Consequently, to accurately describe this specific *ajami* script, one should use our formal symbol (\*) [p. 271] between the hemistiches instead of a simple blank space:

[ b, 8 ] (\*) [ a, 8 ] :L1

[ b, 8 ] (\*) [ a, 8 ] :L2

[ b, 8 ] (\*) [ a, 8 ] :L3

[ X, 8 ] (\*) [ b, 8 ] :L4

However, the abstract model using the [+] symbol remains valid to represent the caesura, regardless of its graphic form.

#### 2. The Romanized Print Matrix

##### 2.a. The Canonical 16-Syllable Shairi

Defined Formal Parameters:

*n_{max}* = 4, *H* = 2, *S* = 16, *N*=*M*=8

Note : Four lines, symmetrical octosyllabic hemistiches

Romanized typography translates this foundational equilibrium by structuring the hemistiches into a bicolumnar layout, or by replacing the spatial caesura with a comma, or, worse, by breaking the 16-syllable line into two separate, vertically stacked 8-syllable lines mimicking the romanized *utenzi* layout[^74].

This vertical stacking visually dismantles the original architectural intent of the classical poet. To preserve the structural integrity of the composition, one poetic verse (*mshororo*) must correspond exactly to one continuous graphic line (*mstari*). Consequently, the visual presentation of our abstract formal model deliberately adopts an unbroken, left-to-right romanized layout. The primary justification for this choice, however, is methodological: this unbroken format faithfully reflects the dominant editorial convention of modern romanized editions. Since the subsequent instantiations and empirical tests are strictly conducted on these printed versions, standardizing our visual presentation to match this established corpus ensures a consistent analytical framework.

[p. 272]

When instantiated through this chosen unbroken layout, the four-line model reveals a clear internal dynamic. While the first three lines remain metrically homogeneous, structural variations emerge specifically in the fourth and final line, dictated by the different trajectories of the interlocking rhyme chains. To map this architectural flexibility, the following outlines the various topologies of these rhyming patterns, illustrating the primary spatial layouts found in published works.

###### 2.a.a. Kupindua kina kimoja — permutation of a single rhyme (b only)

The two layouts differ solely in the graphic materialization of the caesura, which is either explicitly marked by a comma or rendered spatially through a central blank space (Abdulkadir & Frankl, 2013, pp. 5-8; Shariff, 1988, p. 49).

L1: [ 8, a ] , [ 8, b ]

L2: [ 8, a ] , [ 8, b ]

L3: [ 8, a ] , [ 8, b ]

L4: [ 8, b ] , [ 8, X ]

Or

L1: [ 8, a ] [ 8, b ]

L2: [ 8, a ] [ 8, b ]

L3: [ 8, a ] [ 8, b ]

L4: [ 8, b ] [ 8, X ]

###### 2.a.b. Kupindua — permutation (rhyme a and b)

Nabhany (2006, p. [4]) and Shariff (1988, p. 49) describe the possible permutation (*kupindulia*) of rhymes *a* and *b* in line 4, without specifying whether this operates as a global or a local rhyme scheme:

L1: [ 8, a ] [ 8, b ]

L2: [ 8, a ] [ 8, b ]

L3: [ 8, a ] [ 8, b ]

L4: [ 8, b ] [ 8, a ]

[p. 273]

###### 2.a.c. Kushuka — Descending: the rhyme chains a and b continue without permutation in the final line 

Shariff (1988, p. 49)

L1: [ 8, a ] [ 8, b ]

L2: [ 8, a ] [ 8, b ]

L3: [ 8, a ] [ 8, b ]

L4: [ 8, a ] [ 8, b ]

###### 2.a.d. Kurejelea — Recurrence: the final line repeats throughout the poem 

Shariff (1988, p. 50)

L1: [ 8, a ] [ 8, b ]

L2: [ 8, a ] [ 8, b ]

L3: [ 8, a ] [ 8, b ]

L4: [ 8, X ] [ 8, Y ]

A hapax can be found in Shaaban Robert's *Sanaa ya Ushairi* (Robert, 1972, pp. 43-44), in the poem *Bakia nyimbo*:

L1: [ 8, a ] , [ 8, Y ]

L2: [ 8, a ] , [ 8, Y ]

L3: [ 8, a ] , [ 8, Y ]

L4: [ 8, X ] , [ 8, Y ]

A variant of this scheme appears in *Swali langu ni ujane* (Robert, 1972, pp. 44-47):

L1: [ 8, a ] , [ 8, Y ]

L2: [ 8, a ] , [ 8, Y ]

L3: [ 8, a ] , [ 8, Y ]

L4: [ 8, X ] , [ 8, Z ]

Our abstract model integrates all these configurations, with the exception of Shaaban Robert's two latter schemes, which remain exceedingly rare[^75].

[p. 274]

##### 2.b. Other traditional sub-meters *(mikondo)*

The following section is deeply indebted to Shariff’s seminal *Tungo Zetu*; even more than the preceding section, it is almost a translation, though here recast through the lens of formal modeling.

Here Shariff (1988, pp. 50–51) makes the variation of the parameters explicit: four-line stanzas may be built from symmetrical hexasyllabic hemistiches, or from asymmetrical patterns such as 4+8 or 6+8 syllables. He further notes that the number of lines is not fixed at four; it may be extended to five, six, or more, depending on the poet’s will and skill. This is precisely where his critique of Kaluta Amri Abedi’s *Sheria za Kutunga Mashairi* becomes visible: the standard 16-syllable models are not immutable laws, but flexible structures whose parameters may vary. Shariff writes:

Up to this point, we have given examples of poems with stanzas of only four lines; however, the poet, if he so wishes, may increase the number of lines in each stanza, making them five or six, and so on. I hope that these few examples of song and poem meters are enough to awaken the student to the fact that there are many patterns of syllabic measure *[mizani]* within these meters. (Shariff, 1988, p. 51)[^76]

At no point is there any reference to a beat or an accentual foot; instead, it becomes clear that we are dealing with a syllabic matrix of considerable expressive force. These variations justify our use of independent variables *N* and *M* to represent the number of syllables per hemistich, and of a maximum line count, *n_{max}* $\geq$4, in the general abstract model.

[p. 275]

### 8.5.4. Transcending the *Shairi* Matrix: The 19th-Century Origins of *Mashairi ya Vidato*

This specific sub-meter, the *Mashairi ya Vidato*, stands as a definitive demonstration of the generative expansion of the Swahili syllabic grid.

During our initial doctoral research—which involved the complete digitization of Mathias E. Mnyampala's personal archives in Dodoma, in collaboration with his son Charles M. Mnyampala—the exact historical genesis of this form was still under investigation. To provide precise philological clarification on this matter, a specific extract of these unpublished archives, dedicated solely to the *Mashairi ya Vidato*, is now publicly referenced[^77]. In our dissertation, relying on the prevailing biographical narratives and available family archives at the time, we explored the *Mashairi ya Vidato* form in depth (Roy, 2013b, pp. 370–379, including a structural formalization diagram on page 376). We noted then: "in the case of the *vidato* style, Mnyampala will be one of the initiators if not the main initiator, we do not know" (Roy, 2013b, p. 373). At the time, this assessment was shaped by the unpublished nature of the *Mashairi ya Vidato* folder and the assertion by Mnyampala’s heir that the form was his father's innovation. Compounded by what was, in retrospect, a still-developing understanding of Swahili literary history, we had naturally concluded that the style was a 20th-century invention. This hypothesis, however, would ultimately prove to be mistaken.

According to his son, Charles M. Mnyampala, the poet Mathias E. Mnyampala was the primary initiator of this intricate sub-meter, a historical detail documented in his foreword of the posthumous publication *Maisha ni kugharimia* (Mnyampala, 2013a, pp. xi-xxvi). Furthermore, in Mnyampala's own unpublished archives, a marginal note on the poem *Jarida la Kiswahili*[^78] explicitly defines the *Mashairi ya Vidato* as a "*tungo mpya*". Due to the semantic ambiguity of this phrase—which can mean either a "new metrical form" or simply a "new composition"—it was logically presumed that Mnyampala was its creator.

[p. 276]

However, the structural architecture of this meter actually dates back to the 19th century. We owe a debt of gratitude to the research of Anna N. Kyamba (2022) and Professor Madumulla, whose insights prompted a re-examination of the classical sources. As Kyamba points out, following a personal communication with Madumulla, the *Mashairi ya Vidato* form significantly predates Mnyampala's era. Following the integration of Kyamba's information, our own comprehensive verification of the *Diwani ya Muyaka bin Haji al-Ghassaniy* (Hichens, 1940) confirms that this metric form was actively utilized in the 19th century. The *Mashairi ya Vidato* structure is perfectly executed in the poem *Uwongo* "lie", authored by the classical poet Muyaka bin Haji and located on page 92 of his *Diwani.*

The analysis presented by Kyamba provides a valuable corrective by establishing the 19th-century precedence of the *Mashairi ya Vidato* form. Yet, paradoxically for a specialist in intertextual theory, her study contains significant methodological and philological anomalies that require clarification. While she accurately cites the poem *Uwongo* (which she transcribes as *Umwongo*) on page 92 of the *Diwani ya Muyaka* (Hichens, 1940, pp. 92-93), she erroneously claims that another *vidato* poem titled *Uaminifu* ("honesty") appears on page 1 of the same *Diwani*. In reality, the page 1 of *Diwani ya Muyaka* features the 20th-century prefatory homage by Mwalimu Sikujua bin Abdallah al-Bataway. *Uaminifu* is, in fact, an unpublished *Mashairi ya Vidato* poem authored by Mathias E. Mnyampala himself, explicitly documented in his primary archival extracts and dated July 18, 1966, on the original manuscript sheet.[^79] By confusing Mnyampala's unpublished work with the 20th-century introductory pages of Muyaka's *Diwani*, she misattributes the poem's authorship[^80].

[p. 277]

To fully understand the manuscript's timeline and properly attribute the paternity of this form, one must examine the philological history of the text. Muyaka's poems, which had long been transmitted orally, were collected and written down in the first half of the 20th century by a working group that included the poet and teacher Mwalimu Sikujua bin Abdallah al-Bataway from Mombasa, along with Sheikh Mbarak Ali Hinawy and William Hichens (Noronha, 2009). These poems were then edited and published by Hichens. Mwalimu Sikujua himself authored the introductory praises featured on the very first page of the manuscript. As a 20th-century scholar and poet, Sikujua deliberately composed this prefatory untitled poem[^81] using the exact *Mashairi ya Vidato* metrical grid.

From a literary criticism standpoint, this is a profound piece of evidence: Sikujua utilized this highly complex, architecturally demanding structure to render a stylistic homage to Muyaka. It highlights that the *Vidato* sub-meter was recognized by 20th-century Swahili intellectuals as an elevated, masterful form, ideal for a tribute to a great master. Therefore, historical and philological evidence designates Muyaka bin Haji as the true father of the *Mashairi ya Vidato*.

Ultimately, while the generative genesis of this complex metrical grid firmly belongs to the 19th-century Mombasa poet Muyaka bin Haji, Mathias E. Mnyampala brilliantly mastered its execution. Metrically, Mnyampala's unpublished poem *Uaminifu* ("honesty") replicates the precise *Mashairi ya Vidato* structure of Muyaka's previously cited *Uwongo* ("lie"). Beyond this formal continuity, the two compositions are also bound by a striking thematic antithesis, establishing a clear semantic opposition between moral integrity and deceit. Across an interval of more than a century, Mnyampala appears to be directly responding to Muyaka.[^82].

[p. 278]

Having established the historical and thematic dialogue between these poets, we can now turn to the structural formalization of this intricate sub-meter. It is important to emphasize that this generative expansion does not invalidate or modify the general classical matrix established above. Rather, the *Mashairi ya Vidato* operates as a highly complex internal expansion of the standard *shairi* structure, remaining strictly faithful to the endogenous *vina na mizani* framework. If we were to isolate a single *Mashairi ya Vidato* stanza and strip away its macro-structural context, it would perfectly mirror the classical *Kupindua kina kimoja* model described above, operating securely within standard parameters.

However, the innovation lies in "transcending" the traditional isolation of the stanza by introducing a structural interlocking. In this structure, the rhyme of the second hemistich of lines 1, 2, and 3 in stanza $U_i$ permutes to the first hemistich position in the fourth line of the same stanza. This specific rhyme then functions as the first hemistich rhyme for the lines 1, 2, and 3 of the subsequent stanza $U_{i + 1}$. The stanzas are thus structurally chained together in sequential pairs across the entire poem through a cascading permutation of the rhyme chains.

#### 1. Shairi Meter: The Stanzaic Chaining Matrix and Its Algebraic Equation

To accurately model this stanzaic chaining, we must abandon the static variables ($a$, $b$) used for classical, independent stanzas and introduce an indexed mathematical sequence of variables  
$R = ( r_0,r_1,r_2,\ldots,r_k )$. For any stanza of index $i \geq 1$, the stanza inherits the first-hemistich rhyme $r_{i - 1}$ from the rhyme migration of the preceding stanza (or from an initialization variable $r_0$ for the initial stanza) and introduces a new second-hemistich rhyme $r_i$.

Formal Parameters:

nmax = 4, H = 2, S = 16 (where S = [ 8 ] + [ 8 ])

The Matrix for Stanza $U_i$:

$L_1:[ 8,r_{i - 1} ] + [ 8,r_i ]$ //

$L_2:[ 8,r_{i - 1} ] + [ 8,r_i ]$ //

$L_3:[ 8,r_{i - 1} ] + [ 8,r_i ]$ //

$L_4:[ 8,r_i ] + [ 8,X]$ //

[p. 279]

The Algebraic Equation for Stanza $U_i$:

$$U_i = 3( 8r_{i - 1} + 8r_i~// ) \cdot ( 8r_i + 8X~// )$$

To model the complete poem $P$ of $k$ stanzas, the equation defines a sequential concatenation over the index $i$. This formalization shows that the classical Swahili grid can function as a highly sophisticated generative algorithm capable of high structural complexity.

$$P = \sum_{i = 1}^k[ 3( 8r_{i - 1} + 8r_i~// ) \cdot ( 8r_i + 8X~// ) ]$$

#### 2. On the Etymology and Structural Logic of the Mashairi ya Vidato

The nomenclature of the *Mashairi ya Vidato* requires careful philological distinction. While the term *kidato* is often associated in modern Swahili with the secondary meaning of a "class in secondary school," such an interpretation is extraneous to the meter’s internal logic. The primary etymological root of *kidato* refers to the notches or rungs carved into the trunks of palm trees to facilitate scaling—a literal "step" or "ladder." This etymology is indispensable for understanding the generative architecture of the meter: each stanza functions not as an isolated unit, but as a structural "rung" or "notch" within an ascending assembly. By adopting this term, Mnyampala explicitly announces the ladder-like architecture of the poem, where the *structural interlocking* of stanzas allows the text to "scale" vertically, step by step, through the sequential migration of the rhyme across cascading pairs of stanzas.

#### 3. A Classical Blueprint: Illustrating the Vidato Mechanism through Muyaka's Uwongo

While the structural matrix, its corresponding algebraic equation, the subsequent summation algorithm, and the etymological framework detailed above are indispensable for defining the generative logic of the meter, such strict formalization can naturally be quite demanding for the reader. To gracefully transition from theoretical complexity to tangible literary beauty, it is essential to observe this intricate architecture in practice.

Below is the complete text of *Uwongo* ("lie"), composed by the 19th-century master Muyaka bin Haji al-Ghassaniy (Hichens, 1940, pp. 92-93). As the earliest known application of the *Mashairi ya Vidato*, it [p. 280] materializes the "ladder" mechanism. The reader can visually trace how the stanzas are structurally chained together in sequential pairs through the migration of the rhyme.

Taking the first stanza as a starting point, observe the final rhyme of the first three lines (hemistich 2, ending in *-ye*). In the fourth line, this rhyme elegantly permutes to the internal position (hemistich 1). Then, the interlocking cascade occurs: this exact same *-ye* rhyme propagates into the following stanza, becoming the internal rhyme (hemistich 1) for its first three lines. This dynamic cycle repeats throughout the poem: the new final rhyme of the second stanza (ending in *-ne*) permutes to its fourth line and cascades into the third stanza, and so forth, step by step down the structural ladder.

Furthermore, this composition is not merely an illustrative historical example. It constitutes a foundational piece of our empirical corpus and will be tested against its formal model in Chapter 9.

***Uwongo***

*Karatasi nakutuma, leo unitumikiye,*

*Kabalegheshe kalima, uzidi kusema naye,*

*Kudanganyana si kwema, kulla jambo kwa ndiaye,*

*Yalekeze yalekeye, tus'ambiane uwongo.*

*Yalekeze yalekeye, waolezi wayaone,*

*Tujivune khatimaye, mitima yetu isone,*

*Hakuna liso nduuye, mambo pia yafenene,*

*Sitaki tudanganyane, na kwambiana uwongo.*

*Sitaki tudanganyane, ndipo haya nakwambia,*

*La kweli tuambiane, zitakate zetu nia,*

*Na ufanyapo mangine, mwisho wakwe ni vibaya,*

*Vitakuja kutukia, tus'ambiane uwongo.*

*Vitakuja kutukia, uyaone matukuzi,*

*Na kwamba wapendelea, n'elezato waziwazi,*

*Nipate yafahamia, nifunue masikizi,*

*Tuuwate upuuzi, tus'ambiane uwongo.*

[p. 281]

## 8.6. Confronting the Formal Models with Empirical Reality

To ensure the epistemological robustness of the formal models of the three meters (*utenzi*, *wimbo*, and *shairi*), we must remember their dual nature: they are formal frameworks anchored both in the rules stated by the master poets of the Swahili language and in the materiality of the texts. Their rigor is not an a priori construction, but a formalization of what the tradition prescribes and the corpus attests. Nevertheless, any formal matrix—and its corresponding algebraic equation—must be subjected to severe tests against the corpus. A robust theoretical framework is iteratively refined through this continuous confrontation with empirical reality, relying on constant cycles of data modeling and verification.

It is precisely this imperative that closes the formal work of this chapter and opens the empirical investigation of the next. The matrices formalized above—for the *utenzi*, the *wimbo*, and the *shairi*—are the product of repeated confrontation with the manuscripts and with the rules stated by the tradition, but they have not yet been submitted, in this book, to systematic tests stated in advance: at this stage, they are internally consistent, algebraically tractable, and designed to generate the permutations the tradition describes. But internal consistency is not, by itself, proof of anything beyond the model's own coherence. A formal model can be perfectly self-consistent and still fail to describe the object it claims to describe; the history of linguistics offers no shortage of such cautionary examples. The only way to know whether these matrices capture something real about the Swahili line as it is composed and read—rather than merely something convenient about how it can be described—is to confront them with data the models did not generate: the corpus itself, as printed and as read aloud.

Chapter 9 submits the eight conditions of falsifiability set out in Chapter 7—four bearing on the syllabic and rhyme architecture, four bearing on the competing accentual hypotheses—to a symmetrical protocol of verification across a corpus spanning nearly two centuries and all three classical meters: an exhaustive derivation of the accentual structure of every line from its lexicon, an exhaustive auditory screening of formal readings by L1 Swahili speakers, and Praat spectrographic measurement of a sample of lines, reported for information. Two control corpora of ordinary prose provide the baseline. Whatever the outcome, it is this confrontation, and not the formal elegance of either model, that will determine which description, if any, corresponds to the object under study.

[^68]: The term *intahā* (انتهى) is a Form VIII Arabic verb derived from the triconsonantal root *nūn-hā-yā* (ن ه ي), meaning "to come to an end, terminate, or reach a limit". In manuscript culture, it functions literally as an "end mark." As Parkar (2021) observes, graphical elements of this kind are not merely intended to beautify the text; they possess a definitive cognitive and structural function, designed to facilitate both the reading and the memorization of the metric architecture.

[^69]: The *utenzi* is defined exclusively by its formal metric architecture, independent of its thematic content. While it is the traditional meter for epics, equating *tenzi* solely with epics is inaccurate; the formal grid accommodates diverse genres, ranging from didactic morality like the *Utenzi wa Mwana Kupona* (Allen, 1971) to theological adaptation like *Utenzi wa Zaburi* "Poem of the Psalms" (Mnyampala, c.1965), among various other themes.

[^70]: While the late Sheikh Ahmed Nabhany also identifies a two-line layout (Style A) for the *utenzi* meter, this formal model deliberately adopts the four-line architecture (Style B) as the generative baseline. A full methodological justification for excluding the two-line layout from the primary formalization is provided in Section 8.3.2.

[^71]: For transparency: the analysis above began as a synthesis that the present author wrote for the French Wikipedia entry on the *utenzi*, which it substantially expands and formalizes. See [Utenzi](https://fr.wikipedia.org/w/index.php?oldid=235767721). (2026, May 1).

[^72]: Available on [SOAS Digital Collections](https://digital.soas.ac.uk/Documents/Detail/utenzi-wa-mwana-kupona/1279409?item=1279415), *Utenzi wa Mwana Kupona* (item 1279415), last accessed August 27, 2026.

[^73]: The term *tarbia* has an Arabic etymology (*tarbīʿ*, تربيع), literally meaning "to make four" or "quadrature," designating a four-line stanza (King'ei & Kemoli, 2001, p. 16). It perfectly echoes the parameter $n_{\max} = 4$.

[^74]: This is one of the structural contexts to which Shariff's (1988, p. 42) remark applies, noting that a verse line (*mshororo*) does not necessarily correspond to a physical line on paper (*mstari*).

[^75]: To be perfectly precise, there is a further theoretical justification for excluding Shaaban Robert's two aforementioned rhyme schemes from our abstract model: Robert himself never explicitly identifies them as *shairi*. In his treatise, he formally defines only the *"tenzi"* meter, which he characterizes primarily by its sustained rhyme repetition—essentially, its reliance on global rhyme constants. Because he omits a dedicated structural definition for the *shairi* meter, a taxonomic ambiguity arises. Since these two specific schemes rely on global constants, they might actually align more closely with Robert's own implicit conception of *tenzi*. Given this categorical uncertainty, they cannot be reliably integrated into a strict formal model of the shairi (Robert, 1972, p. xiii).

[^76]: Swahili original : "Mpaka hapa tumetoa mifano ya mashairi ya beti za mishororo minne tu, lakini mtungaji, akipenda, anaweza kuzidisha mishororo katika kila ubeti, ikawa mitano au sita na kadhalika. Natumai mifano hii michache ya bahari za nyimbo na mashairi inatosha kumzindua mwanafunzi kuwa kuna mipango ya mizani ya aina nyingi katika bahari hizo."

[^77]: To allow for independent verification of the primary manuscript sources debated here, a precise extract from the Mnyampala archives—strictly limited to the relevant *Mashairi ya Vidato* folios (myv5 and myv12) and their original folder cover (myv0a)—has been made publicly available as digital facsimiles: Mnyampala, M. E., Roy, M.& Mnyampala, C. M. (1966). Primary Archival Extracts: Mathias E. Mnyampala's Unpublished "Mashairi ya Vidato" Manuscript (1966-1967). Zenodo. Available at: <https://doi.org/10.5281/zenodo.21362077> (Accessed: August 28, 2026).

[^78]: See archival code myv5.jpg in the previously cited digital archive.

[^79]: See archival code myv12.jpg in the previously cited digital archive.

[^80]: Additionally, there are notable bibliographic omissions in her article. Her analysis structurally mirrors the exact progression—*Mtiririko*, *Msisitizo*, *Majibizano/Ngonjera*, and *Vidato*—laid out by Charles M. Mnyampala in the preface to the 2014 edition of *Maisha ni Kugharimia*. She references "Roy (2014)" and "Charles Mnyampala (2014)" within her text to frame Mnyampala's innovations, yet the corresponding entry (Mnyampala, 2014) is unexpectedly absent from her bibliography. It is important to clarify that the 2014 text she relies upon is a standard global edition—published without the color photographs included in the foundational 2013 scholarly edition—that contains the exact same text (Mnyampala, 2013a). While Kyamba naturally cannot be faulted for omitting the open-access counterpart (Mnyampala, 2013b)—since this version was only recently shared on Zenodo in the spirit of Open Science after this Tanzanian literary treasure formally entered the public domain—the lack of a full bibliographic entry for the 2014 edition she explicitly uses creates a regrettable gap in scholarly traceability. Rather than deliberate academic obfuscation, this omission appears to be an unfortunate editorial oversight, perhaps reflecting the publication of an unfinalized draft. Consequently, both her direct 2014 source and the foundational 2013a editions remain uncited.

[^81]: For the reader's clarity at this point in the demonstration, it should be noted that this prefatory poem, composed by Mwalimu Sikujua using the *Mashairi ya Vidato* metrical grid, is untitled (Hichens, 1940, p. 1) and is an entirely distinct composition from Mnyampala's *Uaminifu*.

[^82]: To avoid any ambiguity, as detailed in the main text: while Anna N. Kyamba correctly identified—with Professor Madumulla—Muyaka's 19th-century authorship of this metrical structure, the attribution of *Uaminifu* itself to Muyaka remains an error. Muyaka authored only *Uwongo* (Hichens, 1940, pp. 92-93).

---

[← Chapter 7. The Cost of Formal and Scientific Methods: Epistemological Rupture and Academic Inertia](chapter_07.md) | [Contents](README.md) | [Sections 9.1 to 9.2.3 →](chapter_09/9.1-9.2.3.md)
