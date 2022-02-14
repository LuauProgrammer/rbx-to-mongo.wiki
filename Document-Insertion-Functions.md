# ``:InsertOne``

Inserts **one** document with the specified fields & values. Usage is as follows:

```lua
Module:InsertOne({name = "Test"},"<DATA SOURCE>","<DATABASE","<COLLECTION>")
```

This function will return the object ID of the inserted document.

# ``:InsertMany``

Inserts **multiple** document with the specified fields & values. Usage is as follows:

```lua
Module:InsertOne({{name = "TestOne"},{name = "TestTwo"}},"<DATA SOURCE>","<DATABASE","<COLLECTION>")
```

This function will return the object ID of the inserted documents.

