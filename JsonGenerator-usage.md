```java
gen.writeStartObject();
    gen.writeArrayFieldStart("fieldName");
        gen.writeString("test");
        gen.writeStartObject();
            gen.writeBooleanField("name1", false);
        gen.writeEndObject();
    gen.writeEndArray();
gen.writeEndObject();
```
```json
{
    "fieldName": [
        "test",
        {
            "name1": false
        }
    ]
}
```

[FasterXML/jackson](https://github.com/FasterXML/jackson)