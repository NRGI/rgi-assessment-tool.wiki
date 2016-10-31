It is used to get list of documents by provided assessment id

# Request
## Sample
/api/public/documents/UZ-2016-MI
## Format
`/api/public/documents/:assessmentID`

# Response
## Sample

```
[
  {
    "_id": "580887d8612e69c635ef7007",
    "file_hash": "56864463d1585b8b001ae436f0e9b79a61d293a3",
    "mime_type": "application/pdf",
    "s3_url": "https://s3.amazonaws.com/undefined/56864463d1585b8b001ae436f0e9b79a61d293a3.pdf",
    "createdBy": "57f5f4fdd513e7d214aef675",
    "__v": 1,
    "publisher": "o'Really",
    "source": "http://document-source.com/doc.pdf",
    "title": "Test Doc",
    "type": "policy_document",
    "year": "1996",
    "status": "submitted",
    "creationDate": "2016-10-20T09:01:12.713Z",
    "last_modified": {
      "modified_by": "57f5f4fdd513e7d214aef675",
      "modified_date": "2016-10-26T02:01:32.960Z"
    },
    "users": ["57f5f4fdd513e7d214aef675"],
    "answers": ["UZ-2016-MI-001"],
    "questions": ["561fe604f004cd4715705420"],
    "assessments": ["UZ-2016-MI"],
    "editors": [
      {
        "first_name": "",
        "last_name": "",
        "_id": "58100e7ca9e394e6092c0e88"
      }
    ],
    "authors": [
      {
        "first_name": "Alex",
        "last_name": "Elgin",
        "_id": "58100e7ca9e394e6092c0e87"
      }
    ]
  }
]
```

## Format

### Document Item

`s3_url` is URL to the document file