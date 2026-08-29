# Authoring templates

## Contribution statement

```text
For [task/setting], we introduce [method/system] to overcome [specific
limitation]. Compared with [credible comparator] under [protocol], it achieves
[result on metric], while [scope boundary or trade-off].
```

## Evaluation subsection

```text
Question: Does [contribution] improve [metric] under [condition]?
Claim: [Bounded result].
Setup: [data/workload, split, comparator, operating point].
Evidence: [figure/table] shows [quantitative pattern and variability].
Inference: This supports [narrow conclusion], but not [unverified scope].
```

## Algorithm method subsection

```text
Problem formulation -> assumption/notation -> design intuition -> exact steps
or equations -> complexity/guarantee if established -> implementation choices
that affect reproduction -> ablation hook.
```

## System method subsection

```text
Constraint -> architecture decision -> interface/data flow -> implementation
environment -> operational metric -> failure/recovery behavior -> evaluation
mapping.
```

## Abstract scaffold

```text
[Task] is limited by [precise limitation]. We propose [contribution], which
[central mechanism or design]. Across [evaluation setting], [key result] versus
[baseline/target]. These results [bounded implication].
```

Replace every bracket with author-supported information. Remove rather than
guess any unsupported fragment.
