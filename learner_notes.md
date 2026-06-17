# Stretch Tue — Learner Notes

## Design decisions

I implemented `verify_claim` as a strict four-stage cascade. The function returns immediately when the first stage fires, so later stages do not run.

For Stage 1, I handled direct graph support first. For normal relationship predicates such as `USES_INGREDIENT`, `OF_CUISINE`, `BY_AUTHOR`, and `REQUIRES_TECHNIQUE`, I checked whether the exact directed edge exists between the subject and object entities. For the `type` predicate, I handled the depth-0 reflexive case separately by checking whether `subject_id == object_id` and the entity exists in the graph.

For Stage 2, I used a separate variable-length traversal with `[:SUBCLASS_OF*1..]` instead of using `[:SUBCLASS_OF*0..]`. I chose this because Stage 1 already owns the depth-0 case. Stage 2 should only detect true hierarchical entailment, where the subject reaches the object through one or more `SUBCLASS_OF` edges. This keeps the distinction between `"supported"` and `"entailed"` clean.

For Stage 3, I fetched labels per call using the provided `_labels_of` helper. I did not add caching because the eval set is small, and adding cache state would make the implementation more complicated without much benefit. The helper also keeps the label lookup parameterized and simple.

I considered checking domain/range before entailment, but rejected that because the cascade contract requires entailment first. Stage ordering matters: a claim that is valid through the hierarchy should not be blocked by later structural checks. I also did not add extra confidence logic. I used the fixed confidence values required by the cascade: `1.0` for supported, `0.7` for entailed, `0.8` for contradicted, and `0.5` for unsupported.

## Eval-set behavior

I ran the autograder locally with:

```bash
pytest tests/ -v
```

| Class        | Precision | Recall |
| ------------ | --------: | -----: |
| supported    |      Passed |   Passed |
| entailed     |      ______ |   Passed |
| contradicted |      Passed |   ______ |

Notes:

The hardest class conceptually was `entailed`, because it depends on following the `SUBCLASS_OF` direction correctly. A direct-exists-only critic would miss these claims completely because the claim is not directly stored as an edge. The important detail is that the hierarchy goes from the specific entity to the more general entity, for example:

text
cuisine:sichuan -> cuisine:chinese -> cuisine:asian


So the traversal must go outward from the subject toward the object.

The contradiction class was easier once the schema constraints were applied carefully. A contradiction should only be returned when the predicate is known and the subject or object has the wrong label for that predicate. Missing edges alone should not be treated as contradiction.

No extra signals were needed. The cascade itself was enough: direct support, type entailment, schema violation, then abstention.

## Abstention boundary

The critic should return `"unsupported"` when the graph does not directly support the claim, does not entail it through the type hierarchy, and does not show a structural domain/range violation.

Unsupported does not mean the claim is false. It means the graph does not have enough evidence to prove it. This follows the open-world assumption: the graph may be incomplete.

Over-flagging `"contradicted"` is worse than abstaining because contradiction is a stronger claim. If the critic says a claim is contradicted, it is saying the claim is structurally impossible under the schema. If the edge is merely missing, that is not enough evidence. Returning "unsupported" is more honest and safer than pretending the graph disproves something it simply does not know.

## Optional — M8 router warm-up

I did not wire this critic into the M8 stretch query router for this submission. This stretch focuses on implementing and evaluating the KG critic cascade directly.
