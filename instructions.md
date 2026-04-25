# STarT Back Screening Tool – Digital Implementation Guide

The STarT Back Screening Tool (SBST) helps stratify people with low back pain into risk categories for persistent disability. It has nine yes/no items assessing physical and psychosocial factors. The total score and a psychosocial subscore are used to classify low, medium or high risk【600254609790660†L13-L25】.

## Questionnaire design

* Present the nine statements with yes/no options. The first four questions relate to leg radiation, comorbid shoulder or neck pain, walking difficulties and fear that movement will cause damage. The last five questions address psychosocial aspects such as bothersomeness and worry.

## Scoring

1. **Total score**: Each “yes” answer scores one point. Sum all nine items (range 0–9)【600254609790660†L13-L25】.
2. **Initial risk classification**:
   - **0–3** points: Low risk【600254609790660†L13-L25】.
   - **≥ 4** points: Potentially medium or high risk; proceed to psychosocial subscore.
3. **Psychosocial subscore**: Sum the “yes” responses to the last five items (range 0–5). Among those with total ≥ 4:
   - **0–3**: Medium risk【600254609790660†L13-L25】.
   - **4–5**: High risk【600254609790660†L13-L25】.

## Digital design

* Provide clear yes/no buttons or toggles for each item. Use conditional logic: if the total score is 0–3, the tool can immediately classify the user as low risk and skip the psychosocial subscore calculation.
* After all responses are recorded, display the total and subscore (if calculated) and indicate the risk category (low, medium or high). Include brief advice, such as reassuring those in the low‑risk category or suggesting that those in the medium/high categories discuss management strategies with their healthcare provider.
* Ensure mobile friendliness and accessibility; allow keyboard navigation and provide tooltips explaining any unclear terms.