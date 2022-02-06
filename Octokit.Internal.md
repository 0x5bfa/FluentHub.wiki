## `ApiResponse<T>`

Wrapper for a response from the API
```csharp
public class Octokit.Internal.ApiResponse<T>
    : IApiResponse<T>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `T` | Body | The payload of the response | 
| `IResponse` | HttpResponse | The context of the response | 


## `HttpClientAdapter`

Generic Http client. Useful for those who want to swap out System.Net.HttpClient with something else.
```csharp
public class Octokit.Internal.HttpClientAdapter
    : IHttpClient, IDisposable

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `HttpRequestMessage` | BuildRequestMessage(`IRequest` request) |  | 
| `Task<IResponse>` | BuildResponse(`HttpResponseMessage` responseMessage) |  | 
| `void` | Dispose() |  | 
| `void` | Dispose(`Boolean` disposing) |  | 
| `Task<IResponse>` | Send(`IRequest` request, `CancellationToken` cancellationToken) | Sends the specified request and returns a response. | 
| `Task<HttpResponseMessage>` | SendAsync(`HttpRequestMessage` request, `CancellationToken` cancellationToken) |  | 
| `void` | SetRequestTimeout(`TimeSpan` timeout) | Set the GitHub Api request timeout. | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | RedirectCountKey |  | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<HttpRequestMessage>` | CloneHttpRequestMessageAsync(`HttpRequestMessage` oldRequest) |  | 


## `HttpMessageHandlerFactory`

```csharp
public static class Octokit.Internal.HttpMessageHandlerFactory

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `HttpMessageHandler` | CreateDefault() |  | 
| `HttpMessageHandler` | CreateDefault(`IWebProxy` proxy) |  | 


## `IHttpClient`

Generic Http client. Useful for those who want to swap out System.Net.HttpClient with something else.
```csharp
public interface Octokit.Internal.IHttpClient
    : IDisposable

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<IResponse>` | Send(`IRequest` request, `CancellationToken` cancellationToken) | Sends the specified request and returns a response. | 
| `void` | SetRequestTimeout(`TimeSpan` timeout) | Set the GitHub API request timeout. | 


## `IJsonSerializer`

```csharp
public interface Octokit.Internal.IJsonSerializer

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `T` | Deserialize(`String` json) |  | 
| `String` | Serialize(`Object` item) |  | 


## `InMemoryCredentialStore`

Abstraction for interacting with credentials
```csharp
public class Octokit.Internal.InMemoryCredentialStore
    : ICredentialStore

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Credentials>` | GetCredentials() | Retrieve the credentials from the underlying store | 


## `IRequest`

```csharp
public interface Octokit.Internal.IRequest

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Uri` | BaseAddress |  | 
| `Object` | Body |  | 
| `String` | ContentType |  | 
| `Uri` | Endpoint |  | 
| `Dictionary<String, String>` | Headers |  | 
| `HttpMethod` | Method |  | 
| `Dictionary<String, String>` | Parameters |  | 
| `TimeSpan` | Timeout |  | 


## `JsonHttpPipeline`

Responsible for serializing the request and response as JSON and  adding the proper JSON response header.
```csharp
public class Octokit.Internal.JsonHttpPipeline

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IApiResponse<T>` | DeserializeResponse(`IResponse` response) |  | 
| `void` | SerializeRequest(`IRequest` request) |  | 


## `ParameterAttribute`

Indicate to the serializer that this property or value  has a different representation when being serialized to JSON
```csharp
public class Octokit.Internal.ParameterAttribute
    : Attribute, _Attribute

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Key | The key to use in place of the property's name | 
| `String` | Value | The name to use in place of the enum's value | 


## `ReadOnlyPagedCollection<T>`

```csharp
public class Octokit.Internal.ReadOnlyPagedCollection<T>
    : ReadOnlyCollection<T>, IList<T>, ICollection<T>, IEnumerable<T>, IEnumerable, IList, ICollection, IReadOnlyList<T>, IReadOnlyCollection<T>, IReadOnlyPagedCollection<T>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<IReadOnlyPagedCollection<T>>` | GetNextPage() |  | 


## `Request`

```csharp
public class Octokit.Internal.Request
    : IRequest

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Uri` | BaseAddress |  | 
| `Object` | Body |  | 
| `String` | ContentType |  | 
| `Uri` | Endpoint |  | 
| `Dictionary<String, String>` | Headers |  | 
| `HttpMethod` | Method |  | 
| `Dictionary<String, String>` | Parameters |  | 
| `TimeSpan` | Timeout |  | 


## `SearchResult<T>`

```csharp
public abstract class Octokit.Internal.SearchResult<T>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `Boolean` | IncompleteResults | True if the query timed out and it's possible that the results are incomplete. | 
| `IReadOnlyList<T>` | Items | The found items. Up to 100 per page. | 
| `Int32` | TotalCount | Total number of matching items. | 


## `SerializeNullAttribute`

Indicate to the serializer that this property or field  should be included, even when currently set to `null`
```csharp
public class Octokit.Internal.SerializeNullAttribute
    : Attribute, _Attribute

```

## `SimpleJsonSerializer`

```csharp
public class Octokit.Internal.SimpleJsonSerializer
    : IJsonSerializer

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `T` | Deserialize(`String` json) |  | 
| `String` | Serialize(`Object` item) |  | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Object` | DeserializeEnum(`String` value, `Type` type) |  | 
| `String` | SerializeEnum(`Enum` value) |  | 


