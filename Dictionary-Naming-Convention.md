### When value does NOT belong to the key:

Dictionary<string, MethodInfo> MethodsByName;

### When value belongs to the key:

Dictionary<IList, int> ListLengths;

### When value belongs to the key and the value is a collection:

Dictionary<Type, IReadOnlyCollection<MemberInfo>> FieldsAndPropertiesOfTypes;

Dictionary<Type, ReadOnlyCollection<Type>> DescendingInheritanceChainsOfTypes;

---
These rules were first established during this task: https://ateshe.atlassian.net/browse/TS-345