```space-lua
-- priority: 10
local function readOnlyType(type)
  return {
    type = type,
    readOnly = true
  }
end

tag.define {
  name = "resource",
  icon = "unlink",
  schema = {
    type = "object",
    additionalProperties = true,
    properties = {
      ref = readOnlyType("string"),
      tag = readOnlyType("string"),
      tags = schema.tags(),
      name = schema.string(),
      displayName = schema.nullable("string"),
      created = readOnlyType("string"),
      contentType = readOnlyType("string"),
      size = readOnlyType("number"),
      lastModified = readOnlyType("string"),
    },
  },
}
```