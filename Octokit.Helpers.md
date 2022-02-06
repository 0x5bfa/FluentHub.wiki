## `ReferenceExtensions`

Represents operations to simplify working with references
```csharp
public static class Octokit.Helpers.ReferenceExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Reference>` | CreateBranch(this `IReferencesClient` referencesClient, `String` owner, `String` name, `String` branchName, `Reference` baseReference) | Creates a branch, based off the branch specified. | 
| `Task<Reference>` | CreateBranch(this `IReferencesClient` referencesClient, `String` owner, `String` name, `String` branchName) | Creates a branch, based off the branch specified. | 


## `SerializeAsBase64Attribute`

Attribute used to denote that a string property should be serialized as a base64 encoded string.
```csharp
public class Octokit.Helpers.SerializeAsBase64Attribute
    : Attribute, _Attribute

```

## `UnixTimestampExtensions`

Extensions for converting between different time representations
```csharp
public static class Octokit.Helpers.UnixTimestampExtensions

```

