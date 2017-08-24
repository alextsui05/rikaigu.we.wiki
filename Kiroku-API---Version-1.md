# Authentication

The API uses token-based authentication. All requests should specify the `Authentication` header with the value `Token token=api_key_goes_here`.


# Context API

## Record a Context

```
POST /api/v1/contexts
```

### Input
```
{
  "lookup": "ことば",                   // word to lookup
  "hint": "言葉",                    // string to disambiguate lookup
  "context": {
    "content": "この言葉の読み方は？", // context where the lookup appears in
    "url": "http://www.example.com"  // url where the content appears
  }
}
```

### Output
```
{
  "context": {
    "id": 1,
    "content": "この言葉の読み方は？",
    "url": "http://www.example.com",
    "word": {
      "word": "言葉；詞|U,辞|U#0",
      "reading": "ことば；けとば|U",
      "meaning": "(n) (1) language/dialect/(2) word/words/phrase/term/expression/remark/(3) speech/(manner of) speaking"
    }
  }
}
```

2017-8-24 Added optional `hint` parameter.