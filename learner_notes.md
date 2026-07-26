# Stretch Tue - Learner Notes

## Design decisions

I implemented `verify_claim` as a strict four-stage cascade. The function returns immediately when the first stage fires, so later stages do not run and cannot reinterpret a claim that has already been adjudicated.

Stage 1 checks direct support. For relationship predicates such as `USES_INGREDIENT`, `OF_CUISINE`, `BY_AUTHOR`, and `REQUIRES_TECHNIQUE`, it checks whether the exact directed relationship exists from the subject entity to the object entity. For the special `type` predicate, Stage 1 owns only the reflexive depth-zero case: if `subject_id == object_id`, the claim is directly supported with confidence `1.0`.

Stage 2 handles hierarchical entailment only for `type` claims. It follows outgoing `SUBCLASS_OF` relationships from the subject toward the requested parent or ancestor with `[:SUBCLASS_OF*1..]`. The evidence path comes from Neo4j's returned ordered node chain, so the verifier does not invent or hard-code supporting paths.

Stage 3 checks domain/range contradictions only for predicates in `SCHEMA_CONSTRAINTS`. It retrieves the subject and object labels with parameterized Cypher, ignores the generic `Entity` label, and compares the remaining labels to the predicate's expected source and target labels. A violation on either side returns `contradicted` with confidence `0.8`.

Stage 4 abstains with `unsupported` and confidence `0.5` when no earlier stage fires. This preserves the open-world assumption: a missing edge is not proof that a claim is false.

## Why the order matters

The order is part of the classifier behavior. Direct facts should win before inferred facts, so reflexive `type` claims and exact relationship edges return `supported`. Entailment comes before schema contradiction for `type` because hierarchy claims are governed by `SUBCLASS_OF`, not by relationship domain/range constraints. Domain/range checks come after support and entailment because they are for structural impossibility, not for ordinary missing evidence. Abstention must be last because it means no stronger stage had enough evidence to fire.

## Unsupported vs contradicted

`unsupported` means the graph has no direct fact, no hierarchical entailment, and no schema violation for the claim. It does not mean the claim is false; the graph may simply be incomplete.

`contradicted` is stronger. It means the claim uses a known relationship predicate with a subject or object whose labels violate the expected schema, such as using an `Ingredient` where `BY_AUTHOR` requires an `Author` target.

## Cypher safety

Node IDs must be passed as Cypher parameters, for example `$subject_id`, `$object_id`, and `$node_id`. Parameterization keeps IDs as data instead of executable query text, which avoids parse failures and Cypher injection risks from claim-supplied strings.

Neo4j relationship types normally cannot be supplied as query parameters. The verifier therefore template-substitutes only the relationship type token, and only after validating the predicate against the repository's allowlist derived from `SCHEMA_CONSTRAINTS`. Unknown predicates never become raw Cypher relationship tokens; they fall through to `unsupported` unless an earlier supported path applies.

## Eval-set behavior

The tests document a 40-claim eval set with 20 supported, 10 entailed-only, and 10 contradicted claims. After loading the fixture and running the verifier against `EVAL_SET`, the measured per-class values were all `1.000` precision and `1.000` recall. The test gates assert these minimums: supported precision >= `0.90`, supported recall >= `0.90`, entailed recall >= `0.60`, and contradicted precision >= `0.75`.

| Class | Precision | Recall | Source |
| --- | ---: | ---: | --- |
| supported | 1.000 | 1.000 | measured locally from `EVAL_SET` after `python load_fixture.py` |
| entailed | 1.000 | 1.000 | measured locally from `EVAL_SET` after `python load_fixture.py` |
| contradicted | 1.000 | 1.000 | measured locally from `EVAL_SET` after `python load_fixture.py` |

The hardest class conceptually is `entailed`, because it depends on following the `SUBCLASS_OF` direction correctly. The hierarchy goes from the specific entity to the more general entity, for example `cuisine:sichuan -> cuisine:chinese -> cuisine:asian`, so the traversal must go outward from subject to object.

## System integration

A KG Critic can sit after an upstream RAG pipeline, Text2Cypher generator, query router, or multi-agent system. Those systems can propose structured claims, and the critic can verify each claim against the graph before the final answer is shown. Supported and entailed claims can be cited with evidence paths, contradicted claims can trigger correction or rejection, and unsupported claims can be surfaced as uncertain instead of being treated as facts.

I did not wire this critic into the M8 stretch query router for this submission. This stretch focuses on implementing and evaluating the KG critic cascade directly.
