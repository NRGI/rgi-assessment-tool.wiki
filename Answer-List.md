# Request
## Format
`/api/raw_answers/:items-number-in-portion/:portion-index`

* `items-number-in-portion` is the maximal number of answers in the response
* `portion-index` is the index of the requested portion (starts from 1)

Note if the number of answers in the response is less than `items-number-in-portion` there no more answers available.
## Sample
/api/raw_answers/10/1