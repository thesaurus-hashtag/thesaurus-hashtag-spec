```
Thesaurus Hashtag Specification                               THS Working Group
Request for Comments: THS-002                                     October 2025
Category: Standards Track


              Thesaurus Hashtag Query Language (THQL)
         A Semantic Search Language for Controlled Vocabularies


Status of This Memo

   This document specifies a query language for searching and filtering
   content indexed with controlled vocabularies defined in THS
   (Thesaurus Hashtag Syntax). This is a draft specification.

Abstract

   This document defines the Thesaurus Hashtag Query Language (THQL),
   a query syntax for performing semantic searches on content tagged
   with THS vocabularies. THQL combines Boolean logic, semantic
   proximity, and configurable relevance scoring to enable powerful
   yet intuitive search capabilities. It supports graph traversal,
   context disambiguation, and hybrid tag/full-text search.

Table of Contents

   1. Introduction
      1.1. Motivation
      1.2. Design Goals
      1.3. Terminology
      1.4. Relationship to THS
   2. Query Syntax
      2.1. Boolean Operators
      2.2. Implicit Operators
      2.3. Context Selection
      2.4. Query Parameters
   3. Semantic Search
      3.1. Synonym Expansion
      3.2. Hierarchical Traversal
      3.3. Weighted Proximity
      3.4. Specificity Scoring (TF-IDF)
   4. Relevance Calculation
      4.1. Base Scoring
      4.2. Graph Distance Attenuation
      4.3. Rarity Weighting
      4.4. Result Ranking
   5. Fallback Mechanisms
      5.1. Full-Text Search Integration
      5.2. Minimum Result Guarantees
   6. Configuration
      6.1. Global Parameters
      6.2. Per-Query Overrides
   7. Examples
   8. Implementation Guidance
   9. Security Considerations
   10. References

1. Introduction

1.1. Motivation

   Standard Boolean search operates on exact keyword matches, while
   semantic search systems often lack transparency and user control.
   THQL provides a middle ground: explicit query syntax with semantic
   expansion based on user-defined vocabularies.

   By leveraging THS relationships (synonyms, hierarchy, weights), THQL
   enables users to find relevant content even when exact keyword
   matches are absent.

1.2. Design Goals

   - Familiar syntax: Build on common search conventions (AND/OR/NOT)
   - Semantic awareness: Leverage THS relationships automatically
   - Transparency: Users understand why results match
   - Tunability: Configure relevance thresholds and search depth
   - Performance: Support client-side search for small/medium datasets
   - Hybrid capability: Combine tag and full-text search gracefully

1.3. Terminology

   The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
   "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this
   document are to be interpreted as described in RFC 2119.

   - Query: A THQL search expression
   - Match: A document satisfying query conditions
   - Relevance: A numeric score [0,1] indicating match quality
   - Traversal: Following semantic relationships in the tag graph
   - Attenuation: Reduction of relevance score when traversing relationships

1.4. Relationship to THS

   THQL operates on vocabularies defined in THS. A THQL query references
   tags, and the search engine uses THS relationships to expand and
   score results.

2. Query Syntax

2.1. Boolean Operators

   AND operator (&):
      java&spring
      Returns documents tagged with both "java" AND "spring"

   OR operator (|):
      java|python
      Returns documents tagged with "java" OR "python"

   NOT operator (!):
      java&!spring
      Returns documents tagged with "java" but NOT "spring"

   Negation shorthand (-):
      java-spring
      Equivalent to: java&!spring
      (Common in search engines)

   Grouping with parentheses:
      voile&(lac|mer|océan)-religion

   Operator precedence (highest to lowest):
      1. Parentheses ()
      2. NOT / -
      3. AND / &
      4. OR / |

2.2. Implicit Operators

   Space-separated tags use fuzzy conjunction:

      java sport

   This is interpreted as: HIGH relevance if both match, but ACCEPTABLE
   relevance if only one matches with high confidence.

   Formally: "soft AND with OR tolerance"

   Implementation: results containing both tags score higher than results
   containing one, but single-tag matches are not excluded if they meet
   minimum relevance threshold.

2.3. Context Selection

   Language-specific search:

      en:care
      Returns only documents using the English term "care"

   Semantic context disambiguation:

      cnv>>girafe
      Returns documents using "girafe" in CNV context, not animal context

   These selectors EXCLUDE other senses/languages of homonymous tags.

2.4. Query Parameters

   Parameters are specified in JSON-like syntax before the query:

      {accuracy_min:0.5, result_min:3, result_max:10} java sport

   Parameters:

      accuracy_min (float, default: implementation-defined)
         Minimum relevance score for results

      result_min (integer, default: 0)
         Minimum number of results to return, even if below accuracy_min

      result_max (integer, default: unlimited)
         Maximum number of results to return

      traverse_depth (integer, default: unlimited)
         Maximum graph distance for semantic expansion

      synonym_penalty (float, default: 0.1)
         Relevance penalty for synonym matches

      hierarchy_up_penalty (float, default: 0.2)
         Penalty per level going UP the hierarchy (broader)

      hierarchy_down_penalty (float, default: 0.1)
         Penalty per level going DOWN the hierarchy (narrower)

      enable_fulltext (boolean, default: false)
         Enable full-text fallback if tag matches insufficient

3. Semantic Search

3.1. Synonym Expansion

   Query: "tuto"
   THS: tuto=guide=tutoriel

   Documents tagged with "guide" or "tutoriel" SHOULD match with
   relevance reduced by synonym_penalty.

   Exact match:     relevance = 1.0
   Synonym match:   relevance = 1.0 - synonym_penalty

3.2. Hierarchical Traversal

   Query: "mammifère"
   THS: animal>mammifère>girafe

   Documents tagged with "girafe" (narrower) SHOULD match with penalty
   hierarchy_down_penalty per level.

   Documents tagged with "animal" (broader) SHOULD match with penalty
   hierarchy_up_penalty per level.

   Example:
      Query: mammifère
      Document: girafe (1 level down)
      Relevance: 1.0 - 0.1 = 0.9

      Query: mammifère
      Document: animal (1 level up)
      Relevance: 1.0 - 0.2 = 0.8

3.3. Weighted Proximity

   Query: "frère"
   THS: frère=0.9=soeur

   Documents tagged with "soeur" SHOULD match with relevance:

      relevance = 1.0 * 0.9 = 0.9

   Transitive weights are multiplied:
      THS: frère=0.9=soeur, soeur=0.8=fratrie
      Query: frère
      Document: fratrie
      Relevance: 0.9 * 0.8 = 0.72

3.4. Specificity Scoring (TF-IDF)

   Tags that are rare in the corpus SHOULD have higher impact on
   relevance than common tags.

   Implementation MUST use TF-IDF or similar algorithm:

      TF (Term Frequency): How often tag appears in document
      IDF (Inverse Document Frequency): log(N / df)
         N = total documents
         df = documents containing tag

   Example:
      Corpus: 100 articles, 80 tagged "psy", 1 tagged "suicide"
      Query: "mort|psy"
      THS: suicide=0.8=mort

      Document with "suicide" scores HIGHER than generic "psy" documents
      because "suicide" is much rarer (higher specificity).

4. Relevance Calculation

4.1. Base Scoring

   For each document D and query Q:

   1. Extract all tags from Q (expanding synonyms, traversing hierarchy)
   2. For each tag match in D:
      - Start with base_score = 1.0
      - Apply semantic penalties (synonym, hierarchy, weight)
      - Apply TF-IDF multiplier
   3. Combine scores per Boolean logic (AND, OR, NOT)
   4. Normalize to [0,1]

4.2. Graph Distance Attenuation

   Each "hop" in the semantic graph reduces relevance:

      relevance_after_hop = relevance_before * (1 - penalty)

   Different penalties for different relationship types:
      - Synonym: fixed penalty (default 0.1)
      - Hierarchy up: per-level penalty (default 0.2)
      - Hierarchy down: per-level penalty (default 0.1)
      - Weighted relation: multiply by weight

   Maximum traversal depth (traverse_depth) prevents excessive computation.

4.3. Rarity Weighting

   Tag rarity amplifies relevance:

      final_relevance = base_relevance * idf_score

   This ensures rare, specific tags dominate common, generic tags.

4.4. Result Ranking

   Results MUST be sorted by descending relevance.

   If result_max is specified, return only top N results.

   If result_min is specified and fewer than N results meet accuracy_min,
   return additional results below threshold (up to result_min total).

5. Fallback Mechanisms

5.1. Full-Text Search Integration

   If enable_fulltext=true and tag-based matches are below result_min,
   implementations MAY perform full-text search on document content.

   Full-text matches MUST receive a relevance penalty (suggested: 0.5)
   to differentiate from explicit tag matches.

   This is OPTIONAL and depends on corpus size and client/server context.

5.2. Minimum Result Guarantees

   If result_min=N, the search MUST return at least N results (if corpus
   has N documents), even if their relevance is below accuracy_min.

   This prevents "zero results" scenarios while maintaining transparency
   (low-relevance results have low scores).

6. Configuration

6.1. Global Parameters

   Implementations SHOULD provide global defaults for:
      - accuracy_min
      - synonym_penalty
      - hierarchy_up_penalty
      - hierarchy_down_penalty
      - traverse_depth
      - enable_fulltext

   These apply unless overridden per-query.

6.2. Per-Query Overrides

   Any global parameter MAY be overridden in query syntax:

      {accuracy_min:0.7, traverse_depth:2} java

   This query uses custom accuracy_min and traverse_depth, but inherits
   other global settings.

7. Examples

   Example 1: Simple Boolean

      Query: java&spring
      Matches: Documents with both "java" AND "spring" tags

   Example 2: Boolean with negation

      Query: voile&(lac|mer)-religion
      Matches: Documents with "voile" AND ("lac" OR "mer") but NOT "religion"

   Example 3: Semantic expansion

      Query: mammifère
      THS: animal>mammifère>girafe
      Matches:
         - Docs tagged "mammifère" (relevance: 1.0)
         - Docs tagged "girafe" (relevance: 0.9, 1 level down)
         - Docs tagged "animal" (relevance: 0.8, 1 level up)

   Example 4: Weighted proximity

      Query: frère
      THS: frère=0.9=soeur, frère=0.7=fratrie
      Matches:
         - Docs tagged "frère" (relevance: 1.0)
         - Docs tagged "soeur" (relevance: 0.9)
         - Docs tagged "fratrie" (relevance: 0.7)

   Example 5: Specificity (TF-IDF)

      Query: mort|psy
      THS: suicide=0.8=mort
      Corpus: 100 docs, 80 with "psy", 1 with "suicide"

      Result ranking:
         1. Doc with "suicide" (high specificity via "mort" synonym)
         2. Docs with "psy" (common, lower specificity)

   Example 6: Context selection

      Query: cnv>>girafe
      Matches: Only docs using "girafe" in CNV context, not animal context

   Example 7: Multilingual

      Query: en:care
      THS: soin=0.9=en:care
      Matches:
         - Docs tagged "en:care" (relevance: 1.0)
         - Docs tagged "soin" (relevance: 0.9)

   Example 8: Configured query

      Query: {accuracy_min:0.5, result_max:10} java sport
      Returns: Top 10 results with relevance ≥ 0.5 matching "java" or "sport"
               (with preference for docs matching both)

8. Implementation Guidance

8.1. Graph Traversal Algorithm

   Recommended approach:
      1. Parse query into Boolean expression tree
      2. For each tag in query, expand to related tags via BFS/DFS:
         - Follow synonym links
         - Traverse hierarchy (up and down, respecting depth limit)
         - Apply weights and penalties
      3. Build candidate set of documents
      4. Score each document per Boolean logic and semantic penalties
      5. Apply TF-IDF weighting
      6. Sort by relevance, apply result limits
      7. If result_min not met, expand search (full-text or relax threshold)

8.2. Performance Optimization

   For client-side search:
      - Precompute TF-IDF scores
      - Index tag relationships for fast traversal
      - Cache expanded query tag sets

   For server-side search:
      - Use inverted index for tag lookup
      - Limit traverse_depth to prevent deep recursion
      - Consider approximate methods for large corpora

8.3. Transparency

   Implementations SHOULD provide debug/explain mode showing:
      - Which tags were expanded from query
      - Why each document matched (which tags, which relationships)
      - Relevance score breakdown

9. Security Considerations

   THQL implementations should guard against:

   - Query complexity DoS: Limit query length, nesting depth, traverse_depth
   - Graph traversal bombs: Detect cycles, limit traversal steps
   - Regex injection: Sanitize user input if used in regex patterns

   Recommended limits:
      - Max query length: 1000 characters
      - Max traverse_depth: 5
      - Max Boolean nesting: 10 levels
      - Max result_max: 1000

10. References

10.1. Normative References

   [RFC2119]  Bradner, S., "Key words for use in RFCs to Indicate
              Requirement Levels", BCP 14, RFC 2119, March 1997.

   [THS-001]  "Thesaurus Hashtag Syntax (THS)", THS Working Group,
              October 2025.

10.2. Informative References

   [TFIDF]    "Term Frequency–Inverse Document Frequency",
              https://en.wikipedia.org/wiki/Tf%E2%80%93idf

   [FlexSearch] "FlexSearch - Next-Generation full text search library",
              https://github.com/nextapps-de/flexsearch

   [SKOS]     W3C, "SKOS Simple Knowledge Organization System Reference",
              W3C Recommendation, 18 August 2009.

Authors' Addresses

   THS Working Group
   Email: (to be defined)

```
