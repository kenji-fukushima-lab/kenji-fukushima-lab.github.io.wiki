# cdskit localize

The maintained guide lives in the **cdskit repository**:
[cdskit localize](https://github.com/kfuku52/cdskit/wiki/cdskit-localize).
This lab-site Wiki page is now an entry point, so a second copy of the full
software manual does not drift from the implementation.

## Current usage

Follow the [runtime installation instructions](https://github.com/kfuku52/cdskit/wiki/Installation-and-dependencies#pretrained-targeting5-runtime)
before using the pretrained model. It needs compatible optional ML dependencies;
a base install alone is insufficient for the legacy pretrained artifact.

```bash
cdskit localize \
  --seq_file proteins.faa \
  --seq_type protein \
  --model targeting5 \
  --report localize.tsv
```

The current CLI uses `--seq_file` and `--seq_type`. The `targeting5` model predicts
five targeting-peptide classes, not general subcellular localization. Its
original peroxisome score is a constant zero, not a trained detector. See the
model guide for those limitations rather than inferring biological absence
from that output.

## Maintained references

| Topic                                     | Guide                                                                                               |
| ----------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Inputs, output, options, and model safety | [Prediction guide](https://github.com/kfuku52/cdskit/wiki/cdskit-localize)                          |
| Dependencies and pretrained runtime       | [Installation](https://github.com/kfuku52/cdskit/wiki/Installation-and-dependencies)                |
| Pretrained model and evaluation limits    | [targeting5-v1](https://github.com/kfuku52/cdskit/wiki/cdskit-localize-targeting5-v1)               |
| Custom model training                     | [localize-learn](https://github.com/kfuku52/cdskit/wiki/cdskit-localize-learn)                      |
| Experimental peroxisome head              | [Peroxisome model](https://github.com/kfuku52/cdskit/wiki/cdskit-localize-peroxisome-head)          |
| Benchmark interpretation                  | [Benchmarks and notes](https://github.com/kfuku52/cdskit/wiki/cdskit-localize-benchmarks-and-notes) |
| Historical experiments                    | [Development history](https://github.com/kfuku52/cdskit/wiki/cdskit-localize-development-history)   |

## Historical content

The [2026-06-22 version of this page](https://github.com/kenji-fukushima-lab/kenji-fukushima-lab.github.io/wiki/cdskit-localize/cf94b46f474cb4447da372555399465cbe4083b5)
is retained in Wiki history. Its local training commands and metrics are
historical records, not a fresh evaluation of current cdskit. In particular,
scores from different datasets and protocols do not establish equivalent
accuracy to TargetP 2.0; the maintained model guide now explains this limitation.

Checked on 2026-08-31 against the published cdskit guides and
[source revision 6ed15d5](https://github.com/kfuku52/cdskit/tree/6ed15d57b9441b431403d377e51f8d2dd907379d).
Model training and biological performance were not rerun in this documentation audit.
