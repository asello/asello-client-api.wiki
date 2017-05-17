# Request

Example:
```javascript
{
    "id": 1234,
    "reason": "Meine Begründung",
    "internal_note": "Meine interne Notiz",
    "print": true,
    "printer": ""
}
```

Name|Type|Example|
---|---|---|
id (required)|```Number (long)```|```1234```|
reason|```String```|```"Meine Begründung"```|
internal_note|```String```|```"Meine interne Notiz"```|
print|```Boolean```|```true```|
printer|```String```|```Canon XXXXX```|

**Note:** internal_note or reason is required

# Response

Example:
```javascript
{
    id: 1234,
    number: "R0000001",
    status: "created"
}
```

Name|Type|Example|
---|---|---|
id|```Number (long)```|```1235```|
number|```String```|```"R00002"```|
status|```String("created", "canceled"```|```"created```|

**Note:** the result contains the number of the cancelation invoice