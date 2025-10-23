```
Thesaurus Hashtag Specification                               THS Working Group
Request for Comments: THS-001                                     October 2025
Category: Standards Track


                    Thesaurus Hashtag Syntax (THS)
                A Human-Readable DSL for Controlled Vocabularies


Status of This Memo

   This document specifies a syntax for defining controlled vocabularies,
   thesauri, and semantic relationships in a human-readable format
   compatible with Markdown and plain text documents. This is a draft
   specification.

Abstract

   This document defines the Thesaurus Hashtag Syntax (THS), a
   Domain-Specific Language (DSL) that extends Markdown hashtag syntax
   to support semantic relationships such as synonymy, hierarchy,
   multilingual mappings, and weighted associations. THS is designed to
   be trivially readable by humans while being machine-parseable and
   interoperable with RDF/SKOS standards.

Table of Contents

   1. Introduction
      1.1. Motivation
      1.2. Design Goals
      1.3. Terminology
   2. Syntax Specification
      2.1. Tag Character Set
      2.2. Case Sensitivity and Normalization
      2.3. Synonymy Relations
      2.4. Weighted Semantic Proximity
      2.5. Antonymy Relations
      2.6. Hierarchical Relations
      2.7. Homonymy and Disambiguation
      2.8. Multilingual Support
      2.9. Phonetic Similarity Detection
      2.10. Tag Descriptions
      2.11. Context Markers
   3. Integration in Documents
      3.1. Inline Syntax
      3.2. Frontmatter Syntax
      3.3. Markdown Compatibility
   4. Validation and Warnings
   5. Normalization Rules
   6. SKOS/RDF Mapping
   7. Examples
   8. Security Considerations
   9. IANA Considerations
   10. References

1. Introduction

1.1. Motivation

   Existing controlled vocabulary systems (SKOS, RAMEAU, ISO 25964)
   provide rich semantic expressiveness but require technical expertise
   and verbose syntax (XML, RDF/Turtle). Conversely, popular note-taking
   tools (Obsidian, Logseq) offer simple hashtag or link syntax but lack
   formal semantic relationships.

   THS bridges this gap by providing a lightweight, human-first syntax
   that maintains semantic rigor while being accessible to non-technical
   users.

1.2. Design Goals

   - Human readability: Syntax should be self-explanatory
   - Markdown compatibility: Work within existing Markdown parsers
   - Semantic richness: Support SKOS concepts (broader, narrower, related)
   - Progressive enhancement: Simple usage is trivial, complex features optional
   - Validation: Provide helpful warnings for potential errors
   - Interoperability: Export to RDF/SKOS for integration with existing systems

1.3. Terminology

   The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
   "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this
   document are to be interpreted as described in RFC 2119.

   - Tag: A single term or keyword
   - Relation: A semantic connection between tags
   - Weight: A numeric value [0,1] indicating semantic proximity
   - Context: A semantic namespace disambiguating homonyms

2. Syntax Specification

2.1. Tag Character Set

   Tags MUST contain only UTF-8 printable characters EXCLUDING:

   * ~ # = > < , ; ! ? ( ) { } [ ] / " ` @ $ | & (space)

   Tags MUST NOT begin or end with underscore (_).

   The characters hyphen (-) and apostrophe (') MAY be used within tags
   but SHOULD be avoided. Implementations MUST normalize them to
   underscore (_) internally.

   Example:
      Valid:   girafe, Intelligence_Artificielle, café
      Invalid: _private, tag with spaces, tag@domain

2.2. Case Sensitivity and Normalization

   Tags are NOT case-sensitive:

      MDPH = mdph = Mdph

   Tags ARE accent-sensitive. When accented tags are used, implementations
   SHOULD emit a warning suggesting explicit synonymy with the unaccented
   version:

      café (warning: consider declaring café=cafe)

2.3. Synonymy Relations

   Exact synonymy between tags is expressed using the equals sign (=):

      tuto=guide=tutoriel

   This declares that "tuto", "guide", and "tutoriel" are exact synonyms.

   Transitivity: If A=B and B=C, then A=C.

2.4. Weighted Semantic Proximity

   Partial synonymy or semantic proximity is expressed with numeric weights:

      frère=0.9=soeur
      frère=0.8=fratrie

   Weight Syntax:
      Pattern: /=(\-?0?\.?[0-9]+)=/

   Weight Interpretation:
      - 0 < weight < 1: Direct usage as proximity coefficient
      - weight > 1: Automatically prefixed with "0."
      - weight = 1: Interpreted as 0.1 with warning to clarify intent
      - weight = 0: Tags included, no proximity; warning emitted
      - weight < 0: Negative weight indicates antonymy strength

   Transitive Proximity:
      If A=0.9=B and B=0.8=C, and no explicit A-C relation exists,
      implementations MAY infer A≈0.7≈C (0.9 * 0.8).

   Conflicts:
      If multiple paths define different weights between tags,
      implementations MUST emit a warning and compute the average.

2.5. Antonymy Relations

   Strict antonymy is expressed with the not-equals operator (!=):

      grand!=petit
      sain!=sein

   Weighted antonymy uses negative weights:

      girafe=-0.9=chacal

2.6. Hierarchical Relations

   Parent-child relationships use the greater-than sign (>):

      vivant>animal>mammifère>girafe

   This declares a hierarchical chain (broader to narrower).

   Grouped children syntax:

      CNV>(girafe,chacal)

   This declares both "girafe" and "chacal" as narrower terms of "CNV".

   Weighted hierarchy:

      être_vivant>0.2>girafe
      CNV>0.9>girafe

   Contextual disambiguation (>>):

      animal>>girafe

   This indicates the tag "girafe" is used with the "animal" sense,
   excluding other homonymous meanings.

2.7. Homonymy and Disambiguation

   Homonyms are declared using the tilde (~):

      CNV>>girafe ~ animal>>girafe
      couleur>>vert ~ récipient>>verre ~ orientation>>vers

   The double greater-than (>>) selects a specific context for a tag.

2.8. Multilingual Support

   Language prefixes use ISO 639-1 codes followed by colon:

      soin=0.9=en:care=0.8=prévention

   Each THS instance MUST define a default language. Tags without
   prefix use the default language.

   If a tag appears both with and without language prefix, implementations
   MUST emit a warning.

   Homonyms across languages:

      véhicule>fr:char ~ data_type>en:char

   Default behavior for unprefixed multilingual tags is configurable.
   The default relation is: tag=0.1=en:tag

2.9. Phonetic Similarity Detection

   When two tags have identical soundex values, implementations SHOULD
   emit a warning suggesting potential spelling error, unless an explicit
   relation exists.

   Example:
      "sain" and "sein" have same soundex → warning
      "sain!=sein" → no warning

   Default behavior is configurable. Default relation:
      tagSoundLike=0.1=otherPhoneticSimilarTag

2.10. Tag Descriptions

   Descriptions are enclosed in double quotes immediately following a tag:

      girafe"Mammifère au long cou et au pelage tacheté blanc et orange"

   Multiple descriptions for the same tag MUST trigger a warning unless
   the tags are contextually disambiguated:

      animal>>girafe"mammifère au long cou" ~
      CNV>>girafe"référence symbolique à la posture d'écoute empathique"

2.11. Context Markers

   Underscore-wrapped tags are metadata-only (not associated with document):

      _horsContext_!=*pertinentIci*

   Asterisk-wrapped tags indicate relevance within a relation:

      *tag* (relevant in current document context)

3. Integration in Documents

3.1. Inline Syntax

   In document body, hashtag (#) without following space triggers THS parsing:

      # Titre avec #tag et #synonyme=autre_tag

   Parsing stops at whitespace or forbidden characters.

   Markdown anchors have priority:

      [lien](#ancre) → "#ancre" is NOT a tag

3.2. Frontmatter Syntax

   In dedicated tag fields (YAML frontmatter), the # prefix is optional.
   Tags are separated by space, comma, or semicolon:

      ---
      tags: girafe, mammifère, animal>girafe
      ---

3.3. Markdown Compatibility

   THS syntax MUST NOT interfere with standard Markdown constructs:
   - Headings (# Title)
   - Links ([text](#anchor))
   - Code blocks

   THS parsing activates only when # is followed by non-whitespace in
   text context.

4. Validation and Warnings

   Implementations MUST provide warnings (not errors) for:

   - Accented tags without explicit unaccented synonym
   - Same soundex without explicit relation
   - Weight conflicts in transitive paths
   - Multiple descriptions for same tag (without context)
   - Weight=1 ambiguity
   - Weight=0 meaninglessness
   - Mixed prefixed/unprefixed usage of same tag
   - Tags beginning or ending with underscore

   Warnings MUST be document-specific for debugging in development mode.

5. Normalization Rules

   Implementations MUST normalize:
   - Case: lowercase internal representation
   - Hyphens and apostrophes: converted to underscore
   - Leading/trailing underscores: error or warning

6. SKOS/RDF Mapping

   THS constructs map to SKOS as follows:

   THS                          SKOS
   ===                          ====
   tag                          skos:Concept
   tag=synonym                  skos:exactMatch / skos:altLabel
   tag>narrower                 skos:broader / skos:narrower
   tag!=antonym                 Custom property (no SKOS standard)
   tag"description"             skos:definition
   en:tag                       skos:prefLabel with @en
   tag=0.8=related              skos:related + custom weight property

7. Examples

   Example 1: Simple taxonomy

      vivant>animal>mammifère>girafe
      vivant>animal>mammifère>éléphant
      vivant>végétal>arbre

   Example 2: Synonyms with multilingual

      soin=thérapie=en:care=en:therapy
      fr:char=en:tank
      véhicule>fr:char ~ data_type>en:char

   Example 3: Weighted relations

      frère=0.9=soeur
      frère=0.7=fratrie
      famille>0.9>(frère,soeur,fratrie)

   Example 4: Full document

      ---
      tags: CNV, communication, girafe, chacal
      ---

      # Communication Non-Violente

      La #CNV utilise les métaphores de la #CNV>>girafe et du
      #CNV>>chacal pour illustrer deux modes de #communication.

      #CNV>(girafe,chacal)
      #animal>>girafe~CNV>>girafe
      #communication=échange=dialogue

8. Security Considerations

   THS parsing should implement safeguards against:
   - Regex DoS (ReDoS) in pattern matching
   - Infinite loops in transitive relation computation
   - Memory exhaustion from maliciously large vocabularies

   Implementations SHOULD limit:
   - Maximum tag length (suggested: 100 characters)
   - Maximum relation depth (suggested: 10 levels)
   - Maximum synonyms per tag (suggested: 100)

9. IANA Considerations

   This document has no IANA actions.

10. References

10.1. Normative References

   [RFC2119]  Bradner, S., "Key words for use in RFCs to Indicate
              Requirement Levels", BCP 14, RFC 2119, March 1997.

   [SKOS]     W3C, "SKOS Simple Knowledge Organization System Reference",
              W3C Recommendation, 18 August 2009.
              https://www.w3.org/TR/skos-reference/

   [ISO639-1] ISO 639-1:2002, "Codes for the representation of names
              of languages -- Part 1: Alpha-2 code"

10.2. Informative References

   [RDF]      W3C, "Resource Description Framework (RDF)",
              https://www.w3.org/RDF/

   [Markdown] Gruber, J., "Markdown",
              https://daringfireball.net/projects/markdown/

   [ISO25964] ISO 25964-1:2011, "Thesauri and interoperability with
              other vocabularies"

Authors' Addresses

   THS Working Group
   Email: (to be defined)

```
