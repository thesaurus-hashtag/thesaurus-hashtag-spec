# Thesaurus Hashtag Specification (THS)

Spécification formelle d'un DSL pour vocabulaires contrôlés orienté lisibilité humaine.

## Description

THS (Thesaurus Hashtag Syntax) et THQL (Thesaurus Hashtag Query Language) définissent une syntaxe Markdown-native pour créer des thésaurus, ontologies et vocabulaires contrôlés compatibles SKOS/RDF.

## Composants

### THS - Thesaurus Hashtag Syntax

Syntaxe de définition et construction de relations sémantiques :

```
# Synonymie
tuto=guide=tutoriel

# Hiérarchie
vivant>animal>mammifère>girafe

# Pondération
frère=0.9=soeur

# Antonymie
grand!=petit

# Multilingue
soin=en:care=prévention

# Homonymes
couleur>>vert~récipient>>verre
```

### THQL - Thesaurus Hashtag Query Language

Syntaxe de recherche et filtrage sémantique :

```
# Logique booléenne
voile&(lac|mer|océan)-religion

# Paramétrage
{accuracy_min:0.5,result_max:10} java sport

# Contexte sémantique
en:tag
cnv>>girafe
```

## Objectifs

- ✅ Lisibilité humaine maximale (style Markdown)
- ✅ Expressivité sémantique riche (SKOS+)
- ✅ Interopérabilité (export RDF/SKOS)
- ✅ Détection d'erreurs (warnings intelligents)
- ✅ Multilingue natif

## Statut

🚧 **Draft** - Spécification en cours de formalisation

## Implémentation

Voir [Tagaurus](https://github.com/thesaurus-hashtag/tagaurus) pour l'implémentation de référence.

## Références

- [SKOS](https://www.w3.org/2004/02/skos/) - Simple Knowledge Organization System
- [RDF](https://www.w3.org/RDF/) - Resource Description Framework
- [OWL](https://www.w3.org/TR/owl2-overview/) - Web Ontology Language

## Licence

À définir
