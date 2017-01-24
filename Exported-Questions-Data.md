It is used to get question data

# Request
## Sample
/api/raw-questions/10/1
## Format
`/api/raw-questions/:items-number-in-portion/:portion-index`

* `items-number-in-portion` is the maximal number of questions in the response
* `portion-index` is the index of the requested portion (starts from 1)

Note if the number of questions in the response is less than `items-number-in-portion` there no more questions available.

# Response
## Sample

```
{
  "data": [
    {
      "question_order": 6,
      "question_v": 3,
      "question_text": "If the country has published an EITI report, does it cover all topics in new standard?",
      "question_criteria_letter1": "a",
      "question_criteria_text1": "Covers all topics relevant within country context",
      "question_criteria_letter2": "b",
      "question_criteria_text2": "Only partials resource revenue reconciliation",
      "question_criteria_letter3": "c",
      "question_criteria_text3": "The country has not published an EITI report.",
      "question_criteria_letter4": "d",
      "question_criteria_text4": "Not applicable/Other. (Explain in 'comments' box.)",
      "last_modified_modified_date": "2016-10-06T06:57:11.871Z"
    }
  ],
  "header": [
    "question_order",
    "question_v",
    "question_text",
    "question_criteria_letter1",
    "question_criteria_text1",
    "question_criteria_letter2",
    "question_criteria_text2",
    "question_criteria_letter3",
    "question_criteria_text3",
    "question_criteria_letter4",
    "question_criteria_text4",
    "last_modified_modified_by",
    "last_modified_modified_date"
  ]
}
```

## Format

* `data` is an array of questions
* `header` is an array of the column names. It is used to generate CSV files.

### Question Item

For the items

* `question_criteria_letterN`
* `question_criteria_textN`

the `N` can be arbitrary (starts from 1) depending on the question data.

If no question criteria are set the corresponding fields will be skipped.