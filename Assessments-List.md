It is used to get assessments list.

# Request
/api/public/assessments

# Response

```
[
  {
    "_id": "5800c7b7412f40b62190deab",
    "assessment_ID": "UZB-2016-MI",
    "ISO3": "UZB",
    "year": "2016",
    "version": "mining",
    "mineral": "Gold",
    "country": "Uzbekistan",
    "__v": 1,
    "edit_control": "57f5f4fdd513e7d214aef675",
    "researcher_ID": "57f5f4fdd513e7d214aef675",
    "last_modified": {
      "user": "57f5f4fdd513e7d214aef675",
      "date": "2016-11-02T04:19:58.206Z"
    },
    "researcher_start_date": {
      "user": "57f5f4fdd513e7d214aef675",
      "date": "2016-11-01T04:13:41.110Z"
    },
    "assignment_date": {
      "user": "57f5f4fdd513e7d214aef674",
      "date": "2016-11-01T04:12:29.053Z"
    },
    "created": {
      "created_by": "57f5f4fdd513e7d214aef674",
      "created_date": "2016-10-14T11:55:34.430Z"
    },
    "first_pass": true,
    "status": "trial_started",
    "interviewees": [],
    "documents": [],
    "ext_reviewer_ID": [],
    "supervisor_ID": ["57f5f4fdd513e7d214aef674"]
  }
]
```

Answers are linked an assessment record using the `assessment_ID` field.