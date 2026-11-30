# Retention Calculators

A browser-based toolkit for CRM, ecommerce, and subscription teams by [John Brown](https://johntbrown.org). It builds on the MIT-licensed calculator code from the [Lifecycle Marketing Playbook](https://johntbrown.github.io/-lifecycle-marketing-playbook/).

| Calculator | Output |
| --- | --- |
| Cohort retention | Share of an eligible cohort still active at a fixed checkpoint |
| Holdout comparison | Conversion lift in percentage points, incremental buyers, and incremental net revenue |
| Subscription renewal and dunning | Renewal completion and failed payment recovery rates |
| Discount economics | Contribution per visitor by arm and incremental contribution at offer traffic |

The form defaults are synthetic. See the methodology on the calculator page for formulas and definitions. Results are point estimates. Use the same measurement window and definitions for both groups. The page processes inputs locally.

## Run locally

From this directory run `python3 -m http.server 8000`, then open [localhost:8000](http://localhost:8000/). No packages or API keys are required.

Run the automated tests with `node --test tests/calculators.test.mjs`.

## License

[MIT](LICENSE)
