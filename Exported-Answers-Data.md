It is used to get simplified answer data (basic answer info and score history)

# Request
## Sample
/api/raw_answers/10/1/KG
## Format
`/api/raw_answers/:items-number-in-portion/:portion-index/:country`

* `items-number-in-portion` is the maximal number of answers in the response
* `portion-index` is the index of the requested portion (starts from 1)
* `:country` is ISO2 country code to get answers for assessments filtered by the country

Note if the number of answers in the response is less than `items-number-in-portion` there no more answers available.

# Response
## Sample

```
{
  "data": [
    {
      "answer_ID": "KG-2017-MI-005",
      "question_order": 5,
      "question_text": "Has this country published an EITI report?",
      "status": "assigned",
      "researcher_justification": "<p>NA</p>",
      "researcher_score_letter": "a",
      "reviewer_justification": "",
      "reviewer_score_letter": "",
      "final_score_letter": "",
      "external_answer_letter": "",
      "external_justification": "",
      "external_comment": "",
      "researcher_score_history_date1": "2016-10-06T09:23:59.698Z",
      "researcher_score_history_order1": 1,
      "researcher_score_history_score_letter1": "a",
      "researcher_score_history_justification1": "<p>NA</p>",
      "researcher_score_history_date2": "2016-10-06T09:31:28.347Z",
      "researcher_score_history_order2": 1,
      "researcher_score_history_score_letter2": "a",
      "researcher_score_history_justification2": "<p>NA</p>",
      "reviewer_score_history_date1": "2016-10-06T09:35:14.880Z",
      "reviewer_score_history_order1": 1,
      "reviewer_score_history_score_letter1": "a",
      "reviewer_score_history_justification1": "<p>NA</p>"
    }
  ],
  "header": [
    "answer_ID",
    "question_order",
    "question_text",
    "status",
    "researcher_score_justification",
    "researcher_score_letter",
    "reviewer_score_justification",
    "reviewer_score_letter",
    "final_score_letter",
    "external_answer_letter",
    "external_justification",
    "external_comment",
    "researcher_score_history_date1",
    "researcher_score_history_order1",
    "researcher_score_history_score_letter1",
    "researcher_score_history_justification1",
    "researcher_score_history_date2",
    "researcher_score_history_order2",
    "researcher_score_history_score_letter2",
    "researcher_score_history_justification2",
    "reviewer_score_history_date1",
    "reviewer_score_history_order1",
    "reviewer_score_history_score_letter1",
    "reviewer_score_history_justification1"
  ]
}
```

## Format

* `data` is an array of answers
* `header` is an array of the column names. It is used to generate CSV files.

### Answer Item

For the items

* `researcher_score_history_dateN`
* `researcher_score_history_orderN`
* `researcher_score_history_score_letterN`
* `researcher_score_history_justificationN`

and

* `reviewer_score_history_dateN`
* `reviewer_score_history_orderN`
* `reviewer_score_history_score_letterN`
* `reviewer_score_history_justificationN`

the `N` can be arbitrary (starts from 1) depending on the answer data.

If no researcher score or reviewer score is provided the corresponding fields will be skipped.

If no justification provided with the score the corresponding `justification` field will be skipped.