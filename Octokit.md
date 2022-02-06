## `AbuseException`

Represents a subset of the HTTP 403 - Forbidden response returned from the API when the forbidden response is related to an abuse detection mechanism.  Contains the amount of seconds after which it's safe to retry the request.
```csharp
public class Octokit.AbuseException
    : ForbiddenException, ISerializable, _Exception

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Message |  | 
| `Nullable<Int32>` | RetryAfterSeconds |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | GetObjectData(`SerializationInfo` info, `StreamingContext` context) |  | 


## `AcceptHeaders`

```csharp
public static class Octokit.AcceptHeaders

```

Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ChecksApiPreview |  | 
| `String` | CommitReferenceSha1MediaType |  | 
| `String` | DeploymentApiPreview |  | 
| `String` | DeploymentStatusesPreview |  | 
| `String` | DraftPullRequestApiPreview |  | 
| `String` | GitHubAppsPreview |  | 
| `String` | IssueEventsApiPreview |  | 
| `String` | IssueTimelineApiPreview |  | 
| `String` | MigrationsApiPreview |  | 
| `String` | OAuthApplicationsPreview |  | 
| `String` | PreReceiveEnvironmentsPreview |  | 
| `String` | ProjectsApiPreview |  | 
| `String` | ProtectedBranchesRequiredApprovingApiPreview |  | 
| `String` | RawContentMediaType | Support for retrieving raw file content with the [Octokit.IConnection.GetRaw(System.Uri,System.Collections.Generic.IDictionary{System.String,System.String})](Octokit.IConnection.GetRaw(System.Uri,System.Collections.Generic.IDictionary{System.String,System#string})) method. | 
| `String` | ReactionsPreview |  | 
| `String` | StableVersion |  | 
| `String` | StableVersionHtml |  | 
| `String` | StableVersionJson |  | 
| `String` | StarCreationTimestamps |  | 
| `String` | VisibilityPreview |  | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Concat(`String[]` headers) | Combines multiple preview headers. GitHub API supports Accept header with multiple  values separated by comma. | 


## `AccessToken`

```csharp
public class Octokit.AccessToken

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `DateTimeOffset` | ExpiresAt | The expiration date | 
| `String` | Token | The access token | 


## `Account`

Base class for a GitHub account, most often either a [Octokit.User](Octokit#user) or [Octokit.Organization](Octokit#organization).
```csharp
public abstract class Octokit.Account

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | AvatarUrl | URL of the account's avatar. | 
| `String` | Bio | The account's bio. | 
| `String` | Blog | URL of the account's blog. | 
| `Nullable<Int32>` | Collaborators | Number of collaborators the account has. | 
| `String` | Company | Company the account works for. | 
| `DateTimeOffset` | CreatedAt | Date the account was created. | 
| `Nullable<Int32>` | DiskUsage | Amount of disk space the account is using. | 
| `String` | Email | The account's email. | 
| `Int32` | Followers | Number of followers the account has. | 
| `Int32` | Following | Number of other users the account is following. | 
| `Nullable<Boolean>` | Hireable | Indicates whether the account is currently hireable. | 
| `String` | HtmlUrl | The HTML URL for the account on github.com (or GitHub Enterprise). | 
| `Int32` | Id | The account's system-wide unique Id. | 
| `String` | Location | The account's geographic location. | 
| `String` | Login | The account's login. | 
| `String` | Name | The account's full name. | 
| `String` | NodeId | GraphQL Node Id | 
| `Int32` | OwnedPrivateRepos | Number of private repos owned by the account. | 
| `Plan` | Plan | Plan the account pays for. | 
| `Nullable<Int32>` | PrivateGists | Number of private gists the account has created. | 
| `Int32` | PublicGists | Number of public gists the account has created. | 
| `Int32` | PublicRepos | Number of public repos the account owns. | 
| `Int32` | TotalPrivateRepos | Total number of private repos the account owns. | 
| `Nullable<AccountType>` | Type | The type of account associated with this entity | 
| `String` | Url | The account's API URL. | 


## `AccountSearchType`

Account Type used to filter search result
```csharp
public enum Octokit.AccountSearchType
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | User | User account | 
| `1` | Org | Organization account | 


## `AccountType`

```csharp
public enum Octokit.AccountType
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | User | User account | 
| `1` | Organization | Organization account | 
| `2` | Bot | Bot account | 


## `ActivitiesClient`

A client for GitHub's Activity API.
```csharp
public class Octokit.ActivitiesClient
    : ApiClient, IActivitiesClient

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEventsClient` | Events | Client for the Events API | 
| `IFeedsClient` | Feeds | Client for the Feeds API | 
| `INotificationsClient` | Notifications | Client for the Notifications API | 
| `IStarredClient` | Starring | Client for the Starring API | 
| `IWatchedClient` | Watching | Client for the Watching API | 


## `Activity`

An entry in the activity event stream
```csharp
public class Octokit.Activity

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `User` | Actor | The user associated with the activity event. | 
| `DateTimeOffset` | CreatedAt | The date the activity event was created. | 
| `String` | DebuggerDisplay |  | 
| `String` | Id | The activity event Id. | 
| `Organization` | Org | The organization associated with the activity event. | 
| `ActivityPayload` | Payload | The payload associated with the activity event. | 
| `Boolean` | Public | Whether the activity event is public or not. | 
| `Repository` | Repo | The repository associated with the activity event. | 
| `String` | Type | The type of the activity. | 


## `ActivityPayload`

```csharp
public class Octokit.ActivityPayload

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `InstallationId` | Installation |  | 
| `Repository` | Repository |  | 
| `User` | Sender |  | 


## `AdditionsAndDeletions`

Represents lines added and deleted at a given point in time
```csharp
public class Octokit.AdditionsAndDeletions

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Additions | Lines added for the given day | 
| `String` | DebuggerDisplay |  | 
| `Int32` | Deletions | Lines deleted for the given day | 
| `DateTimeOffset` | Timestamp | Date of the recorded activity | 


## `AdminStats`

```csharp
public class Octokit.AdminStats

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `AdminStatsComments` | Comments |  | 
| `String` | DebuggerDisplay |  | 
| `AdminStatsGists` | Gists |  | 
| `AdminStatsHooks` | Hooks |  | 
| `AdminStatsIssues` | Issues |  | 
| `AdminStatsMilestones` | Milestones |  | 
| `AdminStatsOrgs` | Orgs |  | 
| `AdminStatsPages` | Pages |  | 
| `AdminStatsPulls` | Pulls |  | 
| `AdminStatsRepos` | Repos |  | 
| `AdminStatsUsers` | Users |  | 


## `AdminStatsComments`

```csharp
public class Octokit.AdminStatsComments

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `Int32` | TotalCommitComments |  | 
| `Int32` | TotalGistComments |  | 
| `Int32` | TotalIssueComments |  | 
| `Int32` | TotalPullRequestComments |  | 


## `AdminStatsGists`

```csharp
public class Octokit.AdminStatsGists

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `Int32` | PrivateGists |  | 
| `Int32` | PublicGists |  | 
| `Int32` | TotalGists |  | 


## `AdminStatsHooks`

```csharp
public class Octokit.AdminStatsHooks

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | ActiveHooks |  | 
| `String` | DebuggerDisplay |  | 
| `Int32` | InactiveHooks |  | 
| `Int32` | TotalHooks |  | 


## `AdminStatsIssues`

```csharp
public class Octokit.AdminStatsIssues

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | ClosedIssues |  | 
| `String` | DebuggerDisplay |  | 
| `Int32` | OpenIssues |  | 
| `Int32` | TotalIssues |  | 


## `AdminStatsMilestones`

```csharp
public class Octokit.AdminStatsMilestones

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | ClosedMilestones |  | 
| `String` | DebuggerDisplay |  | 
| `Int32` | OpenMilestones |  | 
| `Int32` | TotalMilestones |  | 


## `AdminStatsOrgs`

```csharp
public class Octokit.AdminStatsOrgs

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `Int32` | DisabledOrgs |  | 
| `Int32` | TotalOrgs |  | 
| `Int32` | TotalTeamMembers |  | 
| `Int32` | TotalTeams |  | 


## `AdminStatsPages`

```csharp
public class Octokit.AdminStatsPages

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `Int32` | TotalPages |  | 


## `AdminStatsPulls`

```csharp
public class Octokit.AdminStatsPulls

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `Int32` | MergeablePulls |  | 
| `Int32` | MergedPulls |  | 
| `Int32` | TotalPulls |  | 
| `Int32` | UnmergeablePulls |  | 


## `AdminStatsRepos`

```csharp
public class Octokit.AdminStatsRepos

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `Int32` | ForkRepos |  | 
| `Int32` | OrgRepos |  | 
| `Int32` | RootRepos |  | 
| `Int32` | TotalPushes |  | 
| `Int32` | TotalRepos |  | 
| `Int32` | TotalWikis |  | 


## `AdminStatsUsers`

```csharp
public class Octokit.AdminStatsUsers

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | AdminUsers |  | 
| `String` | DebuggerDisplay |  | 
| `Int32` | SuspendedUsers |  | 
| `Int32` | TotalUsers |  | 


## `ApiClient`

Base class for an API client.
```csharp
public abstract class Octokit.ApiClient

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IApiConnection` | ApiConnection | Gets the API client's connection. | 
| `IConnection` | Connection | Returns the underlying [Octokit.IConnection](Octokit#iconnection) used by the [Octokit.IApiConnection](Octokit#iapiconnection). This is useful  for requests that need to access the HTTP response and not just the response model. | 


## `ApiConnection`

A connection for making API requests against URI endpoints.  Provides type-friendly convenience methods that wrap [Octokit.IConnection](Octokit#iconnection) methods.
```csharp
public class Octokit.ApiConnection
    : IApiConnection

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IConnection` | Connection | The underlying connection. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task` | Delete(`Uri` uri) | Deletes the API object at the specified URI. | 
| `Task` | Delete(`Uri` uri, `String` twoFactorAuthenticationCode) | Deletes the API object at the specified URI. | 
| `Task` | Delete(`Uri` uri, `Object` data) | Deletes the API object at the specified URI. | 
| `Task` | Delete(`Uri` uri, `Object` data, `String` accepts) | Deletes the API object at the specified URI. | 
| `Task<T>` | Delete(`Uri` uri, `Object` data) | Deletes the API object at the specified URI. | 
| `Task<T>` | Delete(`Uri` uri, `String` accepts) | Deletes the API object at the specified URI. | 
| `Task<T>` | Delete(`Uri` uri, `Object` data, `String` accepts) | Deletes the API object at the specified URI. | 
| `Task<T>` | Get(`Uri` uri) | Gets the API resource at the specified URI. | 
| `Task<T>` | Get(`Uri` uri, `IDictionary<String, String>` parameters) | Gets the API resource at the specified URI. | 
| `Task<T>` | Get(`Uri` uri, `IDictionary<String, String>` parameters, `String` accepts) | Gets the API resource at the specified URI. | 
| `Task<IReadOnlyList<T>>` | GetAll(`Uri` uri) | Gets all API resources in the list at the specified URI. | 
| `Task<IReadOnlyList<T>>` | GetAll(`Uri` uri, `ApiOptions` options) | Gets all API resources in the list at the specified URI. | 
| `Task<IReadOnlyList<T>>` | GetAll(`Uri` uri, `IDictionary<String, String>` parameters) | Gets all API resources in the list at the specified URI. | 
| `Task<IReadOnlyList<T>>` | GetAll(`Uri` uri, `String` accepts) | Gets all API resources in the list at the specified URI. | 
| `Task<IReadOnlyList<T>>` | GetAll(`Uri` uri, `IDictionary<String, String>` parameters, `ApiOptions` options) | Gets all API resources in the list at the specified URI. | 
| `Task<IReadOnlyList<T>>` | GetAll(`Uri` uri, `IDictionary<String, String>` parameters, `String` accepts) | Gets all API resources in the list at the specified URI. | 
| `Task<IReadOnlyList<T>>` | GetAll(`Uri` uri, `IDictionary<String, String>` parameters, `String` accepts, `ApiOptions` options) | Gets all API resources in the list at the specified URI. | 
| `Task<String>` | GetHtml(`Uri` uri, `IDictionary<String, String>` parameters) | Gets the HTML content of the API resource at the specified URI. | 
| `Task<IReadOnlyList<T>>` | GetQueuedOperation(`Uri` uri, `CancellationToken` cancellationToken) | Executes a GET to the API object at the specified URI. This operation is appropriate for API calls which  queue long running calculations and return a collection of a resource.  It expects the API to respond with an initial 202 Accepted, and queries again until a 200 OK is received.  It returns an empty collection if it receives a 204 No Content response. | 
| `Task<Byte[]>` | GetRaw(`Uri` uri, `IDictionary<String, String>` parameters) | Gets the raw content of the API resource at the specified URI. | 
| `Task` | Patch(`Uri` uri) | Updates the API resource at the specified URI. | 
| `Task` | Patch(`Uri` uri, `String` accepts) | Updates the API resource at the specified URI. | 
| `Task<T>` | Patch(`Uri` uri, `Object` data) | Updates the API resource at the specified URI. | 
| `Task<T>` | Patch(`Uri` uri, `Object` data, `String` accepts) | Updates the API resource at the specified URI. | 
| `Task` | Post(`Uri` uri, `CancellationToken` cancellationToken = null) | Creates a new API resource in the list at the specified URI. | 
| `Task<T>` | Post(`Uri` uri, `CancellationToken` cancellationToken = null) | Creates a new API resource in the list at the specified URI. | 
| `Task<T>` | Post(`Uri` uri, `Object` data, `CancellationToken` cancellationToken = null) | Creates a new API resource in the list at the specified URI. | 
| `Task<T>` | Post(`Uri` uri, `Object` data, `String` accepts, `CancellationToken` cancellationToken = null) | Creates a new API resource in the list at the specified URI. | 
| `Task<T>` | Post(`Uri` uri, `Object` data, `String` accepts, `String` contentType, `CancellationToken` cancellationToken = null) | Creates a new API resource in the list at the specified URI. | 
| `Task<T>` | Post(`Uri` uri, `Object` data, `String` accepts, `String` contentType, `String` twoFactorAuthenticationCode, `CancellationToken` cancellationToken = null) | Creates a new API resource in the list at the specified URI. | 
| `Task<T>` | Post(`Uri` uri, `Object` data, `String` accepts, `String` contentType, `TimeSpan` timeout, `CancellationToken` cancellationToken = null) | Creates a new API resource in the list at the specified URI. | 
| `Task` | Put(`Uri` uri) | Creates or replaces the API resource at the specified URI | 
| `Task<T>` | Put(`Uri` uri, `Object` data) | Creates or replaces the API resource at the specified URI | 
| `Task<T>` | Put(`Uri` uri, `Object` data, `String` twoFactorAuthenticationCode) | Creates or replaces the API resource at the specified URI | 
| `Task<T>` | Put(`Uri` uri, `Object` data, `String` twoFactorAuthenticationCode, `String` accepts) | Creates or replaces the API resource at the specified URI | 


## `ApiError`

Error payload from the API response
```csharp
public class Octokit.ApiError

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | DocumentationUrl | URL to the documentation for this error. | 
| `IReadOnlyList<ApiErrorDetail>` | Errors | Additional details about the error | 
| `String` | Message | The error message | 


## `ApiErrorDetail`

```csharp
public class Octokit.ApiErrorDetail

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Code |  | 
| `String` | DebuggerDisplay |  | 
| `String` | Field |  | 
| `String` | Message |  | 
| `String` | Resource |  | 


## `ApiException`

Represents errors that occur from the GitHub API.
```csharp
public class Octokit.ApiException
    : Exception, ISerializable, _Exception

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `ApiError` | ApiError | The raw exception payload from the response | 
| `String` | ApiErrorMessageSafe | Get the inner error message from the API response | 
| `IResponse` | HttpResponse |  | 
| `String` | HttpResponseBodySafe | Get the inner http response body from the API response | 
| `String` | Message |  | 
| `HttpStatusCode` | StatusCode | The HTTP status code associated with the response | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | GetObjectData(`SerializationInfo` info, `StreamingContext` context) |  | 
| `String` | ToString() |  | 


## `ApiExtensions`

Extensions for working with the [Octokit.IApiConnection](Octokit#iapiconnection)
```csharp
public static class Octokit.ApiExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<IReadOnlyList<T>>` | GetAll(this `IApiConnection` connection, `Uri` uri) | Gets all API resources in the list at the specified URI. | 
| `Task<String>` | GetHtml(this `IApiConnection` connection, `Uri` uri) | Gets the HTML content of the API resource at the specified URI. | 
| `Task<IApiResponse<String>>` | GetHtml(this `IConnection` connection, `Uri` uri) | Gets the HTML content of the API resource at the specified URI. | 
| `Task<IApiResponse<T>>` | GetResponse(this `IConnection` connection, `Uri` uri) | Gets the API resource at the specified URI. | 
| `Task<IApiResponse<T>>` | GetResponse(this `IConnection` connection, `Uri` uri, `CancellationToken` cancellationToken) | Gets the API resource at the specified URI. | 
| `Boolean` | IsTrue(this `IResponse` response) | Returns true if the API call represents a true response, or false if it represents a false response.  Throws an exception if the HTTP status does not match either a true or false response. | 


## `ApiInfo`

Extra information returned as part of each API response.
```csharp
public class Octokit.ApiInfo

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IReadOnlyList<String>` | AcceptedOauthScopes | Oauth scopes accepted for this particular call. | 
| `String` | Etag | Etag | 
| `IReadOnlyDictionary<String, Uri>` | Links | Links to things like next/previous pages | 
| `IReadOnlyList<String>` | OauthScopes | Oauth scopes that were included in the token used to make the request. | 
| `RateLimit` | RateLimit | Information about the API rate limit | 
| `TimeSpan` | ServerTimeDifference | The best-effort time difference between the server and the client. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `ApiInfo` | Clone() | Allows you to clone ApiInfo | 


## `ApiInfoExtensions`

```csharp
public static class Octokit.ApiInfoExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Uri` | GetFirstPageUrl(this `ApiInfo` info) |  | 
| `Uri` | GetLastPageUrl(this `ApiInfo` info) |  | 
| `Uri` | GetNextPageUrl(this `ApiInfo` info) |  | 
| `Uri` | GetPreviousPageUrl(this `ApiInfo` info) |  | 


## `ApiOptions`

```csharp
public class Octokit.ApiOptions

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `Nullable<Int32>` | PageCount | Specify the number of pages to return | 
| `Nullable<Int32>` | PageSize | Specify the number of results to return for each page | 
| `Nullable<Int32>` | StartPage | Specify the start page for pagination actions | 


Static Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `ApiOptions` | None |  | 


## `ApiPagination`

Used to paginate through API response results.
```csharp
public class Octokit.ApiPagination
    : IApiPagination

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<IReadOnlyList<T>>` | GetAllPages(`Func<Task<IReadOnlyPagedCollection<T>>>` getFirstPage, `Uri` uri) |  | 


## `ApiUrls`

Class for retrieving GitHub API URLs
```csharp
public static class Octokit.ApiUrls

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Uri` | AccessTokens(`Int64` installationId) | Returns the `System.Uri` for creating a new installation token. | 
| `Uri` | AdminPreReceiveEnvironmentDownload(`Int64` environmentId) | Creates the `System.Uri` for pre-receive environment download status. | 
| `Uri` | AdminPreReceiveEnvironmentDownloadStatus(`Int64` environmentId) | Creates the `System.Uri` for pre-receive environment download status. | 
| `Uri` | AdminPreReceiveEnvironments() | Creates the `System.Uri` for pre-receive environments. | 
| `Uri` | AdminPreReceiveEnvironments(`Int64` environmentId) | Creates the `System.Uri` for pre-receive environments. | 
| `Uri` | AllOrganizations() | Returns the `System.Uri` that returns all of the organizations. | 
| `Uri` | AllOrganizations(`Int64` since) | Returns the `System.Uri` that returns all of the organizations. | 
| `Uri` | AllPublicRepositories() | Returns the `System.Uri` that returns all public repositories in  response to a GET request. | 
| `Uri` | AllPublicRepositories(`Int64` since) | Returns the `System.Uri` that returns all public repositories in  response to a GET request. | 
| `Uri` | App() | Returns the `System.Uri` that creates a github app. | 
| `Uri` | App(`String` slug) | Returns the `System.Uri` that creates a github app. | 
| `Uri` | ApplicationAuthorization(`String` clientId) |  | 
| `Uri` | Asset(`Int64` repositoryId, `Int32` id) | Returns the `System.Uri` that returns the assets specified by the asset id. | 
| `Uri` | Asset(`String` owner, `String` name, `Int32` id) | Returns the `System.Uri` that returns the assets specified by the asset id. | 
| `Uri` | Assignees(`Int64` repositoryId) | Returns the `System.Uri` that returns all of the assignees to which issues may be assigned. | 
| `Uri` | Assignees(`String` owner, `String` name) | Returns the `System.Uri` that returns all of the assignees to which issues may be assigned. | 
| `Uri` | Authorizations() | Returns the `System.Uri` that returns all of the authorizations for the currently logged in user. | 
| `Uri` | Authorizations(`Int32` id) | Returns the `System.Uri` that returns all of the authorizations for the currently logged in user. | 
| `Uri` | AuthorizationsForClient(`String` clientId) | Returns the `System.Uri` that returns all authorizations for a given client | 
| `Uri` | Blob(`Int64` repositoryId, `String` reference) | Returns the `System.Uri` for a specific blob. | 
| `Uri` | Blob(`String` owner, `String` name, `String` reference) | Returns the `System.Uri` for a specific blob. | 
| `Uri` | Blobs(`Int64` repositoryId) | Returns the `System.Uri` for a specific blob. | 
| `Uri` | Blobs(`String` owner, `String` name) | Returns the `System.Uri` for a specific blob. | 
| `Uri` | CheckAssignee(`Int64` repositoryId, `String` login) | Returns the `System.Uri` that returns a 204 if the login belongs to an assignee of the repository.  Otherwise returns a 404. | 
| `Uri` | CheckAssignee(`String` owner, `String` name, `String` login) | Returns the `System.Uri` that returns a 204 if the login belongs to an assignee of the repository.  Otherwise returns a 404. | 
| `Uri` | CheckMember(`String` org, `String` name) | Returns the `System.Uri` that returns a 204 if requester is an organization member and  the user is, publicly or privately a member of the organization.  Returns a 404 if the requester is an organization member and the user is not a member or  the requester is not an organization member and is inquiring about themselves.  Returns a 302 if the requester is not an organization member. | 
| `Uri` | CheckMemberPublic(`String` org, `String` name) | Returns the `System.Uri` that returns a 204 if the user is a public member of the  organization.  Otherwise returns a 404. | 
| `Uri` | CheckRun(`Int64` repositoryId, `Int64` id) | Returns the `System.Uri` that returns the specified check run. | 
| `Uri` | CheckRun(`String` owner, `String` repo, `Int64` id) | Returns the `System.Uri` that returns the specified check run. | 
| `Uri` | CheckRunAnnotations(`Int64` repositoryId, `Int64` checkRunId) | Returns the `System.Uri` that lists the annotations for the specified check run. | 
| `Uri` | CheckRunAnnotations(`String` owner, `String` repo, `Int64` checkRunId) | Returns the `System.Uri` that lists the annotations for the specified check run. | 
| `Uri` | CheckRuns(`Int64` repositoryId) | Returns the `System.Uri` that handles the check runs for the repository. | 
| `Uri` | CheckRuns(`String` owner, `String` repo) | Returns the `System.Uri` that handles the check runs for the repository. | 
| `Uri` | CheckRunsForCheckSuite(`Int64` repositoryId, `Int64` checkSuiteId) | Returns the `System.Uri` that lists the check runs for the specified reference. | 
| `Uri` | CheckRunsForCheckSuite(`String` owner, `String` repo, `Int64` checkSuiteId) | Returns the `System.Uri` that lists the check runs for the specified reference. | 
| `Uri` | CheckRunsForReference(`Int64` repositoryId, `String` reference) | Returns the `System.Uri` that lists the check runs for the specified reference. | 
| `Uri` | CheckRunsForReference(`String` owner, `String` repo, `String` reference) | Returns the `System.Uri` that lists the check runs for the specified reference. | 
| `Uri` | CheckSuite(`Int64` repositoryId, `Int64` id) | Returns the `System.Uri` that returns the specified check suite. | 
| `Uri` | CheckSuite(`String` owner, `String` repo, `Int64` id) | Returns the `System.Uri` that returns the specified check suite. | 
| `Uri` | CheckSuitePreferences(`Int64` repositoryId) | Returns the `System.Uri` that handles the check suite preferences for the repository. | 
| `Uri` | CheckSuitePreferences(`String` owner, `String` repo) | Returns the `System.Uri` that handles the check suite preferences for the repository. | 
| `Uri` | CheckSuiteRerequest(`Int64` repositoryId, `Int64` checkSuiteId) | Returns the `System.Uri` that handles the check suite requests for the repository. | 
| `Uri` | CheckSuiteRerequest(`String` owner, `String` repo, `Int64` checkSuiteId) | Returns the `System.Uri` that handles the check suite requests for the repository. | 
| `Uri` | CheckSuites(`Int64` repositoryId) | Returns the `System.Uri` that handles the check suites for the repository. | 
| `Uri` | CheckSuites(`String` owner, `String` repo) | Returns the `System.Uri` that handles the check suites for the repository. | 
| `Uri` | CheckSuitesForReference(`Int64` repositoryId, `String` reference) | Returns the `System.Uri` that lists the check suites for the specified reference. | 
| `Uri` | CheckSuitesForReference(`String` owner, `String` repo, `String` reference) | Returns the `System.Uri` that lists the check suites for the specified reference. | 
| `Uri` | CombinedCommitStatus(`Int64` repositoryId, `String` reference) | Returns the `System.Uri` that returns a combined view of commit statuses for the specified reference. | 
| `Uri` | CombinedCommitStatus(`String` owner, `String` name, `String` reference) | Returns the `System.Uri` that returns a combined view of commit statuses for the specified reference. | 
| `Uri` | Commit(`Int64` repositoryId, `String` reference) | Returns the `System.Uri` for the specified commit. | 
| `Uri` | Commit(`String` owner, `String` name, `String` reference) | Returns the `System.Uri` for the specified commit. | 
| `Uri` | CommitComment(`Int64` repositoryId, `Int32` number) | Returns the `System.Uri` for the specified comment. | 
| `Uri` | CommitComment(`String` owner, `String` name, `Int32` number) | Returns the `System.Uri` for the specified comment. | 
| `Uri` | CommitCommentReactions(`String` owner, `String` name, `Int32` number) | Returns the `System.Uri` for the reaction of a specified commit comment. | 
| `Uri` | CommitCommentReactions(`Int64` repositoryId, `Int32` number) | Returns the `System.Uri` for the reaction of a specified commit comment. | 
| `Uri` | CommitComments(`Int64` repositoryId, `String` sha) | Returns the `System.Uri` for the comments of a specified commit. | 
| `Uri` | CommitComments(`Int64` repositoryId) | Returns the `System.Uri` for the comments of a specified commit. | 
| `Uri` | CommitComments(`String` owner, `String` name, `String` sha) | Returns the `System.Uri` for the comments of a specified commit. | 
| `Uri` | CommitComments(`String` owner, `String` name) | Returns the `System.Uri` for the comments of a specified commit. | 
| `Uri` | CommitStatuses(`Int64` repositoryId, `String` reference) | Returns the `System.Uri` that lists the commit statuses for the specified reference. | 
| `Uri` | CommitStatuses(`String` owner, `String` name, `String` reference) | Returns the `System.Uri` that lists the commit statuses for the specified reference. | 
| `Uri` | CreateCommit(`Int64` repositoryId) | Returns the `System.Uri` for creating a commit object. | 
| `Uri` | CreateCommit(`String` owner, `String` name) | Returns the `System.Uri` for creating a commit object. | 
| `Uri` | CreateCommitStatus(`Int64` repositoryId, `String` reference) | Returns the `System.Uri` to use when creating a commit status for the specified reference. | 
| `Uri` | CreateCommitStatus(`String` owner, `String` name, `String` reference) | Returns the `System.Uri` to use when creating a commit status for the specified reference. | 
| `Uri` | CreateMerge(`Int64` repositoryId) | Returns the `System.Uri` for creating a merge object. | 
| `Uri` | CreateMerge(`String` owner, `String` name) | Returns the `System.Uri` for creating a merge object. | 
| `Uri` | CreateTag(`Int64` repositoryId) | Returns the `System.Uri` for creating a tag object. | 
| `Uri` | CreateTag(`String` owner, `String` name) | Returns the `System.Uri` for creating a tag object. | 
| `Uri` | Deployments(`Int64` repositoryId) | Returns the `System.Uri` for the Deployments API for the given repository. | 
| `Uri` | Deployments(`String` owner, `String` name) | Returns the `System.Uri` for the Deployments API for the given repository. | 
| `Uri` | DeploymentStatuses(`Int64` repositoryId, `Int32` deploymentId) | Returns the `System.Uri` for the Deployment Statuses API for the given deployment. | 
| `Uri` | DeploymentStatuses(`String` owner, `String` name, `Int32` deploymentId) | Returns the `System.Uri` for the Deployment Statuses API for the given deployment. | 
| `Uri` | Emails() | Returns the `System.Uri` that returns all of the email addresses for the currently logged in user. | 
| `Uri` | Emojis() | Returns the `System.Uri` that returns all emojis in  response to a GET request. | 
| `Uri` | EnterpriseAdminStatsAll() |  | 
| `Uri` | EnterpriseAdminStatsComments() |  | 
| `Uri` | EnterpriseAdminStatsGists() |  | 
| `Uri` | EnterpriseAdminStatsHooks() |  | 
| `Uri` | EnterpriseAdminStatsIssues() |  | 
| `Uri` | EnterpriseAdminStatsMilestones() |  | 
| `Uri` | EnterpriseAdminStatsOrgs() |  | 
| `Uri` | EnterpriseAdminStatsPages() |  | 
| `Uri` | EnterpriseAdminStatsPulls() |  | 
| `Uri` | EnterpriseAdminStatsRepos() |  | 
| `Uri` | EnterpriseAdminStatsUsers() |  | 
| `Uri` | EnterpriseLdapTeamMapping(`Int32` teamId) |  | 
| `Uri` | EnterpriseLdapTeamSync(`Int32` teamId) |  | 
| `Uri` | EnterpriseLdapUserMapping(`String` userName) |  | 
| `Uri` | EnterpriseLdapUserSync(`String` userName) |  | 
| `Uri` | EnterpriseLicense() |  | 
| `Uri` | EnterpriseManagementConsoleMaintenance(`String` managementConsolePassword, `Uri` baseAddress) |  | 
| `Uri` | EnterpriseMigrationArchive(`String` org, `Int32` id) |  | 
| `Uri` | EnterpriseMigrationById(`String` org, `Int32` id) |  | 
| `Uri` | EnterpriseMigrations(`String` org) |  | 
| `Uri` | EnterpriseMigrationUnlockRepository(`String` org, `Int32` id, `String` repo) |  | 
| `Uri` | EnterpriseOrganization() |  | 
| `Uri` | EnterpriseSearchIndexing() |  | 
| `Uri` | Events(`Int64` repositoryId) | Returns the `System.Uri` that returns the issue/pull request event and issue info for the specified repository. | 
| `Uri` | Events() | Returns the `System.Uri` that returns the issue/pull request event and issue info for the specified repository. | 
| `Uri` | Events(`String` owner, `String` name) | Returns the `System.Uri` that returns the issue/pull request event and issue info for the specified repository. | 
| `Uri` | Feeds() | Returns the `System.Uri` that returns the feeds available to the authenticating user. | 
| `Uri` | Followers() | Creates the relative `System.Uri` for retrieving the  current users followers | 
| `Uri` | Followers(`String` login) | Creates the relative `System.Uri` for retrieving the  current users followers | 
| `Uri` | Following() | Creates the relative `System.Uri` for retrieving the users the current user follows | 
| `Uri` | Following(`String` login) | Creates the relative `System.Uri` for retrieving the users the current user follows | 
| `Uri` | ForkGist(`String` id) | Returns the `System.Uri` for the forks for the specified gist. | 
| `Uri` | Gist() | Returns the `System.Uri` that returns the list of public gists. | 
| `Uri` | Gist(`String` id) | Returns the `System.Uri` that returns the list of public gists. | 
| `Uri` | GistComment(`String` gistId, `Int32` commentId) | Returns the `System.Uri` for a specific comment for the specified commit. | 
| `Uri` | GistComments(`String` gistId) | Returns the `System.Uri` for the comments for the specified gist. | 
| `Uri` | GistCommits(`String` id) | Returns the `System.Uri` for the commits for the specified gist. | 
| `Uri` | GitIgnoreTemplates() | Returns the `System.Uri` that returns all git ignore templates in  response to a GET request. | 
| `Uri` | GitIgnoreTemplates(`String` templateName) | Returns the `System.Uri` that returns all git ignore templates in  response to a GET request. | 
| `Uri` | GpgKeys() | Returns the `System.Uri` that returns all the GPG Keys for the authenticated user. | 
| `Uri` | GpgKeys(`Int32` id) | Returns the `System.Uri` that returns all the GPG Keys for the authenticated user. | 
| `Uri` | Installation(`Int64` installationId) | Returns the `System.Uri` that returns a single installation of the authenticated application. | 
| `Uri` | InstallationRepositories() | Returns the `System.Uri` that returns all the repositories | 
| `Uri` | Installations() | Returns the `System.Uri` that returns all the installations of the authenticated application. | 
| `Uri` | IsFollowing(`String` following) | Creates the relative `System.Uri` for checking is the current user is following  another user | 
| `Uri` | IsFollowing(`String` login, `String` following) | Creates the relative `System.Uri` for checking is the current user is following  another user | 
| `Uri` | Issue(`Int64` repositoryId, `Int32` number) | Returns the `System.Uri` for the specified issue. | 
| `Uri` | Issue(`String` owner, `String` name, `Int32` number) | Returns the `System.Uri` for the specified issue. | 
| `Uri` | IssueAssignees(`String` owner, `String` name, `Int32` number) | Returns the `System.Uri` to add and remove assignees for an issue. | 
| `Uri` | IssueComment(`Int64` repositoryId, `Int32` id) | Returns the `System.Uri` for the specified comment. | 
| `Uri` | IssueComment(`String` owner, `String` name, `Int32` id) | Returns the `System.Uri` for the specified comment. | 
| `Uri` | IssueCommentReactions(`String` owner, `String` name, `Int32` number) | Returns the `System.Uri` for the reaction of a specified issue comment. | 
| `Uri` | IssueCommentReactions(`Int64` repositoryId, `Int32` number) | Returns the `System.Uri` for the reaction of a specified issue comment. | 
| `Uri` | IssueComments(`Int64` repositoryId) | Returns the `System.Uri` for the comments for all issues in a specific repo. | 
| `Uri` | IssueComments(`Int64` repositoryId, `Int32` number) | Returns the `System.Uri` for the comments for all issues in a specific repo. | 
| `Uri` | IssueComments(`String` owner, `String` name) | Returns the `System.Uri` for the comments for all issues in a specific repo. | 
| `Uri` | IssueComments(`String` owner, `String` name, `Int32` number) | Returns the `System.Uri` for the comments for all issues in a specific repo. | 
| `Uri` | IssueLabel(`Int64` repositoryId, `Int32` number, `String` labelName) | Returns the `System.Uri` that returns the named label for the specified issue. | 
| `Uri` | IssueLabel(`String` owner, `String` name, `Int32` number, `String` labelName) | Returns the `System.Uri` that returns the named label for the specified issue. | 
| `Uri` | IssueLabels(`Int64` repositoryId, `Int32` number) | Returns the `System.Uri` that returns all of the labels for the specified issue. | 
| `Uri` | IssueLabels(`String` owner, `String` name, `Int32` number) | Returns the `System.Uri` that returns all of the labels for the specified issue. | 
| `Uri` | IssueLock(`Int64` repositoryId, `Int32` number) | Returns the `System.Uri` for the specified issue to be locked/unlocked. | 
| `Uri` | IssueLock(`String` owner, `String` name, `Int32` number) | Returns the `System.Uri` for the specified issue to be locked/unlocked. | 
| `Uri` | IssueReactions(`String` owner, `String` name, `Int32` number) | Returns the `System.Uri` for the reaction of a specified issue. | 
| `Uri` | IssueReactions(`Int64` repositoryId, `Int32` number) | Returns the `System.Uri` for the reaction of a specified issue. | 
| `Uri` | Issues(`Int64` repositoryId) | Returns the `System.Uri` that returns all of the issues  across all the authenticated user’s visible  repositories including owned repositories, member repositories, and organization repositories: | 
| `Uri` | Issues() | Returns the `System.Uri` that returns all of the issues  across all the authenticated user’s visible  repositories including owned repositories, member repositories, and organization repositories: | 
| `Uri` | Issues(`String` owner, `String` name) | Returns the `System.Uri` that returns all of the issues  across all the authenticated user’s visible  repositories including owned repositories, member repositories, and organization repositories: | 
| `Uri` | Issues(`String` organization) | Returns the `System.Uri` that returns all of the issues  across all the authenticated user’s visible  repositories including owned repositories, member repositories, and organization repositories: | 
| `Uri` | IssuesEvent(`Int64` repositoryId, `Int64` id) | Returns the `System.Uri` that returns the issue/pull request event and issue info for the specified event. | 
| `Uri` | IssuesEvent(`String` owner, `String` name, `Int64` id) | Returns the `System.Uri` that returns the issue/pull request event and issue info for the specified event. | 
| `Uri` | IssuesEvents(`Int64` repositoryId, `Int32` number) | Returns the `System.Uri` that returns the issue/pull request event info for the specified issue. | 
| `Uri` | IssuesEvents(`Int64` repositoryId) | Returns the `System.Uri` that returns the issue/pull request event info for the specified issue. | 
| `Uri` | IssuesEvents(`String` owner, `String` name, `Int32` number) | Returns the `System.Uri` that returns the issue/pull request event info for the specified issue. | 
| `Uri` | IssuesEvents(`String` owner, `String` name) | Returns the `System.Uri` that returns the issue/pull request event info for the specified issue. | 
| `Uri` | IssuesForOwnedAndMember() | Returns the `System.Uri` that returns all of the issues across owned and member repositories for the  authenticated user: | 
| `Uri` | IssueTimeline(`String` owner, `String` repo, `Int32` number) | Returns the `System.Uri` for the timeline of a specified issue. | 
| `Uri` | IssueTimeline(`Int64` repositoryId, `Int32` number) | Returns the `System.Uri` for the timeline of a specified issue. | 
| `Uri` | Keys() | Returns the `System.Uri` to retrieve keys for the current user. | 
| `Uri` | Keys(`String` userName) | Returns the `System.Uri` to retrieve keys for the current user. | 
| `Uri` | Keys(`Int32` id) | Returns the `System.Uri` to retrieve keys for the current user. | 
| `Uri` | Label(`Int64` repositoryId, `String` labelName) | Returns the `System.Uri` that returns the specified label. | 
| `Uri` | Label(`String` owner, `String` name, `String` labelName) | Returns the `System.Uri` that returns the specified label. | 
| `Uri` | Labels(`Int64` repositoryId) | Returns the `System.Uri` that returns all of the labels for the specified repository. | 
| `Uri` | Labels(`String` owner, `String` name) | Returns the `System.Uri` that returns all of the labels for the specified repository. | 
| `Uri` | LatestRelease(`Int64` repositoryId) | Returns the `System.Uri` that returns the latest release for the specified repository | 
| `Uri` | LatestRelease(`String` owner, `String` name) | Returns the `System.Uri` that returns the latest release for the specified repository | 
| `Uri` | Licenses() | Returns the `System.Uri` that returns all licenses in  response to a GET request. | 
| `Uri` | Licenses(`String` key) | Returns the `System.Uri` that returns all licenses in  response to a GET request. | 
| `Uri` | Markdown() | Returns the `System.Uri` that returns rendered markdown in  response to a POST request. | 
| `Uri` | Members(`String` org) | Returns the `System.Uri` that returns all of the members of the organization | 
| `Uri` | Members(`String` org, `OrganizationMembersFilter` filter) | Returns the `System.Uri` that returns all of the members of the organization | 
| `Uri` | Members(`String` org, `OrganizationMembersRole` role) | Returns the `System.Uri` that returns all of the members of the organization | 
| `Uri` | Members(`String` org, `OrganizationMembersFilter` filter, `OrganizationMembersRole` role) | Returns the `System.Uri` that returns all of the members of the organization | 
| `Uri` | MergePullRequest(`Int64` repositoryId, `Int32` number) | Returns the `System.Uri` that returns the pull request merge state. | 
| `Uri` | MergePullRequest(`String` owner, `String` name, `Int32` number) | Returns the `System.Uri` that returns the pull request merge state. | 
| `Uri` | Meta() | Returns the `System.Uri` that returns meta in  response to a GET request. | 
| `Uri` | Milestone(`Int64` repositoryId, `Int32` number) | Returns the `System.Uri` that returns the specified milestone. | 
| `Uri` | Milestone(`String` owner, `String` name, `Int32` number) | Returns the `System.Uri` that returns the specified milestone. | 
| `Uri` | MilestoneLabels(`Int64` repositoryId, `Int32` number) | Returns the `System.Uri` that returns all of the labels for all issues in the specified milestone. | 
| `Uri` | MilestoneLabels(`String` owner, `String` name, `Int32` number) | Returns the `System.Uri` that returns all of the labels for all issues in the specified milestone. | 
| `Uri` | Milestones(`Int64` repositoryId) | Returns the `System.Uri` that returns all of the milestones for the specified repository. | 
| `Uri` | Milestones(`String` owner, `String` name) | Returns the `System.Uri` that returns all of the milestones for the specified repository. | 
| `Uri` | NetworkEvents(`String` owner, `String` name) | Returns the `System.Uri` for the network of repositories. | 
| `Uri` | Notification(`Int32` id) | Returns the `System.Uri` for the specified notification. | 
| `Uri` | Notifications(`Int64` repositoryId) | Returns the `System.Uri` that returns all of the notifications for the currently logged in user. | 
| `Uri` | Notifications() | Returns the `System.Uri` that returns all of the notifications for the currently logged in user. | 
| `Uri` | Notifications(`String` owner, `String` name) | Returns the `System.Uri` that returns all of the notifications for the currently logged in user. | 
| `Uri` | NotificationSubscription(`Int32` id) | Returns the `System.Uri` for the specified notification's subscription status. | 
| `Uri` | OauthAccessToken() | Creates the relative `System.Uri` to request an OAuth access token. | 
| `Uri` | OauthAuthorize() | Creates the relative `System.Uri` for initiating the OAuth Web login Flow | 
| `Uri` | Organization(`String` organizationName) | Returns the `System.Uri` that returns the organization for the specified organization name | 
| `Uri` | OrganizationEvents(`String` organization) | Returns the `System.Uri` for the organization. | 
| `Uri` | OrganizationEvents(`String` user, `String` organization) | Returns the `System.Uri` for the organization. | 
| `Uri` | OrganizationHookById(`String` org, `Int32` hookId) | Returns the `System.Uri` that gets the organization hook for the specified reference. | 
| `Uri` | OrganizationHookPing(`String` org, `Int32` hookId) | Returns the `System.Uri` that can ping a specified organization hook | 
| `Uri` | OrganizationHooks(`String` org) | Returns the `System.Uri` that lists the organization hooks for the specified reference. | 
| `Uri` | OrganizationInstallation(`String` organization) | Returns the `System.Uri` that returns the organization's installation information. | 
| `Uri` | OrganizationMember(`String` org, `String` user) | Returns the `System.Uri` that returns member of organization | 
| `Uri` | OrganizationMembership(`String` org, `String` name) | Returns the `System.Uri` that returns a 204 if the user is publicizing, or concealing  their membership in an organization. | 
| `Uri` | OrganizationMemberships(`String` org, `String` name) | Returns the `System.Uri` for the organization memberships | 
| `Uri` | OrganizationPendingInvititations(`String` org) | Returns the `System.Uri` for the organizations pending invitations | 
| `Uri` | OrganizationProjects(`String` organization) | Returns the `System.Uri` for the specified organization projects. | 
| `Uri` | OrganizationRepositories(`String` organization) | Returns the `System.Uri` that returns all of the repositories for the specified organization in  response to a GET request. A POST to this URL creates a new repository for the organization. | 
| `Uri` | OrganizationTeams(`String` organization) | returns the `System.Uri` for org teams  use for both Get and Create methods | 
| `Uri` | OutsideCollaborator(`String` org, `String` user) |  | 
| `Uri` | OutsideCollaborators(`String` org) | Returns the `System.Uri` that returns all of the outside collaborators of the organization | 
| `Uri` | OutsideCollaborators(`String` org, `OrganizationMembersFilter` filter) | Returns the `System.Uri` that returns all of the outside collaborators of the organization | 
| `Uri` | PerformedEvents(`String` user) | Returns the `System.Uri` for events performed by a user. | 
| `Uri` | PerformedEvents(`String` user, `Boolean` isPublic) | Returns the `System.Uri` for events performed by a user. | 
| `Uri` | Project(`Int32` id) | Returns the `System.Uri` for a project. | 
| `Uri` | ProjectCard(`Int32` id) | Returns the `System.Uri` for project cards. | 
| `Uri` | ProjectCardMove(`Int32` id) | Returns the `System.Uri` to move a project card. | 
| `Uri` | ProjectCards(`Int32` columnId) | Returns the `System.Uri` for project cards. | 
| `Uri` | ProjectColumn(`Int32` id) | Returns the `System.Uri` for project columns. | 
| `Uri` | ProjectColumnMove(`Int32` id) | Returns the `System.Uri` to move a project column. | 
| `Uri` | ProjectColumns(`Int32` projectId) | Returns the `System.Uri` for a specific project column. | 
| `Uri` | PublicGists() | Returns the `System.Uri` for all public gists. | 
| `Uri` | PublicMembers(`String` org) | Returns the `System.Uri` that returns all of the public members of the organization | 
| `Uri` | PullRequest(`Int64` repositoryId, `Int32` number) | Returns the `System.Uri` that returns the specified pull request. | 
| `Uri` | PullRequest(`String` owner, `String` name, `Int32` number) | Returns the `System.Uri` that returns the specified pull request. | 
| `Uri` | PullRequestCommits(`Int64` repositoryId, `Int32` number) | Returns the `System.Uri` that returns the commits on a pull request. | 
| `Uri` | PullRequestCommits(`String` owner, `String` name, `Int32` number) | Returns the `System.Uri` that returns the commits on a pull request. | 
| `Uri` | PullRequestFiles(`Int64` repositoryId, `Int32` number) | Returns the `System.Uri` that returns the files on a pull request. | 
| `Uri` | PullRequestFiles(`String` owner, `String` name, `Int32` number) | Returns the `System.Uri` that returns the files on a pull request. | 
| `Uri` | PullRequestReview(`String` owner, `String` name, `Int32` number, `Int64` reviewId) | Returns the `System.Uri` for the specified pull request review. | 
| `Uri` | PullRequestReview(`Int64` repositoryId, `Int32` number, `Int64` reviewId) | Returns the `System.Uri` for the specified pull request review. | 
| `Uri` | PullRequestReviewComment(`Int64` repositoryId, `Int32` number) | Returns the `System.Uri` for the specified pull request review comment. | 
| `Uri` | PullRequestReviewComment(`String` owner, `String` name, `Int32` number) | Returns the `System.Uri` for the specified pull request review comment. | 
| `Uri` | PullRequestReviewCommentReaction(`String` owner, `String` name, `Int32` number) | Returns the `System.Uri` for the reaction of a specified pull request review comment. | 
| `Uri` | PullRequestReviewCommentReaction(`Int64` repositoryId, `Int32` number) | Returns the `System.Uri` for the reaction of a specified pull request review comment. | 
| `Uri` | PullRequestReviewComments(`Int64` repositoryId, `Int32` number) | Returns the `System.Uri` for the comments of a specified pull request review. | 
| `Uri` | PullRequestReviewComments(`String` owner, `String` name, `Int32` number) | Returns the `System.Uri` for the comments of a specified pull request review. | 
| `Uri` | PullRequestReviewComments(`Int64` repositoryId, `Int32` number, `Int64` reviewId) | Returns the `System.Uri` for the comments of a specified pull request review. | 
| `Uri` | PullRequestReviewComments(`String` owner, `String` name, `Int32` number, `Int64` reviewId) | Returns the `System.Uri` for the comments of a specified pull request review. | 
| `Uri` | PullRequestReviewCommentsRepository(`Int64` repositoryId) | Returns the `System.Uri` for the pull request review comments on a specified repository. | 
| `Uri` | PullRequestReviewCommentsRepository(`String` owner, `String` name) | Returns the `System.Uri` for the pull request review comments on a specified repository. | 
| `Uri` | PullRequestReviewDismissal(`Int64` repositoryId, `Int32` number, `Int64` reviewId) | Returns the `System.Uri` for dismissing a specified pull request review | 
| `Uri` | PullRequestReviewDismissal(`String` owner, `String` name, `Int32` number, `Int64` reviewId) | Returns the `System.Uri` for dismissing a specified pull request review | 
| `Uri` | PullRequestReviewRequests(`String` owner, `String` repo, `Int32` number) | Returns the `System.Uri` for pull request review requests. | 
| `Uri` | PullRequestReviewRequests(`Int64` repositoryId, `Int32` number) | Returns the `System.Uri` for pull request review requests. | 
| `Uri` | PullRequestReviews(`Int64` repositoryId, `Int32` number) | Returns the `System.Uri` for the reviews opf a specified pull request | 
| `Uri` | PullRequestReviews(`String` owner, `String` name, `Int32` number) | Returns the `System.Uri` for the reviews opf a specified pull request | 
| `Uri` | PullRequestReviewSubmit(`Int64` repositoryId, `Int32` number, `Int64` reviewId) | Returns the `System.Uri` for submitting a pull request review | 
| `Uri` | PullRequestReviewSubmit(`String` owner, `String` name, `Int32` number, `Int64` reviewId) | Returns the `System.Uri` for submitting a pull request review | 
| `Uri` | PullRequests(`Int64` repositoryId) | Returns the `System.Uri` that lists the pull requests for a repository. | 
| `Uri` | PullRequests(`String` owner, `String` name) | Returns the `System.Uri` that lists the pull requests for a repository. | 
| `Uri` | RateLimit() | Returns the `System.Uri` that returns rate limit in  response to a GET request. | 
| `Uri` | RawMarkdown() | Returns the `System.Uri` that returns rendered markdown in  response to a POST request. | 
| `Uri` | Reactions(`Int32` number) | Returns the `System.Uri` for deleting a reaction. | 
| `Uri` | ReceivedEvents(`String` user) | Returns the `System.Uri` for the received events for a user. | 
| `Uri` | ReceivedEvents(`String` user, `Boolean` isPublic) | Returns the `System.Uri` for the received events for a user. | 
| `Uri` | Reference(`Int64` repositoryId) | Returns the `System.Uri` for the specified reference. | 
| `Uri` | Reference(`Int64` repositoryId, `String` referenceName) | Returns the `System.Uri` for the specified reference. | 
| `Uri` | Reference(`String` owner, `String` name) | Returns the `System.Uri` for the specified reference. | 
| `Uri` | Reference(`String` owner, `String` name, `String` referenceName) | Returns the `System.Uri` for the specified reference. | 
| `Uri` | ReleaseAssets(`Int64` repositoryId, `Int32` id) | Returns the `System.Uri` that returns all the assets for the specified release for the specified repository. | 
| `Uri` | ReleaseAssets(`String` owner, `String` name, `Int32` id) | Returns the `System.Uri` that returns all the assets for the specified release for the specified repository. | 
| `Uri` | Releases(`Int64` repositoryId) | Returns the `System.Uri` that returns all of the releases for the specified repository. | 
| `Uri` | Releases(`Int64` repositoryId, `Int32` id) | Returns the `System.Uri` that returns all of the releases for the specified repository. | 
| `Uri` | Releases(`Int64` repositoryId, `String` tag) | Returns the `System.Uri` that returns all of the releases for the specified repository. | 
| `Uri` | Releases(`String` owner, `String` name) | Returns the `System.Uri` that returns all of the releases for the specified repository. | 
| `Uri` | Releases(`String` owner, `String` name, `Int32` id) | Returns the `System.Uri` that returns all of the releases for the specified repository. | 
| `Uri` | Releases(`String` owner, `String` name, `String` tag) | Returns the `System.Uri` that returns all of the releases for the specified repository. | 
| `Uri` | RepoBranch(`Int64` repositoryId, `String` branchName) | Returns the `System.Uri` for a repository branch. | 
| `Uri` | RepoBranch(`String` owner, `String` name, `String` branchName) | Returns the `System.Uri` for a repository branch. | 
| `Uri` | RepoBranches(`Int64` repositoryId) | returns the `System.Uri` for branches | 
| `Uri` | RepoBranches(`String` owner, `String` name) | returns the `System.Uri` for branches | 
| `Uri` | RepoBranchProtection(`String` owner, `String` name, `String` branchName) | Returns the `System.Uri` for a repository branches protection. | 
| `Uri` | RepoBranchProtection(`Int64` repositoryId, `String` branchName) | Returns the `System.Uri` for a repository branches protection. | 
| `Uri` | RepoCollaborator(`Int64` repositoryId, `String` user) | Returns the `System.Uri` to check user is collaborator | 
| `Uri` | RepoCollaborator(`String` owner, `String` repo, `String` user) | Returns the `System.Uri` to check user is collaborator | 
| `Uri` | RepoCollaboratorPermission(`String` owner, `String` repo, `String` user) | Returns the `System.Uri` to review the collaborators permission | 
| `Uri` | RepoCollaboratorPermission(`Int64` repositoryId, `String` user) | Returns the `System.Uri` to review the collaborators permission | 
| `Uri` | RepoCollaborators(`Int64` repositoryId) | returns the `System.Uri` for teams  use for update or deleting a team | 
| `Uri` | RepoCollaborators(`String` owner, `String` name) | returns the `System.Uri` for teams  use for update or deleting a team | 
| `Uri` | RepoCompare(`Int64` repositoryId, `String` base, `String` head) | Returns the `System.Uri` for comparing two commits. | 
| `Uri` | RepoCompare(`String` owner, `String` name, `String` base, `String` head) | Returns the `System.Uri` for comparing two commits. | 
| `Uri` | RepoInstallation(`String` owner, `String` repo) | Returns the `System.Uri` that returns the repository's installation information. | 
| `Uri` | RepoInstallation(`Int64` repositoryId) | Returns the `System.Uri` that returns the repository's installation information. | 
| `Uri` | RepoProtectedBranchAdminEnforcement(`String` owner, `String` name, `String` branchName) | Returns the `System.Uri` for admin enforcement for a protected branch | 
| `Uri` | RepoProtectedBranchAdminEnforcement(`Int64` repositoryId, `String` branchName) | Returns the `System.Uri` for admin enforcement for a protected branch | 
| `Uri` | RepoProtectedBranchReviewEnforcement(`String` owner, `String` name, `String` branchName) | Returns the `System.Uri` for required_pull_request_reviews for a protected branch | 
| `Uri` | RepoProtectedBranchReviewEnforcement(`Int64` repositoryId, `String` branchName) | Returns the `System.Uri` for required_pull_request_reviews for a protected branch | 
| `Uri` | RepoRequiredStatusChecks(`String` owner, `String` name, `String` branchName) | Returns the `System.Uri` for required status checks for a protected branch. | 
| `Uri` | RepoRequiredStatusChecks(`Int64` repositoryId, `String` branchName) | Returns the `System.Uri` for required status checks for a protected branch. | 
| `Uri` | RepoRequiredStatusChecksContexts(`String` owner, `String` name, `String` branchName) | Returns the `System.Uri` for required status checks for a protected branch. | 
| `Uri` | RepoRequiredStatusChecksContexts(`Int64` repositoryId, `String` branchName) | Returns the `System.Uri` for required status checks for a protected branch. | 
| `Uri` | RepoRestrictions(`String` owner, `String` name, `String` branchName) | Returns the `System.Uri` for restrictions for a protected branch. | 
| `Uri` | RepoRestrictions(`Int64` repositoryId, `String` branchName) | Returns the `System.Uri` for restrictions for a protected branch. | 
| `Uri` | RepoRestrictionsTeams(`String` owner, `String` name, `String` branchName) | Returns the `System.Uri` for team restrictions for a protected branch. | 
| `Uri` | RepoRestrictionsTeams(`Int64` repositoryId, `String` branchName) | Returns the `System.Uri` for team restrictions for a protected branch. | 
| `Uri` | RepoRestrictionsUsers(`String` owner, `String` name, `String` branchName) | Returns the `System.Uri` for user restrictions for a protected branch. | 
| `Uri` | RepoRestrictionsUsers(`Int64` repositoryId, `String` branchName) | Returns the `System.Uri` for user restrictions for a protected branch. | 
| `Uri` | Repositories() | Returns the `System.Uri` that returns all of the repositories for the currently logged in user in  response to a GET request. A POST to this URL creates a new repository. | 
| `Uri` | Repositories(`String` login) | Returns the `System.Uri` that returns all of the repositories for the currently logged in user in  response to a GET request. A POST to this URL creates a new repository. | 
| `Uri` | Repository(`Int64` repositoryId) | Returns the `System.Uri` for a repository. | 
| `Uri` | Repository(`String` owner, `String` name) | Returns the `System.Uri` for a repository. | 
| `Uri` | RepositoryArchiveLink(`Int64` repositoryId, `ArchiveFormat` archiveFormat, `String` reference) | Creates the relative `System.Uri` for getting an archive of a given repository's contents, in a specific format | 
| `Uri` | RepositoryArchiveLink(`String` owner, `String` name, `ArchiveFormat` archiveFormat, `String` reference) | Creates the relative `System.Uri` for getting an archive of a given repository's contents, in a specific format | 
| `Uri` | RepositoryCommit(`Int64` repositoryId, `String` reference) | Returns the `System.Uri` for repository commits. | 
| `Uri` | RepositoryCommit(`String` owner, `String` name, `String` reference) | Returns the `System.Uri` for repository commits. | 
| `Uri` | RepositoryCommits(`Int64` repositoryId) | Returns the `System.Uri` for repository commits. | 
| `Uri` | RepositoryCommits(`String` owner, `String` name) | Returns the `System.Uri` for repository commits. | 
| `Uri` | RepositoryContent(`Int64` repositoryId) | Creates the relative `System.Uri` for getting the contents of the specified repository's root | 
| `Uri` | RepositoryContent(`Int64` repositoryId, `String` path) | Creates the relative `System.Uri` for getting the contents of the specified repository's root | 
| `Uri` | RepositoryContent(`Int64` repositoryId, `String` path, `String` reference) | Creates the relative `System.Uri` for getting the contents of the specified repository's root | 
| `Uri` | RepositoryContent(`String` owner, `String` name) | Creates the relative `System.Uri` for getting the contents of the specified repository's root | 
| `Uri` | RepositoryContent(`String` owner, `String` name, `String` path) | Creates the relative `System.Uri` for getting the contents of the specified repository's root | 
| `Uri` | RepositoryContent(`String` owner, `String` name, `String` path, `String` reference) | Creates the relative `System.Uri` for getting the contents of the specified repository's root | 
| `Uri` | RepositoryContributors(`Int64` repositoryId) | Returns the `System.Uri` for repository contributors. | 
| `Uri` | RepositoryContributors(`String` owner, `String` name) | Returns the `System.Uri` for repository contributors. | 
| `Uri` | RepositoryDeployKey(`Int64` repositoryId, `Int32` number) | Returns the `System.Uri` for a deploy key for a repository | 
| `Uri` | RepositoryDeployKey(`String` owner, `String` name, `Int32` number) | Returns the `System.Uri` for a deploy key for a repository | 
| `Uri` | RepositoryDeployKeys(`Int64` repositoryId) | Returns the `System.Uri` for deploy keys for a repository. | 
| `Uri` | RepositoryDeployKeys(`String` owner, `String` name) | Returns the `System.Uri` for deploy keys for a repository. | 
| `Uri` | RepositoryForks(`Int64` repositoryId) | Returns the `System.Uri` that lists the repository forks for the specified reference. | 
| `Uri` | RepositoryForks(`String` owner, `String` name) | Returns the `System.Uri` that lists the repository forks for the specified reference. | 
| `Uri` | RepositoryHookById(`Int64` repositoryId, `Int32` hookId) | Returns the `System.Uri` that gets the repository hook for the specified reference. | 
| `Uri` | RepositoryHookById(`String` owner, `String` name, `Int32` hookId) | Returns the `System.Uri` that gets the repository hook for the specified reference. | 
| `Uri` | RepositoryHookPing(`Int64` repositoryId, `Int32` hookId) | Returns the `System.Uri` that can ping a specified repository hook | 
| `Uri` | RepositoryHookPing(`String` owner, `String` name, `Int32` hookId) | Returns the `System.Uri` that can ping a specified repository hook | 
| `Uri` | RepositoryHooks(`Int64` repositoryId) | Returns the `System.Uri` that lists the repository hooks for the specified reference. | 
| `Uri` | RepositoryHooks(`String` owner, `String` name) | Returns the `System.Uri` that lists the repository hooks for the specified reference. | 
| `Uri` | RepositoryHookTest(`Int64` repositoryId, `Int32` hookId) | Returns the `System.Uri` that can tests a specified repository hook | 
| `Uri` | RepositoryHookTest(`String` owner, `String` name, `Int32` hookId) | Returns the `System.Uri` that can tests a specified repository hook | 
| `Uri` | RepositoryInvitations(`Int64` repositoryId) | Returns the `System.Uri` for repository invitations. | 
| `Uri` | RepositoryInvitations(`Int64` repositoryId, `Int32` invitationId) | Returns the `System.Uri` for repository invitations. | 
| `Uri` | RepositoryLanguages(`Int64` repositoryId) | Returns the `System.Uri` for repository languages. | 
| `Uri` | RepositoryLanguages(`String` owner, `String` name) | Returns the `System.Uri` for repository languages. | 
| `Uri` | RepositoryLicense(`String` owner, `String` repo) | Returns the `System.Uri` for repository's license requests. | 
| `Uri` | RepositoryLicense(`Int64` repositoryId) | Returns the `System.Uri` for repository's license requests. | 
| `Uri` | RepositoryPage(`Int64` repositoryId) | Creates the relative `System.Uri` for getting the page metadata for a given repository | 
| `Uri` | RepositoryPage(`String` owner, `String` name) | Creates the relative `System.Uri` for getting the page metadata for a given repository | 
| `Uri` | RepositoryPageBuilds(`Int64` repositoryId) | Creates the relative `System.Uri` for getting all build metadata for a given repository | 
| `Uri` | RepositoryPageBuilds(`String` owner, `String` name) | Creates the relative `System.Uri` for getting all build metadata for a given repository | 
| `Uri` | RepositoryPageBuildsLatest(`Int64` repositoryId) | Creates the relative `System.Uri` for getting the build metadata for the last build for a given repository | 
| `Uri` | RepositoryPageBuildsLatest(`String` owner, `String` name) | Creates the relative `System.Uri` for getting the build metadata for the last build for a given repository | 
| `Uri` | RepositoryProjects(`String` owner, `String` repo) | Returns the `System.Uri` for the specified project projects. | 
| `Uri` | RepositoryProjects(`Int64` repositoryId) | Returns the `System.Uri` for the specified project projects. | 
| `Uri` | RepositoryReadme(`Int64` repositoryId) | Creates the relative `System.Uri` for getting the README of the specified repository | 
| `Uri` | RepositoryReadme(`String` owner, `String` name) | Creates the relative `System.Uri` for getting the README of the specified repository | 
| `Uri` | RepositoryTags(`Int64` repositoryId) | Returns the `System.Uri` for repository tags. | 
| `Uri` | RepositoryTags(`String` owner, `String` name) | Returns the `System.Uri` for repository tags. | 
| `Uri` | RepositoryTeams(`Int64` repositoryId) | Returns the `System.Uri` for repository teams. | 
| `Uri` | RepositoryTeams(`String` owner, `String` name) | Returns the `System.Uri` for repository teams. | 
| `Uri` | RepositoryTrafficClones(`String` owner, `String` repo) | Returns the `System.Uri` for repository traffic clones. | 
| `Uri` | RepositoryTrafficClones(`Int64` repositoryId) | Returns the `System.Uri` for repository traffic clones. | 
| `Uri` | RepositoryTrafficPaths(`String` owner, `String` repo) | Returns the `System.Uri` for repository traffic paths. | 
| `Uri` | RepositoryTrafficPaths(`Int64` repositoryId) | Returns the `System.Uri` for repository traffic paths. | 
| `Uri` | RepositoryTrafficReferrers(`String` owner, `String` repo) | Returns the `System.Uri` for repository traffic referrers. | 
| `Uri` | RepositoryTrafficReferrers(`Int64` repositoryId) | Returns the `System.Uri` for repository traffic referrers. | 
| `Uri` | RepositoryTrafficViews(`String` owner, `String` repo) | Returns the `System.Uri` for repository traffic views. | 
| `Uri` | RepositoryTrafficViews(`Int64` repositoryId) | Returns the `System.Uri` for repository traffic views. | 
| `Uri` | RepositoryTransfer(`String` owner, `String` name) | Returns the `System.Uri` for a repository transfer. | 
| `Uri` | RepositoryTransfer(`Int64` repositoryId) | Returns the `System.Uri` for a repository transfer. | 
| `Uri` | SearchCode() | Creates the relative `System.Uri` for searching code | 
| `Uri` | SearchIssues() | Creates the relative `System.Uri` for searching issues | 
| `Uri` | SearchLabels() | Creates the relative `System.Uri` for searching labels | 
| `Uri` | SearchRepositories() | Creates the relative `System.Uri` for searching repositories | 
| `Uri` | SearchUsers() | Creates the relative `System.Uri` for searching users | 
| `Uri` | SshKeys() | Returns the `System.Uri` that returns all of the SSH keys for the currently logged in user. | 
| `Uri` | SshKeys(`String` login) | Returns the `System.Uri` that returns all of the SSH keys for the currently logged in user. | 
| `Uri` | Stargazers(`Int64` repositoryId) | Returns the `System.Uri` that lists the starred repositories for the authenticated user. | 
| `Uri` | Stargazers(`String` owner, `String` name) | Returns the `System.Uri` that lists the starred repositories for the authenticated user. | 
| `Uri` | StarGist(`String` id) | Returns the `System.Uri` to star a given gist. | 
| `Uri` | Starred() | Returns the `System.Uri` that lists the starred repositories for the authenticated user. | 
| `Uri` | Starred(`String` owner, `String` name) | Returns the `System.Uri` that lists the starred repositories for the authenticated user. | 
| `Uri` | StarredByUser(`String` user) | Returns the `System.Uri` that lists the starred repositories for the specified user. | 
| `Uri` | StarredGists() | Returns the `System.Uri` for all started public gists. | 
| `Uri` | StatsCodeFrequency(`Int64` repositoryId) | Returns the `System.Uri` for the code frequency for the given repository | 
| `Uri` | StatsCodeFrequency(`String` owner, `String` name) | Returns the `System.Uri` for the code frequency for the given repository | 
| `Uri` | StatsCommitActivity(`Int64` repositoryId) | Returns the `System.Uri` for the commit activity for the given repository | 
| `Uri` | StatsCommitActivity(`String` owner, `String` name) | Returns the `System.Uri` for the commit activity for the given repository | 
| `Uri` | StatsContributors(`Int64` repositoryId) | Returns the `System.Uri` for the contributors for the given repository | 
| `Uri` | StatsContributors(`String` owner, `String` name) | Returns the `System.Uri` for the contributors for the given repository | 
| `Uri` | StatsParticipation(`Int64` repositoryId) | Returns the `System.Uri` for the participation for the given repository | 
| `Uri` | StatsParticipation(`String` owner, `String` name) | Returns the `System.Uri` for the participation for the given repository | 
| `Uri` | StatsPunchCard(`Int64` repositoryId) | Returns the `System.Uri` for the punch card for the given repository | 
| `Uri` | StatsPunchCard(`String` owner, `String` name) | Returns the `System.Uri` for the punch card for the given repository | 
| `Uri` | Tag(`Int64` repositoryId, `String` reference) | Returns the `System.Uri` for the specified tag. | 
| `Uri` | Tag(`String` owner, `String` name, `String` reference) | Returns the `System.Uri` for the specified tag. | 
| `Uri` | TeamChildTeams(`Int32` id) | Returns the `System.Uri` for child teams | 
| `Uri` | TeamMember(`Int32` id, `String` login) | returns the `System.Uri` for team member | 
| `Uri` | TeamMembers(`Int32` id) | returns the `System.Uri` for team members list | 
| `Uri` | TeamPendingInvitations(`Int32` id) | returns the `System.Uri` for the teams pending invitations | 
| `Uri` | TeamRepositories(`Int32` id) | returns the `System.Uri` for the repositories | 
| `Uri` | TeamRepository(`Int32` id, `String` organization, `String` repoName) | returns the `System.Uri` for a team repository | 
| `Uri` | Teams(`Int32` id) | Returns the `System.Uri` for teams  use for getting, updating, or deleting a [Octokit.Team](Octokit#team). | 
| `Uri` | Tree(`Int64` repositoryId) | Returns the `System.Uri` for the specified tree. | 
| `Uri` | Tree(`Int64` repositoryId, `String` reference) | Returns the `System.Uri` for the specified tree. | 
| `Uri` | Tree(`String` owner, `String` name) | Returns the `System.Uri` for the specified tree. | 
| `Uri` | Tree(`String` owner, `String` name, `String` reference) | Returns the `System.Uri` for the specified tree. | 
| `Uri` | TreeRecursive(`Int64` repositoryId, `String` reference) | Returns the `System.Uri` for the specified tree. | 
| `Uri` | TreeRecursive(`String` owner, `String` name, `String` reference) | Returns the `System.Uri` for the specified tree. | 
| `Uri` | User(`String` login) | Returns the `System.Uri` for the user for the given login | 
| `Uri` | UserAdministration() |  | 
| `Uri` | UserAdministration(`String` login) |  | 
| `Uri` | UserAdministrationAuthorization(`String` login) |  | 
| `Uri` | UserAdministrationPublicKeys() |  | 
| `Uri` | UserAdministrationPublicKeys(`Int32` keyId) |  | 
| `Uri` | UserAdministrationSiteAdmin(`String` login) | Creates the relative `System.Uri` for altering administration status of a user. | 
| `Uri` | UserAdministrationSuspension(`String` login) | Creates the relative `System.Uri` for altering suspension status of a user. | 
| `Uri` | UserInstallation(`String` username) | Returns the `System.Uri` that returns the user's installation information. | 
| `Uri` | UserInstallationRepositories(`Int64` installationId) | Returns the `System.Uri` that lists repositories accessible to the user for an installation.. | 
| `Uri` | UserInstallations() | Returns the `System.Uri` that returns all the installations in repositories the user has explicit permission to access | 
| `Uri` | UserInvitations() | Returns the `System.Uri` for invitations for the current user. | 
| `Uri` | UserInvitations(`Int32` invitationId) | Returns the `System.Uri` for invitations for the current user. | 
| `Uri` | UserOrganizations() | Returns the `System.Uri` that returns all of the organizations for the currently logged in user. | 
| `Uri` | UserOrganizations(`String` login) | Returns the `System.Uri` that returns all of the organizations for the currently logged in user. | 
| `Uri` | UsersGists(`String` user) | Returns the `System.Uri` for all gists for a given user. | 
| `Uri` | UserTeams() | Returns the `System.Uri` to discover teams  for the current user | 
| `Uri` | Watched(`Int64` repositoryId) | Returns the `System.Uri` that lists the watched repositories for the authenticated user. | 
| `Uri` | Watched() | Returns the `System.Uri` that lists the watched repositories for the authenticated user. | 
| `Uri` | Watched(`String` owner, `String` name) | Returns the `System.Uri` that lists the watched repositories for the authenticated user. | 
| `Uri` | WatchedByUser(`String` user) | Returns the `System.Uri` that lists the watched repositories for the specified user. | 
| `Uri` | Watchers(`Int64` repositoryId) | Returns the `System.Uri` that lists the watched repositories for the authenticated user. | 
| `Uri` | Watchers(`String` owner, `String` name) | Returns the `System.Uri` that lists the watched repositories for the authenticated user. | 


## `ApiValidationException`

Represents a HTTP 422 - Unprocessable Entity response returned from the API.
```csharp
public class Octokit.ApiValidationException
    : ApiException, ISerializable, _Exception

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Message |  | 


## `Application`

Represents an oauth application.
```csharp
public class Octokit.Application

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | Name | [Octokit.Application](Octokit#application) Name. | 
| `String` | Url | The Url of this [Octokit.Application](Octokit#application). | 


## `ApplicationAuthorization`

Represents an oauth access given to a particular application.
```csharp
public class Octokit.ApplicationAuthorization
    : Authorization

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Token | The oauth token (be careful with these, they are like passwords!). | 


## `ArchiveFormat`

The archive format to return from the server
```csharp
public enum Octokit.ArchiveFormat
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Tarball | The TAR archive format | 
| `1` | Zipball | The ZIP archive format | 


## `AssigneesClient`

A client for GitHub's Issue Assignees API.
```csharp
public class Octokit.AssigneesClient
    : ApiClient, IAssigneesClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Issue>` | AddAssignees(`String` owner, `String` name, `Int32` number, `AssigneesUpdate` assignees) | Add assignees to a specified Issue. | 
| `Task<Boolean>` | CheckAssignee(`String` owner, `String` name, `String` assignee) | Checks to see if a user is an assignee for a repository. | 
| `Task<Boolean>` | CheckAssignee(`Int64` repositoryId, `String` assignee) | Checks to see if a user is an assignee for a repository. | 
| `Task<IReadOnlyList<User>>` | GetAllForRepository(`String` owner, `String` name) | Gets all the available assignees (owner + collaborators) to which issues may be assigned. | 
| `Task<IReadOnlyList<User>>` | GetAllForRepository(`Int64` repositoryId) | Gets all the available assignees (owner + collaborators) to which issues may be assigned. | 
| `Task<IReadOnlyList<User>>` | GetAllForRepository(`String` owner, `String` name, `ApiOptions` options) | Gets all the available assignees (owner + collaborators) to which issues may be assigned. | 
| `Task<IReadOnlyList<User>>` | GetAllForRepository(`Int64` repositoryId, `ApiOptions` options) | Gets all the available assignees (owner + collaborators) to which issues may be assigned. | 
| `Task<Issue>` | RemoveAssignees(`String` owner, `String` name, `Int32` number, `AssigneesUpdate` assignees) | Remove assignees from a specified Issue. | 


## `AssigneesUpdate`

Used to add assignees to an issue.
```csharp
public class Octokit.AssigneesUpdate

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IReadOnlyList<String>` | Assignees |  | 
| `String` | DebuggerDisplay |  | 


## `AuthenticationType`

Authentication protocols supported by the GitHub API
```csharp
public enum Octokit.AuthenticationType
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Anonymous | No credentials provided | 
| `1` | Basic | Username &amp; password | 
| `2` | Oauth | Delegated access to a third party | 
| `3` | Bearer | Credential for GitHub App using signed JWT | 


## `Author`

```csharp
public class Octokit.Author

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | AvatarUrl |  | 
| `String` | DebuggerDisplay |  | 
| `String` | EventsUrl |  | 
| `String` | FollowersUrl |  | 
| `String` | FollowingUrl |  | 
| `String` | GistsUrl |  | 
| `String` | HtmlUrl |  | 
| `Int32` | Id |  | 
| `String` | Login |  | 
| `String` | NodeId | GraphQL Node Id | 
| `String` | OrganizationsUrl |  | 
| `String` | ReceivedEventsUrl |  | 
| `String` | ReposUrl |  | 
| `Boolean` | SiteAdmin |  | 
| `String` | StarredUrl |  | 
| `String` | SubscriptionsUrl |  | 
| `String` | Type |  | 
| `String` | Url |  | 


## `AuthorAssociation`

States of a Team/Organization Membership
```csharp
public enum Octokit.AuthorAssociation
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Collaborator | Author has been invited to collaborate on the repository. | 
| `1` | Contributor | Author has previously committed to the repository. | 
| `2` | FirstTimer | Author has not previously committed to GitHub. | 
| `3` | FirstTimeContributor | Author has not previously committed to the repository. | 
| `4` | Member | Author is a member of the organization that owns the repository. | 
| `5` | Owner | Author is the owner of the repository. | 
| `6` | None | Author has no association with the repository. | 


## `Authorization`

Represents an oauth access given to a particular application.
```csharp
public class Octokit.Authorization

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Application` | Application | The [Octokit.Authorization.Application](Octokit.Authorization#application) that created this [Octokit.Authorization](Octokit#authorization). | 
| `DateTimeOffset` | CreatedAt | When this [Octokit.Authorization](Octokit#authorization) was created. | 
| `String` | DebuggerDisplay |  | 
| `String` | Fingerprint | Optional parameter that allows an OAuth application to create  multiple authorizations for a single user | 
| `String` | HashedToken | Base-64 encoded representation of the SHA-256 digest of the token | 
| `Int32` | Id | The Id of this [Octokit.Authorization](Octokit#authorization). | 
| `String` | Note | Notes about this particular [Octokit.Authorization](Octokit#authorization). | 
| `String` | NoteUrl | A url for more information about notes. | 
| `String[]` | Scopes | The scopes that this [Octokit.Authorization](Octokit#authorization) has. This is the kind of access that the token allows. | 
| `String` | ScopesDelimited |  | 
| `String` | TokenLastEight | The last eight characters of the user's token | 
| `DateTimeOffset` | UpdateAt | When this [Octokit.Authorization](Octokit#authorization) was last updated. | 
| `String` | Url | The API URL for this [Octokit.Authorization](Octokit#authorization). | 


## `AuthorizationException`

Represents a HTTP 401 - Unauthorized response returned from the API.
```csharp
public class Octokit.AuthorizationException
    : ApiException, ISerializable, _Exception

```

## `AuthorizationExtensions`

Represents operations to simplify triggering the authorization flow
```csharp
public static class Octokit.AuthorizationExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<ApplicationAuthorization>` | GetOrCreateApplicationAuthentication(this `IAuthorizationsClient` authorizationsClient, `String` clientId, `String` clientSecret, `NewAuthorization` newAuthorization, `Func<TwoFactorRequiredException, Task<TwoFactorChallengeResult>>` twoFactorChallengeHandler) | This method will create a new authorization for the specified OAuth application, only if an authorization  for that application doesn’t already exist for the user. It returns the user’s token for the application  if one exists. Otherwise, it creates a new one. | 


## `AuthorizationsClient`

A client for GitHub's OAuth API.
```csharp
public class Octokit.AuthorizationsClient
    : ApiClient, IAuthorizationsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<ApplicationAuthorization>` | CheckApplicationAuthentication(`String` clientId, `String` accessToken) | Checks the validity of an OAuth token without running afoul of normal rate limits for failed login attempts. | 
| `Task<ApplicationAuthorization>` | Create(`NewAuthorization` newAuthorization) | Creates a new personal token for the authenticated user. | 
| `Task<ApplicationAuthorization>` | Create(`NewAuthorization` newAuthorization, `String` twoFactorAuthenticationCode) | Creates a new personal token for the authenticated user. | 
| `Task<ApplicationAuthorization>` | Create(`String` clientId, `String` clientSecret, `NewAuthorization` newAuthorization) | Creates a new personal token for the authenticated user. | 
| `Task<ApplicationAuthorization>` | Create(`String` clientId, `String` clientSecret, `NewAuthorization` newAuthorization, `String` twoFactorAuthenticationCode) | Creates a new personal token for the authenticated user. | 
| `Task` | Delete(`Int32` id) | Deletes the specified [Octokit.Authorization](Octokit#authorization). | 
| `Task` | Delete(`Int32` id, `String` twoFactorAuthenticationCode) | Deletes the specified [Octokit.Authorization](Octokit#authorization). | 
| `Task<Authorization>` | Get(`Int32` id) | Gets a specific [Octokit.Authorization](Octokit#authorization) for the authenticated user. | 
| `Task<IReadOnlyList<Authorization>>` | GetAll() | Gets all [Octokit.Authorization](Octokit#authorization)s for the authenticated user. | 
| `Task<IReadOnlyList<Authorization>>` | GetAll(`ApiOptions` options) | Gets all [Octokit.Authorization](Octokit#authorization)s for the authenticated user. | 
| `Task<ApplicationAuthorization>` | GetOrCreateApplicationAuthentication(`String` clientId, `String` clientSecret, `NewAuthorization` newAuthorization) | Creates a new authorization for the specified OAuth application if an authorization for that application doesn’t already  exist for the user; otherwise, returns the user’s existing authorization for that application. | 
| `Task<ApplicationAuthorization>` | GetOrCreateApplicationAuthentication(`String` clientId, `String` clientSecret, `NewAuthorization` newAuthorization, `String` twoFactorAuthenticationCode) | Creates a new authorization for the specified OAuth application if an authorization for that application doesn’t already  exist for the user; otherwise, returns the user’s existing authorization for that application. | 
| `Task<ApplicationAuthorization>` | ResetApplicationAuthentication(`String` clientId, `String` accessToken) | Resets a valid OAuth token for an OAuth application without end user involvement. | 
| `Task` | RevokeApplicationAuthentication(`String` clientId, `String` accessToken) | Revokes a single OAuth token for an OAuth application. | 
| `Task<Authorization>` | Update(`Int32` id, `AuthorizationUpdate` authorizationUpdate) | Updates the specified [Octokit.Authorization](Octokit#authorization). | 


## `AuthorizationUpdate`

Used to create a new authorization.
```csharp
public class Octokit.AuthorizationUpdate

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<String>` | AddScopes | A list of scopes to add to this authorization. | 
| `String` | DebuggerDisplay |  | 
| `String` | Fingerprint | Optional parameter that allows an OAuth application to create multiple authorizations for a single user | 
| `String` | Note | An optional note to remind you what the OAuth token is for. | 
| `String` | NoteUrl | An optional URL to remind you what app the OAuth token is for. | 
| `IEnumerable<String>` | RemoveScopes | A list of scopes to remove from this authorization. | 
| `IEnumerable<String>` | Scopes | Replaces the authorization scopes with this list. | 


## `BaseSearchRequest`

Base class for searching issues/code/users/repos
```csharp
public abstract class Octokit.BaseSearchRequest

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `SortDirection` | Order | Optional Sort order if sort parameter is provided. One of asc or desc; the default is desc. | 
| `Int32` | Page | Page of paginated results | 
| `IDictionary<String, String>` | Parameters | Get the query parameters that will be appending onto the search | 
| `Int32` | PerPage | Number of items per page | 
| `String` | Sort | The sort field | 
| `String` | Term | The search term | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDictionary<String, String>` | AdditionalParameters() | Any additional parameters required by the derived class | 
| `IReadOnlyList<String>` | MergedQualifiers() | All qualifiers that are used for this search | 


## `Blob`

```csharp
public class Octokit.Blob

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Content | The content of the blob. | 
| `String` | DebuggerDisplay |  | 
| `StringEnum<EncodingType>` | Encoding | The encoding of the blob. | 
| `String` | NodeId | GraphQL Node Id | 
| `String` | Sha | The SHA of the blob. | 
| `Int32` | Size | The size of the blob. | 


## `BlobReference`

```csharp
public class Octokit.BlobReference

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | Sha | The SHA of the blob. | 


## `BlobsClient`

A client for GitHub's Git Blobs API.
```csharp
public class Octokit.BlobsClient
    : ApiClient, IBlobsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<BlobReference>` | Create(`String` owner, `String` name, `NewBlob` newBlob) | Creates a new Blob | 
| `Task<BlobReference>` | Create(`Int64` repositoryId, `NewBlob` newBlob) | Creates a new Blob | 
| `Task<Blob>` | Get(`String` owner, `String` name, `String` reference) | Gets a single Blob by SHA. | 
| `Task<Blob>` | Get(`Int64` repositoryId, `String` reference) | Gets a single Blob by SHA. | 


## `BodyWrapper`

Wraps a string for the body of a request.
```csharp
public class Octokit.BodyWrapper

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Body | Gets the body. | 


## `Branch`

```csharp
public class Octokit.Branch

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `GitReference` | Commit | The [Octokit.GitReference](Octokit#gitreference) history for this [Octokit.Branch](Octokit#branch). | 
| `String` | DebuggerDisplay |  | 
| `String` | Name | Name of this [Octokit.Branch](Octokit#branch). | 
| `Boolean` | Protected | Whether this [Octokit.Branch](Octokit#branch) is protected. | 


## `BranchProtectionPushRestrictions`

Specifies people or teams allowed to push to the protected branch. Required status checks will still prevent these people from merging if the checks fail
```csharp
public class Octokit.BranchProtectionPushRestrictions

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `IReadOnlyList<Team>` | Teams | Push access is restricted to the specified Teams | 
| `IReadOnlyList<User>` | Users | Push access is restricted to the specified Users | 


## `BranchProtectionPushRestrictionsUpdate`

Specifies teams and/or people allowed to push to the protected branch. Required status checks will still prevent these people from merging if the checks fail
```csharp
public class Octokit.BranchProtectionPushRestrictionsUpdate

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `BranchProtectionTeamCollection` | Teams | List of Team slugs allowed to push to this branch | 
| `BranchProtectionUserCollection` | Users | List of User logins allowed to push to this branch | 


## `BranchProtectionRequiredReviews`

Specifies if pull request reviews are required before merging a pull request. Can optionally enforce the policy on repository administrators also.
```csharp
public class Octokit.BranchProtectionRequiredReviews

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `BranchProtectionRequiredReviewsDismissalRestrictions` | DismissalRestrictions | Specify which users and teams can dismiss pull request reviews. | 
| `Boolean` | DismissStaleReviews | Dismiss approved reviews automatically when a new commit is pushed. | 
| `Boolean` | RequireCodeOwnerReviews | Blocks merge until code owners have reviewed. | 
| `Int32` | RequiredApprovingReviewCount | Specify the number of reviewers required to approve pull requests. Use a number between 1 and 6. | 


## `BranchProtectionRequiredReviewsDismissalRestrictions`

Specifies people or teams allowed to push to the protected branch. Required status checks will still prevent these people from merging if the checks fail
```csharp
public class Octokit.BranchProtectionRequiredReviewsDismissalRestrictions

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `IReadOnlyList<Team>` | Teams | The specified Teams that can dismiss reviews | 
| `IReadOnlyList<User>` | Users | The specified Users who can dismiss reviews | 


## `BranchProtectionRequiredReviewsDismissalRestrictionsUpdate`

Specifies whether review dismissal for the protected branch will be restricted to Admins, specified Teams/Users or unrestricted
```csharp
public class Octokit.BranchProtectionRequiredReviewsDismissalRestrictionsUpdate

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `BranchProtectionTeamCollection` | Teams | List of Team slugs allowed to dismiss reviews | 
| `BranchProtectionUserCollection` | Users | List of User logins allowed to dismiss reviews | 


## `BranchProtectionRequiredReviewsUpdate`

Specifies settings for requiring pull request reviews before merging a pull request.
```csharp
public class Octokit.BranchProtectionRequiredReviewsUpdate

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `BranchProtectionRequiredReviewsDismissalRestrictionsUpdate` | DismissalRestrictions | Specify which users and teams can dismiss pull request reviews. | 
| `Boolean` | DismissStaleReviews | Dismiss approved reviews automatically when a new commit is pushed. | 
| `Boolean` | RequireCodeOwnerReviews | Blocks merge until code owners have reviewed. | 
| `Int32` | RequiredApprovingReviewCount | Specify the number of reviewers required to approve pull requests. Use a number between 1 and 6. | 


## `BranchProtectionRequiredStatusChecks`

Specifies settings for status checks which must pass before branches can be merged into the protected branch
```csharp
public class Octokit.BranchProtectionRequiredStatusChecks

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IReadOnlyList<String>` | Contexts | Require status checks to pass before merging | 
| `String` | DebuggerDisplay |  | 
| `Boolean` | Strict | Require branches to be up to date before merging | 


## `BranchProtectionRequiredStatusChecksUpdate`

Specifies settings for status checks which must pass before branches can be merged into the protected branch
```csharp
public class Octokit.BranchProtectionRequiredStatusChecksUpdate

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IReadOnlyList<String>` | Contexts | Require status checks to pass before merging | 
| `String` | DebuggerDisplay |  | 
| `Boolean` | Strict | Require branches to be up to date before merging | 


## `BranchProtectionSettings`

Protection details for a [Octokit.Branch](Octokit#branch).
```csharp
public class Octokit.BranchProtectionSettings

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `EnforceAdmins` | EnforceAdmins | Specifies whether the protections applied to this branch also apply to repository admins | 
| `BranchProtectionRequiredReviews` | RequiredPullRequestReviews | Required review settings for the protected branch | 
| `BranchProtectionRequiredStatusChecks` | RequiredStatusChecks | Status check settings for the protected branch | 
| `BranchProtectionPushRestrictions` | Restrictions | Push access restrictions for the protected branch | 


## `BranchProtectionSettingsUpdate`

Specifies the requested settings for branch protection
```csharp
public class Octokit.BranchProtectionSettingsUpdate

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `Boolean` | EnforceAdmins | Specifies whether the protections applied to this branch also apply to repository admins | 
| `BranchProtectionRequiredReviewsUpdate` | RequiredPullRequestReviews | Required Pull Request review settings for the protected branch | 
| `BranchProtectionRequiredStatusChecksUpdate` | RequiredStatusChecks | Status check settings for the protected branch | 
| `BranchProtectionPushRestrictionsUpdate` | Restrictions | Push access restrictions for the protected branch | 


## `BranchProtectionTeamCollection`

```csharp
public class Octokit.BranchProtectionTeamCollection
    : Collection<String>, IList<String>, ICollection<String>, IEnumerable<String>, IEnumerable, IList, ICollection, IReadOnlyList<String>, IReadOnlyCollection<String>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 


## `BranchProtectionUserCollection`

```csharp
public class Octokit.BranchProtectionUserCollection
    : Collection<String>, IList<String>, ICollection<String>, IEnumerable<String>, IEnumerable, IList, ICollection, IReadOnlyList<String>, IReadOnlyCollection<String>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 


## `CheckAnnotationLevel`

```csharp
public enum Octokit.CheckAnnotationLevel
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Notice |  | 
| `1` | Warning |  | 
| `2` | Failure |  | 


## `CheckConclusion`

```csharp
public enum Octokit.CheckConclusion
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Success |  | 
| `1` | Failure |  | 
| `2` | Neutral |  | 
| `3` | Cancelled |  | 
| `4` | TimedOut |  | 
| `5` | ActionRequired |  | 
| `6` | Skipped |  | 
| `7` | Stale |  | 


## `CheckRun`

```csharp
public class Octokit.CheckRun

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `GitHubApp` | App | The GitHub App that is associated with this check run | 
| `CheckSuite` | CheckSuite | The check suite that is associated with this check run | 
| `Nullable<DateTimeOffset>` | CompletedAt | The time the check run completed | 
| `Nullable<StringEnum<CheckConclusion>>` | Conclusion | The final conclusion of the check | 
| `String` | DebuggerDisplay |  | 
| `String` | ExternalId | A reference for the run on the integrator's system | 
| `String` | HeadSha | The SHA of the commit the check run is associated with | 
| `String` | HtmlUrl | The GitHub.com URL of the check run | 
| `Int64` | Id | The Id of the check run | 
| `String` | Name | The name of the check | 
| `CheckRunOutputResponse` | Output | Descriptive details about the run | 
| `IReadOnlyList<PullRequest>` | PullRequests | The pull requests that are associated with this check run | 
| `DateTimeOffset` | StartedAt | The time that the check run began | 
| `StringEnum<CheckStatus>` | Status | The check run status | 
| `String` | Url | The GitHub API URL of the check run | 


## `CheckRunAnnotation`

```csharp
public class Octokit.CheckRunAnnotation

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Nullable<StringEnum<CheckAnnotationLevel>>` | AnnotationLevel | The level of the annotation. Can be one of notice, warning, or failure | 
| `String` | BlobHref | The file's full blob URL | 
| `String` | DebuggerDisplay |  | 
| `Nullable<Int32>` | EndColumn | The end line of the annotation | 
| `Int32` | EndLine | The end line of the annotation | 
| `String` | Message | A short description of the feedback for these lines of code | 
| `String` | Path | The path of the file the annotation refers to | 
| `String` | RawDetails | Details about this annotation | 
| `Nullable<Int32>` | StartColumn | The start line of the annotation | 
| `Int32` | StartLine | The start line of the annotation | 
| `String` | Title | The title that represents the annotation | 


## `CheckRunCompletedAtFilter`

```csharp
public enum Octokit.CheckRunCompletedAtFilter
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Latest |  | 
| `1` | All |  | 


## `CheckRunEventPayload`

```csharp
public class Octokit.CheckRunEventPayload
    : ActivityPayload

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Action |  | 
| `CheckRun` | CheckRun |  | 
| `CheckRunRequestedAction` | RequestedAction |  | 


## `CheckRunOutputResponse`

```csharp
public class Octokit.CheckRunOutputResponse

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | AnnotationsCount | The number of annotation entries for the check run (use [Octokit.ICheckRunsClient.GetAllAnnotations(System.String,System.String,System.Int64)](Octokit.ICheckRunsClient.GetAllAnnotations(System.String,System.String,System#int64)) to get annotation details) | 
| `String` | DebuggerDisplay |  | 
| `String` | Summary | The summary of the check run | 
| `String` | Text | The details of the check run | 
| `String` | Title | The title of the check run | 


## `CheckRunRequest`

Details to filter a check suite request, such as by App Id or check run name
```csharp
public class Octokit.CheckRunRequest
    : RequestParameters

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | CheckName | Returns check runs with the specified name. | 
| `String` | DebuggerDisplay |  | 
| `Nullable<StringEnum<CheckRunCompletedAtFilter>>` | Filter | Filters check runs by their completed_at timestamp. Can be one of latest (returning the most recent check runs) or all. Default: latest | 
| `Nullable<StringEnum<CheckStatusFilter>>` | Status | Returns check runs with the specified status. Can be one of queued, in_progress, or completed. | 


## `CheckRunRequestedAction`

```csharp
public class Octokit.CheckRunRequestedAction

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | Identifier | The Identifier of the check run requested action. | 


## `CheckRunsClient`

A client for GitHub's Check Runs API
```csharp
public class Octokit.CheckRunsClient
    : ApiClient, ICheckRunsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<CheckRun>` | Create(`String` owner, `String` name, `NewCheckRun` newCheckRun) | Creates a new check run for a specific commit in a repository | 
| `Task<CheckRun>` | Create(`Int64` repositoryId, `NewCheckRun` newCheckRun) | Creates a new check run for a specific commit in a repository | 
| `Task<CheckRun>` | Get(`String` owner, `String` name, `Int64` checkRunId) | Gets a single check run using its Id | 
| `Task<CheckRun>` | Get(`Int64` repositoryId, `Int64` checkRunId) | Gets a single check run using its Id | 
| `Task<IReadOnlyList<CheckRunAnnotation>>` | GetAllAnnotations(`String` owner, `String` name, `Int64` checkRunId) | Lists annotations for a check run using the check run Id | 
| `Task<IReadOnlyList<CheckRunAnnotation>>` | GetAllAnnotations(`Int64` repositoryId, `Int64` checkRunId) | Lists annotations for a check run using the check run Id | 
| `Task<IReadOnlyList<CheckRunAnnotation>>` | GetAllAnnotations(`String` owner, `String` name, `Int64` checkRunId, `ApiOptions` options) | Lists annotations for a check run using the check run Id | 
| `Task<IReadOnlyList<CheckRunAnnotation>>` | GetAllAnnotations(`Int64` repositoryId, `Int64` checkRunId, `ApiOptions` options) | Lists annotations for a check run using the check run Id | 
| `Task<CheckRunsResponse>` | GetAllForCheckSuite(`String` owner, `String` name, `Int64` checkSuiteId) | Lists check runs for a check suite using its Id | 
| `Task<CheckRunsResponse>` | GetAllForCheckSuite(`Int64` repositoryId, `Int64` checkSuiteId) | Lists check runs for a check suite using its Id | 
| `Task<CheckRunsResponse>` | GetAllForCheckSuite(`String` owner, `String` name, `Int64` checkSuiteId, `CheckRunRequest` checkRunRequest) | Lists check runs for a check suite using its Id | 
| `Task<CheckRunsResponse>` | GetAllForCheckSuite(`Int64` repositoryId, `Int64` checkSuiteId, `CheckRunRequest` checkRunRequest) | Lists check runs for a check suite using its Id | 
| `Task<CheckRunsResponse>` | GetAllForCheckSuite(`String` owner, `String` name, `Int64` checkSuiteId, `CheckRunRequest` checkRunRequest, `ApiOptions` options) | Lists check runs for a check suite using its Id | 
| `Task<CheckRunsResponse>` | GetAllForCheckSuite(`Int64` repositoryId, `Int64` checkSuiteId, `CheckRunRequest` checkRunRequest, `ApiOptions` options) | Lists check runs for a check suite using its Id | 
| `Task<CheckRunsResponse>` | GetAllForReference(`String` owner, `String` name, `String` reference) | Lists check runs for a commit ref. The ref can be a SHA, branch name, or a tag name | 
| `Task<CheckRunsResponse>` | GetAllForReference(`Int64` repositoryId, `String` reference) | Lists check runs for a commit ref. The ref can be a SHA, branch name, or a tag name | 
| `Task<CheckRunsResponse>` | GetAllForReference(`String` owner, `String` name, `String` reference, `CheckRunRequest` checkRunRequest) | Lists check runs for a commit ref. The ref can be a SHA, branch name, or a tag name | 
| `Task<CheckRunsResponse>` | GetAllForReference(`Int64` repositoryId, `String` reference, `CheckRunRequest` checkRunRequest) | Lists check runs for a commit ref. The ref can be a SHA, branch name, or a tag name | 
| `Task<CheckRunsResponse>` | GetAllForReference(`String` owner, `String` name, `String` reference, `CheckRunRequest` checkRunRequest, `ApiOptions` options) | Lists check runs for a commit ref. The ref can be a SHA, branch name, or a tag name | 
| `Task<CheckRunsResponse>` | GetAllForReference(`Int64` repositoryId, `String` reference, `CheckRunRequest` checkRunRequest, `ApiOptions` options) | Lists check runs for a commit ref. The ref can be a SHA, branch name, or a tag name | 
| `Task<CheckRun>` | Update(`String` owner, `String` name, `Int64` checkRunId, `CheckRunUpdate` checkRunUpdate) | Updates a check run for a specific commit in a repository | 
| `Task<CheckRun>` | Update(`Int64` repositoryId, `Int64` checkRunId, `CheckRunUpdate` checkRunUpdate) | Updates a check run for a specific commit in a repository | 


## `CheckRunsResponse`

```csharp
public class Octokit.CheckRunsResponse

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IReadOnlyList<CheckRun>` | CheckRuns | The retrieved check runs | 
| `String` | DebuggerDisplay |  | 
| `Int32` | TotalCount | The total number of check runs that match the request filter | 


## `CheckRunUpdate`

```csharp
public class Octokit.CheckRunUpdate

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IReadOnlyList<NewCheckRunAction>` | Actions | Possible further actions the integrator can perform, which a user may trigger. Each action includes a label, identifier and description. A maximum of three actions are accepted | 
| `Nullable<DateTimeOffset>` | CompletedAt | Required if you provide conclusion. The time the check completed | 
| `Nullable<StringEnum<CheckConclusion>>` | Conclusion | Required if you provide completed_at or a status of completed. The final conclusion of the check. Can be one of success, failure, neutral, cancelled, timed_out, or action_required. When the conclusion is action_required, additional details should be provided on the site specified by details_url.  Note: Providing conclusion will automatically set the status parameter to completed | 
| `String` | DebuggerDisplay |  | 
| `String` | DetailsUrl | The URL of the integrator's site that has the full details of the check | 
| `String` | ExternalId | A reference for the run on the integrator's system | 
| `String` | Name | The name of the check. For example, "code-coverage" | 
| `NewCheckRunOutput` | Output | Check runs can accept a variety of data in the output object, including a title and summary and can optionally provide descriptive details about the run | 
| `Nullable<DateTimeOffset>` | StartedAt | The time that the check run began | 
| `Nullable<StringEnum<CheckStatus>>` | Status | The current status. Can be one of queued, in_progress, or completed. Default: queued | 


## `ChecksClient`

A client for GitHub's Checks API.
```csharp
public class Octokit.ChecksClient
    : IChecksClient

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `ICheckRunsClient` | Run | A client for GitHub's Check Runs API. | 
| `ICheckSuitesClient` | Suite | A client for GitHub's Check Suites API. | 


## `CheckStatus`

```csharp
public enum Octokit.CheckStatus
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Queued |  | 
| `1` | InProgress |  | 
| `2` | Completed |  | 


## `CheckStatusFilter`

```csharp
public enum Octokit.CheckStatusFilter
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Queued |  | 
| `1` | InProgress |  | 
| `2` | Completed |  | 


## `CheckSuite`

```csharp
public class Octokit.CheckSuite

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | After | The hash of the commit after the push that created the check suite (or HeadSha if no later commits exist) | 
| `GitHubApp` | App | The GitHub App for the check suite | 
| `String` | Before | The hash of the commit prior to the push that created the check suite | 
| `Nullable<StringEnum<CheckConclusion>>` | Conclusion | The summarized conclusion of the check runs included in the check suite | 
| `String` | DebuggerDisplay |  | 
| `String` | HeadBranch | The branch the check suite is associated with | 
| `String` | HeadSha | The SHA of the head commit in the push that created the check suite | 
| `Int64` | Id | The Id of the check suite | 
| `IReadOnlyList<PullRequest>` | PullRequests | The pull requests that are associated with the check suite | 
| `Repository` | Repository | The repository for the check suite | 
| `StringEnum<CheckStatus>` | Status | The summarized status of the check runs included in the check suite | 
| `String` | Url | The GitHub API URL of the check suite | 


## `CheckSuiteEventPayload`

```csharp
public class Octokit.CheckSuiteEventPayload
    : ActivityPayload

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Action |  | 
| `CheckSuite` | CheckSuite |  | 


## `CheckSuitePreferenceAutoTrigger`

Enables or disables automatic creation of CheckSuite events upon pushes to the repository
```csharp
public class Octokit.CheckSuitePreferenceAutoTrigger

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | AppId | The Id of the GitHub App | 
| `String` | DebuggerDisplay |  | 
| `Boolean` | Setting | Set to true to enable automatic creation of CheckSuite events upon pushes to the repository, or false to disable them | 


## `CheckSuitePreferences`

Check Suite preferences
```csharp
public class Octokit.CheckSuitePreferences

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IReadOnlyList<CheckSuitePreferenceAutoTrigger>` | AutoTriggerChecks | Enables or disables automatic creation of CheckSuite events upon pushes to the repository. Enabled by default | 
| `String` | DebuggerDisplay |  | 


## `CheckSuitePreferencesResponse`

```csharp
public class Octokit.CheckSuitePreferencesResponse

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `CheckSuitePreferences` | Preferences | The check suite preferences | 
| `Repository` | Repository | The repository the check suite preferences are related to | 


## `CheckSuiteRequest`

Details to filter a check suite request, such as by App Id or check run name
```csharp
public class Octokit.CheckSuiteRequest
    : RequestParameters

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Nullable<Int64>` | AppId | Filters check suites by GitHub App Id | 
| `String` | CheckName | Filters check suites by the name of the check run | 
| `String` | DebuggerDisplay |  | 


## `CheckSuitesClient`

A client for GitHub's Check Suites API.
```csharp
public class Octokit.CheckSuitesClient
    : ApiClient, ICheckSuitesClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<CheckSuite>` | Create(`String` owner, `String` name, `NewCheckSuite` newCheckSuite) | Creates a new Check Suite | 
| `Task<CheckSuite>` | Create(`Int64` repositoryId, `NewCheckSuite` newCheckSuite) | Creates a new Check Suite | 
| `Task<CheckSuite>` | Get(`String` owner, `String` name, `Int64` checkSuiteId) | Gets a single Check Suite by Id | 
| `Task<CheckSuite>` | Get(`Int64` repositoryId, `Int64` checkSuiteId) | Gets a single Check Suite by Id | 
| `Task<CheckSuitesResponse>` | GetAllForReference(`String` owner, `String` name, `String` reference) | Lists Check Suites for a commit reference (SHA, branch name or tag name) | 
| `Task<CheckSuitesResponse>` | GetAllForReference(`Int64` repositoryId, `String` reference) | Lists Check Suites for a commit reference (SHA, branch name or tag name) | 
| `Task<CheckSuitesResponse>` | GetAllForReference(`String` owner, `String` name, `String` reference, `CheckSuiteRequest` request) | Lists Check Suites for a commit reference (SHA, branch name or tag name) | 
| `Task<CheckSuitesResponse>` | GetAllForReference(`Int64` repositoryId, `String` reference, `CheckSuiteRequest` request) | Lists Check Suites for a commit reference (SHA, branch name or tag name) | 
| `Task<CheckSuitesResponse>` | GetAllForReference(`String` owner, `String` name, `String` reference, `CheckSuiteRequest` request, `ApiOptions` options) | Lists Check Suites for a commit reference (SHA, branch name or tag name) | 
| `Task<CheckSuitesResponse>` | GetAllForReference(`Int64` repositoryId, `String` reference, `CheckSuiteRequest` request, `ApiOptions` options) | Lists Check Suites for a commit reference (SHA, branch name or tag name) | 
| `Task<Boolean>` | Rerequest(`String` owner, `String` name, `Int64` checkSuiteId) | Triggers GitHub to rerequest an existing check suite, without pushing new code to a repository | 
| `Task<Boolean>` | Rerequest(`Int64` repositoryId, `Int64` checkSuiteId) | Triggers GitHub to rerequest an existing check suite, without pushing new code to a repository | 
| `Task<CheckSuitePreferencesResponse>` | UpdatePreferences(`String` owner, `String` name, `CheckSuitePreferences` preferences) | Updates Check Suites preferences on a repository, such as disabling automatic creation when code is pushed | 
| `Task<CheckSuitePreferencesResponse>` | UpdatePreferences(`Int64` repositoryId, `CheckSuitePreferences` preferences) | Updates Check Suites preferences on a repository, such as disabling automatic creation when code is pushed | 


## `CheckSuitesResponse`

```csharp
public class Octokit.CheckSuitesResponse

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IReadOnlyList<CheckSuite>` | CheckSuites | The retrieved check suites | 
| `String` | DebuggerDisplay |  | 
| `Int32` | TotalCount | The total number of check suites that match the request filter | 


## `CodeFrequency`

Represents the summary of lines added and deleted
```csharp
public class Octokit.CodeFrequency

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IReadOnlyList<AdditionsAndDeletions>` | AdditionsAndDeletionsByWeek | A weekly aggregate of the number of additions and deletions pushed to a repository. | 
| `String` | DebuggerDisplay |  | 


## `CodeInQualifier`

```csharp
public enum Octokit.CodeInQualifier
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | File |  | 
| `1` | Path |  | 


## `CodeSearchSort`

```csharp
public enum Octokit.CodeSearchSort
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Indexed |  | 


## `CollaboratorAffiliation`

The collaborator affiliation
```csharp
public enum Octokit.CollaboratorAffiliation
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | All | All collaborators the authenticated user can see. | 
| `1` | Direct | All collaborators with permissions to an organization-owned repository,  regardless of organization membership status. | 
| `2` | Outside | All outside collaborators of an organization-owned repository. | 


## `CollaboratorPermission`

```csharp
public class Octokit.CollaboratorPermission

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `StringEnum<PermissionLevel>` | Permission |  | 
| `User` | User |  | 


## `CollaboratorRequest`

```csharp
public class Octokit.CollaboratorRequest

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `Permission` | Permission | The permission to grant the collaborator on this repository. | 


## `CombinedCommitStatus`

```csharp
public class Octokit.CombinedCommitStatus

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `Repository` | Repository | The repository of the reference. | 
| `String` | Sha | The SHA of the reference. | 
| `StringEnum<CommitState>` | State | The combined state of the commits. | 
| `IReadOnlyList<CommitStatus>` | Statuses | The statuses. | 
| `Int32` | TotalCount | The total number of statuses. | 


## `Commit`

```csharp
public class Octokit.Commit
    : GitReference

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Committer` | Author |  | 
| `Int32` | CommentCount |  | 
| `Committer` | Committer |  | 
| `String` | Message |  | 
| `IReadOnlyList<GitReference>` | Parents |  | 
| `GitReference` | Tree |  | 
| `Verification` | Verification |  | 


## `CommitActivity`

```csharp
public class Octokit.CommitActivity

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IReadOnlyList<WeeklyCommitActivity>` | Activity | Returns the last year of commit activity grouped by week. | 
| `String` | DebuggerDisplay |  | 


## `CommitComment`

```csharp
public class Octokit.CommitComment

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Body | Details about the repository comment. | 
| `String` | CommitId | The commit | 
| `DateTimeOffset` | CreatedAt | The date the repository comment was created. | 
| `String` | DebuggerDisplay |  | 
| `String` | HtmlUrl | The html URL for this repository comment. | 
| `Int32` | Id | The issue comment Id. | 
| `Nullable<Int32>` | Line | The line number in the file that was commented on. | 
| `String` | NodeId | GraphQL Node Id | 
| `String` | Path | Relative path of the file that was commented on. | 
| `Nullable<Int32>` | Position | Line index in the diff that was commented on. | 
| `ReactionSummary` | Reactions | The reaction summary for this comment. | 
| `Nullable<DateTimeOffset>` | UpdatedAt | The date the repository comment was last updated. | 
| `String` | Url | The URL for this repository comment. | 
| `User` | User | The user that created the repository comment. | 


## `CommitCommentPayload`

```csharp
public class Octokit.CommitCommentPayload
    : ActivityPayload

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `CommitComment` | Comment |  | 


## `CommitCommentReactionsClient`

A client for GitHub's Reactions API.
```csharp
public class Octokit.CommitCommentReactionsClient
    : ApiClient, ICommitCommentReactionsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Reaction>` | Create(`String` owner, `String` name, `Int32` number, `NewReaction` reaction) | Creates a reaction for a specified Commit Comment | 
| `Task<Reaction>` | Create(`Int64` repositoryId, `Int32` number, `NewReaction` reaction) | Creates a reaction for a specified Commit Comment | 
| `Task<IReadOnlyList<Reaction>>` | GetAll(`String` owner, `String` name, `Int32` number) | Get all reactions for a specified Commit Comment | 
| `Task<IReadOnlyList<Reaction>>` | GetAll(`String` owner, `String` name, `Int32` number, `ApiOptions` options) | Get all reactions for a specified Commit Comment | 
| `Task<IReadOnlyList<Reaction>>` | GetAll(`Int64` repositoryId, `Int32` number) | Get all reactions for a specified Commit Comment | 
| `Task<IReadOnlyList<Reaction>>` | GetAll(`Int64` repositoryId, `Int32` number, `ApiOptions` options) | Get all reactions for a specified Commit Comment | 


## `CommitRequest`

Encapsulates the parameters for a request to retrieve commits.
```csharp
public class Octokit.CommitRequest
    : RequestParameters

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Author | GitHub login or email address by which to filter by commit author. | 
| `String` | DebuggerDisplay |  | 
| `String` | Path | Only commits containing this file path will be returned. | 
| `String` | Sha | SHA or branch to start listing commits from. | 
| `Nullable<DateTimeOffset>` | Since | Only commits after this date will be returned. | 
| `Nullable<DateTimeOffset>` | Until | Only commits before this date will be returned. | 


## `CommitsClient`

A client for GitHub's Git Commits API.
```csharp
public class Octokit.CommitsClient
    : ApiClient, ICommitsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Commit>` | Create(`String` owner, `String` name, `NewCommit` commit) | Create a commit for a given repository | 
| `Task<Commit>` | Create(`Int64` repositoryId, `NewCommit` commit) | Create a commit for a given repository | 
| `Task<Commit>` | Get(`String` owner, `String` name, `String` reference) | Gets a commit for a given repository by sha reference | 
| `Task<Commit>` | Get(`Int64` repositoryId, `String` reference) | Gets a commit for a given repository by sha reference | 


## `CommitState`

Represents the state of a commit.
```csharp
public enum Octokit.CommitState
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Pending | The commit state is still being determined. A build server might set this when it starts a build. | 
| `1` | Success | The build was successful for the commit. | 
| `2` | Error | There was some error with the build. | 
| `3` | Failure | The build completed and reports a failure. | 


## `CommitStatus`

```csharp
public class Octokit.CommitStatus

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Context | A string label to differentiate this status from the status of other systems. | 
| `DateTimeOffset` | CreatedAt | The date the commit status was created. | 
| `User` | Creator | The user that created the status. | 
| `String` | DebuggerDisplay |  | 
| `String` | Description | Short description of the status. | 
| `Int64` | Id | The unique identifier of the status. | 
| `String` | NodeId | GraphQL Node Id | 
| `StringEnum<CommitState>` | State | The state of the commit | 
| `String` | TargetUrl | URL associated with this status. GitHub.com displays this URL as a link to allow users to easily see the  ‘source’ of the Status. | 
| `DateTimeOffset` | UpdatedAt | The date the commit status was updated. | 
| `String` | Url | The URL of the status. | 


## `CommitStatusClient`

A client for GitHub's Git Repository Status API.
```csharp
public class Octokit.CommitStatusClient
    : ApiClient, ICommitStatusClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<CommitStatus>` | Create(`String` owner, `String` name, `String` reference, `NewCommitStatus` newCommitStatus) | Creates a commit status for the specified ref. | 
| `Task<CommitStatus>` | Create(`Int64` repositoryId, `String` reference, `NewCommitStatus` newCommitStatus) | Creates a commit status for the specified ref. | 
| `Task<IReadOnlyList<CommitStatus>>` | GetAll(`String` owner, `String` name, `String` reference) | Retrieves commit statuses for the specified reference. A reference can be a commit SHA, a branch name, or  a tag name. | 
| `Task<IReadOnlyList<CommitStatus>>` | GetAll(`Int64` repositoryId, `String` reference) | Retrieves commit statuses for the specified reference. A reference can be a commit SHA, a branch name, or  a tag name. | 
| `Task<IReadOnlyList<CommitStatus>>` | GetAll(`String` owner, `String` name, `String` reference, `ApiOptions` options) | Retrieves commit statuses for the specified reference. A reference can be a commit SHA, a branch name, or  a tag name. | 
| `Task<IReadOnlyList<CommitStatus>>` | GetAll(`Int64` repositoryId, `String` reference, `ApiOptions` options) | Retrieves commit statuses for the specified reference. A reference can be a commit SHA, a branch name, or  a tag name. | 
| `Task<CombinedCommitStatus>` | GetCombined(`String` owner, `String` name, `String` reference) | Retrieves a combined view of statuses for the specified reference. A reference can be a commit SHA, a branch name, or  a tag name. | 
| `Task<CombinedCommitStatus>` | GetCombined(`Int64` repositoryId, `String` reference) | Retrieves a combined view of statuses for the specified reference. A reference can be a commit SHA, a branch name, or  a tag name. | 


## `Committer`

Represents the author or committer to a Git commit. This is the information stored in Git and should not be  confused with GitHub account information.
```csharp
public class Octokit.Committer

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `DateTimeOffset` | Date | Gets the date of the author or contributor's contributions. | 
| `String` | DebuggerDisplay |  | 
| `String` | Email | Gets the email of the author or committer. | 
| `String` | Name | Gets the name of the author or committer. | 
| `String` | NodeId | GraphQL Node Id | 


## `CompareResult`

```csharp
public class Octokit.CompareResult

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | AheadBy |  | 
| `GitHubCommit` | BaseCommit |  | 
| `Int32` | BehindBy |  | 
| `IReadOnlyList<GitHubCommit>` | Commits |  | 
| `String` | DebuggerDisplay |  | 
| `String` | DiffUrl |  | 
| `IReadOnlyList<GitHubCommitFile>` | Files |  | 
| `String` | HtmlUrl |  | 
| `GitHubCommit` | MergeBaseCommit |  | 
| `String` | PatchUrl |  | 
| `String` | PermalinkUrl |  | 
| `String` | Status |  | 
| `Int32` | TotalCommits |  | 
| `String` | Url |  | 


## `Connection`

A connection for making HTTP requests against URI endpoints.
```csharp
public class Octokit.Connection
    : IConnection, IApiInfoProvider

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Uri` | BaseAddress | Base address for the connection. | 
| `Credentials` | Credentials | Gets or sets the credentials used by the connection. | 
| `ICredentialStore` | CredentialStore | Gets the <seealso cref="T:Octokit.ICredentialStore" /> used to provide credentials for the connection. | 
| `String` | UserAgent |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<HttpStatusCode>` | Delete(`Uri` uri) | Performs an asynchronous HTTP DELETE request that expects an empty response. | 
| `Task<HttpStatusCode>` | Delete(`Uri` uri, `String` twoFactorAuthenticationCode) | Performs an asynchronous HTTP DELETE request that expects an empty response. | 
| `Task<HttpStatusCode>` | Delete(`Uri` uri, `Object` data) | Performs an asynchronous HTTP DELETE request that expects an empty response. | 
| `Task<HttpStatusCode>` | Delete(`Uri` uri, `Object` data, `String` accepts) | Performs an asynchronous HTTP DELETE request that expects an empty response. | 
| `Task<IApiResponse<T>>` | Delete(`Uri` uri, `Object` data) | Performs an asynchronous HTTP DELETE request that expects an empty response. | 
| `Task<IApiResponse<T>>` | Delete(`Uri` uri, `Object` data, `String` accepts) | Performs an asynchronous HTTP DELETE request that expects an empty response. | 
| `Task<IApiResponse<T>>` | Get(`Uri` uri, `IDictionary<String, String>` parameters, `String` accepts) |  | 
| `Task<IApiResponse<T>>` | Get(`Uri` uri, `IDictionary<String, String>` parameters, `String` accepts, `CancellationToken` cancellationToken) |  | 
| `Task<IApiResponse<T>>` | Get(`Uri` uri, `TimeSpan` timeout) |  | 
| `Task<IApiResponse<String>>` | GetHtml(`Uri` uri, `IDictionary<String, String>` parameters) | Performs an asynchronous HTTP GET request that expects a <seealso cref="T:Octokit.IResponse" /> containing HTML. | 
| `ApiInfo` | GetLastApiInfo() | Gets the latest API Info - this will be null if no API calls have been made | 
| `Task<IApiResponse<Byte[]>>` | GetRaw(`Uri` uri, `IDictionary<String, String>` parameters) | Performs an asynchronous HTTP GET request that expects a <seealso cref="T:Octokit.IResponse" /> containing raw data. | 
| `Task<IApiResponse<T>>` | Patch(`Uri` uri, `Object` body) | Performs an asynchronous HTTP PATCH request. | 
| `Task<IApiResponse<T>>` | Patch(`Uri` uri, `Object` body, `String` accepts) | Performs an asynchronous HTTP PATCH request. | 
| `Task<HttpStatusCode>` | Patch(`Uri` uri) | Performs an asynchronous HTTP PATCH request. | 
| `Task<HttpStatusCode>` | Patch(`Uri` uri, `String` accepts) | Performs an asynchronous HTTP PATCH request. | 
| `Task<HttpStatusCode>` | Post(`Uri` uri, `CancellationToken` cancellationToken = null) | Performs an asynchronous HTTP POST request. | 
| `Task<HttpStatusCode>` | Post(`Uri` uri, `Object` body, `String` accepts, `CancellationToken` cancellationToken = null) | Performs an asynchronous HTTP POST request. | 
| `Task<IApiResponse<T>>` | Post(`Uri` uri, `CancellationToken` cancellationToken = null) | Performs an asynchronous HTTP POST request. | 
| `Task<IApiResponse<T>>` | Post(`Uri` uri, `Object` body, `String` accepts, `String` contentType, `CancellationToken` cancellationToken = null) | Performs an asynchronous HTTP POST request. | 
| `Task<IApiResponse<T>>` | Post(`Uri` uri, `Object` body, `String` accepts, `String` contentType, `IDictionary<String, String>` parameters, `CancellationToken` cancellationToken = null) | Performs an asynchronous HTTP POST request. | 
| `Task<IApiResponse<T>>` | Post(`Uri` uri, `Object` body, `String` accepts, `String` contentType, `String` twoFactorAuthenticationCode, `CancellationToken` cancellationToken = null) | Performs an asynchronous HTTP POST request. | 
| `Task<IApiResponse<T>>` | Post(`Uri` uri, `Object` body, `String` accepts, `String` contentType, `TimeSpan` timeout, `CancellationToken` cancellationToken = null) | Performs an asynchronous HTTP POST request. | 
| `Task<IApiResponse<T>>` | Post(`Uri` uri, `Object` body, `String` accepts, `String` contentType, `Uri` baseAddress, `CancellationToken` cancellationToken = null) | Performs an asynchronous HTTP POST request. | 
| `Task<IApiResponse<T>>` | Put(`Uri` uri, `Object` body) | Performs an asynchronous HTTP PUT request that expects an empty response. | 
| `Task<IApiResponse<T>>` | Put(`Uri` uri, `Object` body, `String` twoFactorAuthenticationCode) | Performs an asynchronous HTTP PUT request that expects an empty response. | 
| `Task<IApiResponse<T>>` | Put(`Uri` uri, `Object` body, `String` twoFactorAuthenticationCode, `String` accepts) | Performs an asynchronous HTTP PUT request that expects an empty response. | 
| `Task<HttpStatusCode>` | Put(`Uri` uri) | Performs an asynchronous HTTP PUT request that expects an empty response. | 
| `Task<HttpStatusCode>` | Put(`Uri` uri, `String` accepts) | Performs an asynchronous HTTP PUT request that expects an empty response. | 
| `void` | SetRequestTimeout(`TimeSpan` timeout) | Set the GitHub Api request timeout. | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `TwoFactorType` | ParseTwoFactorType(`IResponse` restResponse) |  | 


## `ContentRequest`

Base class with common properties for all the Repository Content Request APIs.
```csharp
public abstract class Octokit.ContentRequest

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Committer` | Author | Specifies the author to use for the commit. This is optional. | 
| `String` | Branch | The branch name. If null, this defaults to the default branch which is usually "master". | 
| `Committer` | Committer | Specifies the committer to use for the commit. This is optional. | 
| `String` | Message | The commit message. This is required. | 


## `ContentType`

The possible repository content types.
```csharp
public enum Octokit.ContentType
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | File |  | 
| `1` | Dir |  | 
| `2` | Symlink |  | 
| `3` | Submodule |  | 


## `Contributor`

Represents a contributor on GitHub.
```csharp
public class Octokit.Contributor

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Author` | Author |  | 
| `String` | DebuggerDisplay |  | 
| `Int32` | Total |  | 
| `IReadOnlyList<WeeklyHash>` | Weeks |  | 


## `CreateEventPayload`

```csharp
public class Octokit.CreateEventPayload
    : ActivityPayload

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Description |  | 
| `String` | MasterBranch |  | 
| `String` | Ref |  | 
| `StringEnum<RefType>` | RefType |  | 


## `CreateFileRequest`

Represents the parameters to create a file in a repository.
```csharp
public class Octokit.CreateFileRequest
    : ContentRequest

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Content | The contents of the file to create, Base64 encoded. This is required. | 
| `String` | DebuggerDisplay |  | 


## `Credentials`

```csharp
public class Octokit.Credentials

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `AuthenticationType` | AuthenticationType |  | 
| `String` | Login |  | 
| `String` | Password |  | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Credentials` | Anonymous |  | 


## `CredentialsExtensions`

```csharp
public static class Octokit.CredentialsExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | GetToken(this `Credentials` credentials) |  | 


## `DateRange`

helper class in generating the date range values for the date qualifier e.g.  https://help.github.com/articles/searching-repositories#created-and-last-updated
```csharp
public class Octokit.DateRange

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ToString() |  | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DatePattern |  | 
| `String` | DateTimePattern |  | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `DateRange` | Between(`DateTimeOffset` from, `DateTimeOffset` to) | helper method to create a bounded Date Comparison  e.g. 2015-08-01..2015-10-31 | 
| `DateRange` | GreaterThan(`DateTimeOffset` dateTime) | helper method to create a GreaterThan Date Comparison  e.g. &gt; 2011 | 
| `DateRange` | GreaterThanOrEquals(`DateTimeOffset` dateTime) | helper method to create a GreaterThanOrEqualTo Date Comparison  e.g. &gt;= 2011 | 
| `DateRange` | LessThan(`DateTimeOffset` dateTime) | helper method to create a LessThan Date Comparison  e.g. &lt; 2011 | 
| `DateRange` | LessThanOrEquals(`DateTimeOffset` dateTime) | helper method to create a LessThanOrEqualTo Date Comparison  e.g. &lt;= 2011 | 


## `DeleteEventPayload`

```csharp
public class Octokit.DeleteEventPayload
    : ActivityPayload

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Ref |  | 
| `StringEnum<RefType>` | RefType |  | 


## `DeleteFileRequest`

Represents the request to delete a file in a repository.
```csharp
public class Octokit.DeleteFileRequest
    : ContentRequest

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | Sha |  | 


## `DeployKey`

```csharp
public class Octokit.DeployKey

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `Int32` | Id |  | 
| `String` | Key |  | 
| `String` | Title |  | 
| `String` | Url |  | 


## `Deployment`

```csharp
public class Octokit.Deployment

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `DateTimeOffset` | CreatedAt | Date and time that the deployment was created. | 
| `User` | Creator | The <seealso cref="T:Octokit.User" /> that created the deployment. | 
| `String` | DebuggerDisplay |  | 
| `String` | Description | A short description of the deployment. | 
| `Int32` | Id | Id of this deployment. | 
| `String` | NodeId | GraphQL Node Id | 
| `IReadOnlyDictionary<String, String>` | Payload | JSON payload with extra information about the deployment. | 
| `Boolean` | ProductionEnvironment | Indicates if the environment is one with which end users directly interact. | 
| `String` | Sha |  | 
| `String` | StatusesUrl | The API URL for the <seealso cref="T:Octokit.DeploymentStatus" />es of this deployment. | 
| `Boolean` | TransientEnvironment | Indicates if the environment is specific to a deployment and will no longer exist at some point in the future. | 
| `DateTimeOffset` | UpdatedAt | Date and time that the deployment was updated. | 
| `String` | Url | The API URL for this deployment. | 


## `DeploymentsClient`

A client for GitHub's Repository Deployments API.  Gets and creates Deployments.
```csharp
public class Octokit.DeploymentsClient
    : ApiClient, IDeploymentsClient

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDeploymentStatusClient` | Status | Client for managing deployment status. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Deployment>` | Create(`String` owner, `String` name, `NewDeployment` newDeployment) | Creates a new deployment for the specified repository.  Users with push access can create a deployment for a given ref. | 
| `Task<Deployment>` | Create(`Int64` repositoryId, `NewDeployment` newDeployment) | Creates a new deployment for the specified repository.  Users with push access can create a deployment for a given ref. | 
| `Task<IReadOnlyList<Deployment>>` | GetAll(`String` owner, `String` name) | Gets all the deployments for the specified repository. Any user with pull access  to a repository can view deployments. | 
| `Task<IReadOnlyList<Deployment>>` | GetAll(`Int64` repositoryId) | Gets all the deployments for the specified repository. Any user with pull access  to a repository can view deployments. | 
| `Task<IReadOnlyList<Deployment>>` | GetAll(`String` owner, `String` name, `ApiOptions` options) | Gets all the deployments for the specified repository. Any user with pull access  to a repository can view deployments. | 
| `Task<IReadOnlyList<Deployment>>` | GetAll(`Int64` repositoryId, `ApiOptions` options) | Gets all the deployments for the specified repository. Any user with pull access  to a repository can view deployments. | 


## `DeploymentState`

```csharp
public enum Octokit.DeploymentState
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Pending |  | 
| `1` | Success |  | 
| `2` | Error |  | 
| `3` | Failure |  | 
| `4` | Inactive |  | 
| `5` | InProgress |  | 
| `6` | Queued |  | 


## `DeploymentStatus`

```csharp
public class Octokit.DeploymentStatus

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `DateTimeOffset` | CreatedAt | The date and time that the status was created. | 
| `User` | Creator | The <seealso cref="T:Octokit.User" /> that created this deployment status. | 
| `String` | DebuggerDisplay |  | 
| `String` | Description | A short description of the status. | 
| `String` | EnvironmentUrl | The URL for accessing your environment. | 
| `Int32` | Id | Id of this deployment status. | 
| `String` | LogUrl | The target URL  of this deployment status. This URL should contain  output to keep the user updated while the task is running or serve as  historical information for what happened in the deployment | 
| `String` | NodeId | GraphQL Node Id | 
| `IReadOnlyDictionary<String, String>` | Payload | JSON payload with extra information about the deployment. | 
| `StringEnum<DeploymentState>` | State | The state of this deployment status. | 
| `String` | TargetUrl | The target URL of this deployment status. This URL should contain  output to keep the user updated while the task is running or serve  as historical information for what happened in the deployment | 
| `DateTimeOffset` | UpdatedAt | The date and time that the status was updated. | 
| `String` | Url | The API URL for this deployment status. | 


## `DeploymentStatusClient`

A client for GitHub's Repository Deployment Statuses API.  Gets and creates Deployment Statuses.
```csharp
public class Octokit.DeploymentStatusClient
    : ApiClient, IDeploymentStatusClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<DeploymentStatus>` | Create(`String` owner, `String` name, `Int32` deploymentId, `NewDeploymentStatus` newDeploymentStatus) | Creates a new status for the given deployment. Users with push access can create deployment  statuses for a given deployment. | 
| `Task<DeploymentStatus>` | Create(`Int64` repositoryId, `Int32` deploymentId, `NewDeploymentStatus` newDeploymentStatus) | Creates a new status for the given deployment. Users with push access can create deployment  statuses for a given deployment. | 
| `Task<IReadOnlyList<DeploymentStatus>>` | GetAll(`String` owner, `String` name, `Int32` deploymentId) | Gets all the statuses for the given deployment. Any user with pull access to a repository can  view deployments. | 
| `Task<IReadOnlyList<DeploymentStatus>>` | GetAll(`Int64` repositoryId, `Int32` deploymentId) | Gets all the statuses for the given deployment. Any user with pull access to a repository can  view deployments. | 
| `Task<IReadOnlyList<DeploymentStatus>>` | GetAll(`String` owner, `String` name, `Int32` deploymentId, `ApiOptions` options) | Gets all the statuses for the given deployment. Any user with pull access to a repository can  view deployments. | 
| `Task<IReadOnlyList<DeploymentStatus>>` | GetAll(`Int64` repositoryId, `Int32` deploymentId, `ApiOptions` options) | Gets all the statuses for the given deployment. Any user with pull access to a repository can  view deployments. | 


## `DeployTask`

The types of deployments tasks that are available.
```csharp
public enum Octokit.DeployTask
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Deploy | Deploy everything (default) | 
| `1` | DeployMigrations | Deploy migrations only. | 


## `DotNetSpecificRouteAttribute`

```csharp
public class Octokit.DotNetSpecificRouteAttribute
    : Attribute, _Attribute

```

## `DraftPullRequestReviewComment`

A draft comment that is part of a Pull Request Review
```csharp
public class Octokit.DraftPullRequestReviewComment
    : RequestParameters

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Body | The text of the comment. | 
| `String` | DebuggerDisplay |  | 
| `String` | Path | The relative path of the file to comment on. | 
| `Int32` | Position | The line index in the diff to comment on. | 


## `EditOrganizationHook`

Represents the requested changes to an edit repository hook.
```csharp
public class Octokit.EditOrganizationHook

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Nullable<Boolean>` | Active | Gets or sets the active. | 
| `IDictionary<String, String>` | Config |  | 
| `String` | DebuggerDisplay |  | 
| `IEnumerable<String>` | Events | Gets or sets the events. | 


## `EditRepositoryHook`

Represents the requested changes to an edit repository hook.
```csharp
public class Octokit.EditRepositoryHook

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Nullable<Boolean>` | Active | Gets or sets the active. | 
| `IEnumerable<String>` | AddEvents |  | 
| `IDictionary<String, String>` | Config |  | 
| `String` | DebuggerDisplay |  | 
| `IEnumerable<String>` | Events | Gets or sets the events. | 
| `IEnumerable<String>` | RemoveEvents | Gets or sets the remove events. | 


## `EmailAddress`

A users email
```csharp
public class Octokit.EmailAddress

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | Email | The email address | 
| `Boolean` | Primary | True if this is the users primary email; otherwise false | 
| `Boolean` | Verified | True if the email is verified; otherwise false | 
| `Nullable<StringEnum<EmailVisibility>>` | Visibility | "private" or "public" if the email address is the primary;  otherwise null | 


## `EmailVisibility`

Represents the visibility of an email address.
```csharp
public enum Octokit.EmailVisibility
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Public | Primary email address and is public | 
| `1` | Private | Primary email address and is private | 


## `Emoji`

```csharp
public class Octokit.Emoji

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | Name |  | 
| `String` | Url |  | 


## `EncodingType`

```csharp
public enum Octokit.EncodingType
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Utf8 |  | 
| `1` | Base64 |  | 


## `EnforceAdmins`

Specifies whether the protections applied to this branch also apply to repository admins
```csharp
public class Octokit.EnforceAdmins

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `Boolean` | Enabled |  | 


## `EnterpriseAdminStatsClient`

A client for GitHub's Enterprise Admin Stats API
```csharp
public class Octokit.EnterpriseAdminStatsClient
    : ApiClient, IEnterpriseAdminStatsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<AdminStats>` | GetStatisticsAll() | Gets GitHub Enterprise statistics (must be Site Admin user). | 
| `Task<AdminStatsComments>` | GetStatisticsComments() | Gets GitHub Enterprise Comment statistics (must be Site Admin user). | 
| `Task<AdminStatsGists>` | GetStatisticsGists() | Gets GitHub Enterprise Gist statistics (must be Site Admin user). | 
| `Task<AdminStatsHooks>` | GetStatisticsHooks() | Gets GitHub Enterprise Hook statistics (must be Site Admin user). | 
| `Task<AdminStatsIssues>` | GetStatisticsIssues() | Gets GitHub Enterprise Issue statistics (must be Site Admin user). | 
| `Task<AdminStatsMilestones>` | GetStatisticsMilestones() | Gets GitHub Enterprise Milestone statistics (must be Site Admin user). | 
| `Task<AdminStatsOrgs>` | GetStatisticsOrgs() | Gets GitHub Enterprise Organization statistics (must be Site Admin user). | 
| `Task<AdminStatsPages>` | GetStatisticsPages() | Gets GitHub Enterprise Pages statistics (must be Site Admin user). | 
| `Task<AdminStatsPulls>` | GetStatisticsPulls() | Gets GitHub Enterprise PullRequest statistics (must be Site Admin user). | 
| `Task<AdminStatsRepos>` | GetStatisticsRepos() | Gets GitHub Enterprise Repository statistics (must be Site Admin user). | 
| `Task<AdminStatsUsers>` | GetStatisticsUsers() | Gets GitHub Enterprise User statistics (must be Site Admin user). | 


## `EnterpriseClient`

A client for GitHub's Enterprise API.
```csharp
public class Octokit.EnterpriseClient
    : ApiClient, IEnterpriseClient

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnterpriseAdminStatsClient` | AdminStats | A client for GitHub's Enterprise Admin Stats API | 
| `IEnterpriseLdapClient` | Ldap | A client for GitHub's Enterprise LDAP API | 
| `IEnterpriseLicenseClient` | License | A client for GitHub's Enterprise License API | 
| `IEnterpriseManagementConsoleClient` | ManagementConsole | A client for GitHub's Enterprise Management Console API | 
| `IEnterpriseOrganizationClient` | Organization | A client for GitHub's Enterprise Organization API | 
| `IEnterprisePreReceiveEnvironmentsClient` | PreReceiveEnvironment | A client for GitHub's Enterprise Pre-receive Environments API | 
| `IEnterpriseSearchIndexingClient` | SearchIndexing | A client for GitHub's Enterprise Search Indexing API | 


## `EnterpriseLdapClient`

A client for GitHub's Enterprise LDAP API
```csharp
public class Octokit.EnterpriseLdapClient
    : ApiClient, IEnterpriseLdapClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<LdapSyncResponse>` | QueueSyncTeamMapping(`Int32` teamId) | Queue an LDAP Sync job for a team on a GitHub Enterprise appliance (must be Site Admin user). | 
| `Task<LdapSyncResponse>` | QueueSyncUserMapping(`String` userName) | Queue an LDAP Sync job for a user on a GitHub Enterprise appliance (must be Site Admin user). | 
| `Task<Team>` | UpdateTeamMapping(`Int32` teamId, `NewLdapMapping` newLdapMapping) | Update the LDAP mapping for a team on a GitHub Enterprise appliance (must be Site Admin user). | 
| `Task<User>` | UpdateUserMapping(`String` userName, `NewLdapMapping` newLdapMapping) | Update the LDAP mapping for a user on a GitHub Enterprise appliance (must be Site Admin user). | 


## `EnterpriseLicenseClient`

A client for GitHub's Enterprise License API
```csharp
public class Octokit.EnterpriseLicenseClient
    : ApiClient, IEnterpriseLicenseClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<LicenseInfo>` | Get() | Gets GitHub Enterprise License Information (must be Site Admin user). | 


## `EnterpriseManagementConsoleClient`

A client for GitHub's Enterprise Management Console API
```csharp
public class Octokit.EnterpriseManagementConsoleClient
    : ApiClient, IEnterpriseManagementConsoleClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<MaintenanceModeResponse>` | EditMaintenanceMode(`UpdateMaintenanceRequest` maintenance, `String` managementConsolePassword) | Sets GitHub Enterprise Maintenance Mode | 
| `Task<MaintenanceModeResponse>` | GetMaintenanceMode(`String` managementConsolePassword) | Gets GitHub Enterprise Maintenance Mode Status | 


## `EnterpriseOrganizationClient`

A client for GitHub's Enterprise Organization API
```csharp
public class Octokit.EnterpriseOrganizationClient
    : ApiClient, IEnterpriseOrganizationClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Organization>` | Create(`NewOrganization` newOrganization) | Creates an Organization on a GitHub Enterprise appliance (must be Site Admin user). | 


## `EnterprisePreReceiveEnvironmentsClient`

A client for GitHub's Enterprise Pre-receive Environments API
```csharp
public class Octokit.EnterprisePreReceiveEnvironmentsClient
    : ApiClient, IEnterprisePreReceiveEnvironmentsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<PreReceiveEnvironment>` | Create(`NewPreReceiveEnvironment` newPreReceiveEnvironment) | Creates a new [Octokit.PreReceiveEnvironment](Octokit#prereceiveenvironment). | 
| `Task` | Delete(`Int64` environmentId) | Deletes an existing [Octokit.PreReceiveEnvironment](Octokit#prereceiveenvironment). | 
| `Task<PreReceiveEnvironmentDownload>` | DownloadStatus(`Int64` environmentId) | Gets the download status for an existing [Octokit.PreReceiveEnvironment](Octokit#prereceiveenvironment). | 
| `Task<PreReceiveEnvironment>` | Edit(`Int64` environmentId, `UpdatePreReceiveEnvironment` updatePreReceiveEnvironment) | Edits an existing [Octokit.PreReceiveEnvironment](Octokit#prereceiveenvironment). | 
| `Task<PreReceiveEnvironment>` | Get(`Int64` environmentId) | Gets a single [Octokit.PreReceiveEnvironment](Octokit#prereceiveenvironment). | 
| `Task<IReadOnlyList<PreReceiveEnvironment>>` | GetAll() | Gets all [Octokit.PreReceiveEnvironment](Octokit#prereceiveenvironment)s. | 
| `Task<IReadOnlyList<PreReceiveEnvironment>>` | GetAll(`ApiOptions` options) | Gets all [Octokit.PreReceiveEnvironment](Octokit#prereceiveenvironment)s. | 
| `Task<PreReceiveEnvironmentDownload>` | TriggerDownload(`Int64` environmentId) | Triggers a new download of the [Octokit.PreReceiveEnvironment](Octokit#prereceiveenvironment)'s tarball from the environment's [Octokit.PreReceiveEnvironment.ImageUrl](Octokit.PreReceiveEnvironment#imageurl).  When the download is finished, the newly downloaded tarball will overwrite the existing environment. | 


## `EnterpriseProbe`

Service used to check if a GitHub Enterprise instance lives at a given URL.
```csharp
public class Octokit.EnterpriseProbe
    : IEnterpriseProbe

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<EnterpriseProbeResult>` | Probe(`Uri` enterpriseBaseUrl) | Makes a request to the specified URL and returns whether or not the probe could definitively determine that a GitHub  Enterprise Instance exists at the specified URL. | 


## `EnterpriseProbeResult`

```csharp
public enum Octokit.EnterpriseProbeResult
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Ok | Yep! It's an Enterprise server | 
| `1` | NotFound | Got a response from a server, but it wasn't an Enterprise server | 
| `2` | Failed | Request timed out or DNS failed. So it's probably the case it's not an enterprise server but  we can't know for sure. | 


## `EnterpriseSearchIndexingClient`

A client for GitHub's Enterprise Search Indexing API
```csharp
public class Octokit.EnterpriseSearchIndexingClient
    : ApiClient, IEnterpriseSearchIndexingClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<SearchIndexingResponse>` | Queue(`String` owner) | Queue an indexing job for a user or organization account (must be Site Admin user). | 
| `Task<SearchIndexingResponse>` | Queue(`String` owner, `String` repository) | Queue an indexing job for a user or organization account (must be Site Admin user). | 
| `Task<SearchIndexingResponse>` | QueueAll(`String` owner) | Queue an indexing job for all of a user or organization's repositories (must be Site Admin user). | 
| `Task<SearchIndexingResponse>` | QueueAllCode(`String` owner, `String` repository) | Queue an indexing job for all the source code in a repository (must be Site Admin user). | 
| `Task<SearchIndexingResponse>` | QueueAllCode(`String` owner) | Queue an indexing job for all the source code in a repository (must be Site Admin user). | 
| `Task<SearchIndexingResponse>` | QueueAllIssues(`String` owner, `String` repository) | Queue an indexing job for all the issues in a repository (must be Site Admin user). | 
| `Task<SearchIndexingResponse>` | QueueAllIssues(`String` owner) | Queue an indexing job for all the issues in a repository (must be Site Admin user). | 


## `EventInfo`

```csharp
public class Octokit.EventInfo

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `User` | Actor | Always the User that generated the event. | 
| `User` | Assignee | The user that was assigned, if the event was 'Assigned'. | 
| `String` | CommitId | The String SHA of a commit that referenced this Issue. | 
| `DateTimeOffset` | CreatedAt | Date the event occurred for the issue/pull request. | 
| `String` | DebuggerDisplay |  | 
| `StringEnum<EventInfoState>` | Event | Identifies the actual type of Event that occurred. | 
| `Int64` | Id | The id of the issue/pull request event. | 
| `Label` | Label | The label that was assigned, if the event was 'Labeled' | 
| `String` | NodeId | GraphQL Node Id | 
| `String` | Url | The URL for this event. | 


## `EventInfoState`

```csharp
public enum Octokit.EventInfoState
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Closed | The issue was closed by the actor. When the commit_id is present, it identifies the commit that  closed the issue using “closes / fixes #NN” syntax. | 
| `1` | Reopened | The issue was reopened by the actor. | 
| `2` | Subscribed | The actor subscribed to receive notifications for an issue. | 
| `3` | Merged | The issue was merged by the actor. The commit_id attribute is the SHA1 of the HEAD commit that was merged. | 
| `4` | Referenced | The issue was referenced from a commit message. The commit_id attribute is the commit SHA1 of where  that happened. | 
| `5` | Mentioned | The actor was @mentioned in an issue body. | 
| `6` | Assigned | The issue was assigned to the actor. | 
| `7` | Unassigned | The issue was unassigned to the actor. | 
| `8` | Labeled | A label was added to the issue. | 
| `9` | Unlabeled | A label was removed from the issue. | 
| `10` | Milestoned | The issue was added to a milestone. | 
| `11` | Demilestoned | The issue was removed from a milestone. | 
| `12` | Renamed | The issue title was changed. | 
| `13` | Locked | The issue was locked by the actor. | 
| `14` | Unlocked | The issue was unlocked by the actor. | 
| `15` | HeadRefDeleted | The pull request’s branch was deleted. | 
| `16` | HeadRefRestored | The pull request’s branch was restored. | 
| `17` | HeadRefForcePushed | The pull request’s branch was force pushed to. | 
| `18` | ReadyForReview | The pull request is ready for review | 
| `19` | ReviewDismissed | The actor dismissed a review from the pull request. | 
| `20` | ReviewRequested | The actor requested review from the subject on this pull request. | 
| `21` | ReviewRequestRemoved | The actor removed the review request for the subject on this pull request. | 
| `22` | AddedToProject | The issue was added to a project board. | 
| `23` | MovedColumnsInProject | The issue was moved between columns in a project board. | 
| `24` | RemovedFromProject | The issue was removed from a project board. | 
| `25` | ConvertedNoteToIssue | The issue was created by converting a note in a project board to an issue. | 
| `26` | Unsubscribed | The actor unsubscribed from notifications for an issue. | 
| `27` | Commented | A comment was added to the issue. | 
| `28` | Committed | A commit was added to the pull request's HEAD branch.  Only provided for pull requests. | 
| `29` | BaseRefChanged | Base branch of the pull request was changed. | 
| `30` | Crossreferenced | The issue was referenced from another issue.  The source attribute contains the id, actor, and  url of the reference's source. | 
| `31` | Reviewed | The issue was reviewed. | 
| `32` | LineCommented | A line comment was made. | 
| `33` | CommitCommented | A commit comment was made. | 
| `34` | MarkedAsDuplicate | A user with write permissions marked an issue as a duplicate of another issue or a pull request as a duplicate of another pull request. | 
| `35` | UnmarkedAsDuplicate | An issue that a user had previously marked as a duplicate of another issue is no longer considered a duplicate. | 
| `36` | CommentDeleted | An issue comment was deleted. | 
| `37` | Transferred | An issue was transferred. | 
| `38` | Connected | An issue was connected. | 
| `39` | Pinned | An issue was pinned. | 
| `40` | Unpinned | An issue was unpinned. | 


## `EventsClient`

A client for GitHub's Activity Events API.
```csharp
public class Octokit.EventsClient
    : ApiClient, IEventsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<IReadOnlyList<Activity>>` | GetAll() | Gets all the public events | 
| `Task<IReadOnlyList<Activity>>` | GetAll(`ApiOptions` options) | Gets all the public events | 
| `Task<IReadOnlyList<Activity>>` | GetAllForAnOrganization(`String` user, `String` organization) | Gets all the events that are associated with an organization. | 
| `Task<IReadOnlyList<Activity>>` | GetAllForAnOrganization(`String` user, `String` organization, `ApiOptions` options) | Gets all the events that are associated with an organization. | 
| `Task<IReadOnlyList<Activity>>` | GetAllForOrganization(`String` organization) | Gets all the events for a given organization | 
| `Task<IReadOnlyList<Activity>>` | GetAllForOrganization(`String` organization, `ApiOptions` options) | Gets all the events for a given organization | 
| `Task<IReadOnlyList<Activity>>` | GetAllForRepository(`String` owner, `String` name) | Gets all the events for a given repository | 
| `Task<IReadOnlyList<Activity>>` | GetAllForRepository(`Int64` repositoryId) | Gets all the events for a given repository | 
| `Task<IReadOnlyList<Activity>>` | GetAllForRepository(`String` owner, `String` name, `ApiOptions` options) | Gets all the events for a given repository | 
| `Task<IReadOnlyList<Activity>>` | GetAllForRepository(`Int64` repositoryId, `ApiOptions` options) | Gets all the events for a given repository | 
| `Task<IReadOnlyList<Activity>>` | GetAllForRepositoryNetwork(`String` owner, `String` name) | Gets all the events for a given repository network | 
| `Task<IReadOnlyList<Activity>>` | GetAllForRepositoryNetwork(`String` owner, `String` name, `ApiOptions` options) | Gets all the events for a given repository network | 
| `Task<IReadOnlyList<IssueEvent>>` | GetAllIssuesForRepository(`String` owner, `String` name) | Gets all the event issues for a given repository | 
| `Task<IReadOnlyList<IssueEvent>>` | GetAllIssuesForRepository(`Int64` repositoryId) | Gets all the event issues for a given repository | 
| `Task<IReadOnlyList<IssueEvent>>` | GetAllIssuesForRepository(`String` owner, `String` name, `ApiOptions` options) | Gets all the event issues for a given repository | 
| `Task<IReadOnlyList<IssueEvent>>` | GetAllIssuesForRepository(`Int64` repositoryId, `ApiOptions` options) | Gets all the event issues for a given repository | 
| `Task<IReadOnlyList<Activity>>` | GetAllUserPerformed(`String` user) | Gets all the events that have been performed by a given user. | 
| `Task<IReadOnlyList<Activity>>` | GetAllUserPerformed(`String` user, `ApiOptions` options) | Gets all the events that have been performed by a given user. | 
| `Task<IReadOnlyList<Activity>>` | GetAllUserPerformedPublic(`String` user) | Gets all the public events that have been performed by a given user. | 
| `Task<IReadOnlyList<Activity>>` | GetAllUserPerformedPublic(`String` user, `ApiOptions` options) | Gets all the public events that have been performed by a given user. | 
| `Task<IReadOnlyList<Activity>>` | GetAllUserReceived(`String` user) | Gets all the events that have been received by a given user. | 
| `Task<IReadOnlyList<Activity>>` | GetAllUserReceived(`String` user, `ApiOptions` options) | Gets all the events that have been received by a given user. | 
| `Task<IReadOnlyList<Activity>>` | GetAllUserReceivedPublic(`String` user) | Gets all the events that have been received by a given user. | 
| `Task<IReadOnlyList<Activity>>` | GetAllUserReceivedPublic(`String` user, `ApiOptions` options) | Gets all the events that have been received by a given user. | 


## `ExcludeFromCtorWithAllPropertiesConventionTestAttribute`

```csharp
public class Octokit.ExcludeFromCtorWithAllPropertiesConventionTestAttribute
    : Attribute, _Attribute

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String[]` | Properties |  | 


## `ExcludeFromPaginationApiOptionsConventionTestAttribute`

```csharp
public class Octokit.ExcludeFromPaginationApiOptionsConventionTestAttribute
    : Attribute, _Attribute

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Note |  | 


## `ExcludeFromPaginationNamingConventionTestAttribute`

```csharp
public class Octokit.ExcludeFromPaginationNamingConventionTestAttribute
    : Attribute, _Attribute

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Note |  | 


## `Feed`

Lists all the feeds available to the authenticating user:
```csharp
public class Octokit.Feed

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | CurrentUserActorUrl | The private timeline for activity created by the authenticated user | 
| `String` | CurrentUserOrganizationUrl | The private timeline for the authenticated user for a given organization, using URI template | 
| `String` | CurrentUserPublicUrl | The public timeline for the authenticated user | 
| `String` | CurrentUserUrl | The private timeline for the authenticated user | 
| `String` | DebuggerDisplay |  | 
| `FeedLinks` | Links | List of feed urls including feed url and feed type, e.g. application/atom+xml | 
| `String` | TimelineUrl | The GitHub global public timeline | 
| `String` | UserUrl | The public timeline for any user, using URI template | 


## `FeedLink`

Feed information including feed url and feed type
```csharp
public class Octokit.FeedLink

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | Href | Link to feed | 
| `String` | Type | Feed type, e.g. application/atom+xml | 


## `FeedLinks`

Collection of feeds including both url and type
```csharp
public class Octokit.FeedLinks

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `FeedLink` | CurrentUser | The private timeline for the authenticated user | 
| `FeedLink` | CurrentUserActor | The private timeline for activity created by the authenticated user | 
| `FeedLink` | CurrentUserOrganization | The private timeline for the authenticated user for a given organization, using URI template | 
| `FeedLink` | CurrentUserPublic | The public timeline for the authenticated user | 
| `String` | DebuggerDisplay |  | 
| `FeedLink` | Timeline | The GitHub global public timeline | 
| `FeedLink` | User | The public timeline for any user, using URI template | 


## `FeedsClient`

A client for GitHub's Feeds API.
```csharp
public class Octokit.FeedsClient
    : ApiClient, IFeedsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Feed>` | GetFeeds() | Gets all the feeds available to the authenticating user | 


## `FileMode`

The file mode to associate with a tree item
```csharp
public static class Octokit.FileMode

```

Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Executable | Mark the tree item as an executable (applicable to blobs only) | 
| `String` | File | Mark the tree item as a file (applicable to blobs only) | 
| `String` | Subdirectory | Mark the tree item as a subdirectory (applicable to trees only) | 
| `String` | Submodule | Mark the tree item as a submodule (applicable to commits only) | 
| `String` | Symlink | Mark the tree item as a symlink (applicable to blobs only) | 


## `FollowersClient`

A client for GitHub's User Followers API
```csharp
public class Octokit.FollowersClient
    : ApiClient, IFollowersClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Boolean>` | Follow(`String` login) | Follow a user | 
| `Task<IReadOnlyList<User>>` | GetAll(`String` login) | List a user’s followers | 
| `Task<IReadOnlyList<User>>` | GetAll(`String` login, `ApiOptions` options) | List a user’s followers | 
| `Task<IReadOnlyList<User>>` | GetAllFollowing(`String` login) | List who a user is following | 
| `Task<IReadOnlyList<User>>` | GetAllFollowing(`String` login, `ApiOptions` options) | List who a user is following | 
| `Task<IReadOnlyList<User>>` | GetAllFollowingForCurrent() | List who the authenticated user is following | 
| `Task<IReadOnlyList<User>>` | GetAllFollowingForCurrent(`ApiOptions` options) | List who the authenticated user is following | 
| `Task<IReadOnlyList<User>>` | GetAllForCurrent() | List the authenticated user’s followers | 
| `Task<IReadOnlyList<User>>` | GetAllForCurrent(`ApiOptions` options) | List the authenticated user’s followers | 
| `Task<Boolean>` | IsFollowing(`String` login, `String` following) | Check if one user follows another user | 
| `Task<Boolean>` | IsFollowingForCurrent(`String` following) | Check if the authenticated user follows another user | 
| `Task` | Unfollow(`String` login) | Unfollow a user | 


## `ForbiddenException`

Represents a HTTP 403 - Forbidden response returned from the API.
```csharp
public class Octokit.ForbiddenException
    : ApiException, ISerializable, _Exception

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Message |  | 


## `ForkEventPayload`

```csharp
public class Octokit.ForkEventPayload
    : ActivityPayload

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Repository` | Forkee |  | 


## `ForkQualifier`

https://help.github.com/articles/searching-repositories#forks  Specifying whether forked repositories should be included in results or not.
```csharp
public enum Octokit.ForkQualifier
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | OnlyForks | only search for forked repos | 
| `1` | IncludeForks | include forked repos into the search | 


## `FormUrlEncodedParameters`

Base class for classes which represent UrlFormEncoded parameters to certain API endpoints.
```csharp
public abstract class Octokit.FormUrlEncodedParameters

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ToFormUrlEncodedParameterString() | Converts the derived object into a UrlFormEncoded parameter string containing named parameters and their json serialized values  This format is required for particular API calls (eg the GitHub Enterprise Management Console API) that take a parameter formatted as json but not in the request body | 


## `GeneratedRouteAttribute`

```csharp
public class Octokit.GeneratedRouteAttribute
    : Attribute, _Attribute

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Path |  | 
| `String` | Verb |  | 


## `Gist`

```csharp
public class Octokit.Gist

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Comments | The number of comments on this [Octokit.Gist](Octokit#gist). | 
| `String` | CommentsUrl | A url to retrieve the comments for this [Octokit.Gist](Octokit#gist). | 
| `DateTimeOffset` | CreatedAt | The `System.DateTimeOffset` for when this [Octokit.Gist](Octokit#gist) was created. | 
| `String` | DebuggerDisplay |  | 
| `String` | Description | A description of the [Octokit.Gist](Octokit#gist). | 
| `IReadOnlyDictionary<String, GistFile>` | Files | A `System.Collections.Generic.IDictionary`2` containing all [Octokit.GistFile](Octokit#gistfile)s in this [Octokit.Gist](Octokit#gist). | 
| `IReadOnlyList<GistFork>` | Forks | A `System.Collections.Generic.IList`1` of all [Octokit.GistFork](Octokit#gistfork) that exist for this [Octokit.Gist](Octokit#gist). | 
| `String` | GitPullUrl | The git url to pull from to retrieve the contents for this [Octokit.Gist](Octokit#gist). | 
| `String` | GitPushUrl | The git url to push to when changing this [Octokit.Gist](Octokit#gist). | 
| `IReadOnlyList<GistHistory>` | History | A `System.Collections.Generic.IList`1` of all [Octokit.GistHistory](Octokit#gisthistory) containing the full history for this [Octokit.Gist](Octokit#gist). | 
| `String` | HtmlUrl | URL to view the gist on gist.github.com. | 
| `String` | Id | The Id of this [Octokit.Gist](Octokit#gist). | 
| `String` | NodeId | GraphQL Node Id | 
| `User` | Owner | The [Octokit.User](Octokit#user) who owns this [Octokit.Gist](Octokit#gist). | 
| `Boolean` | Public | Indicates if the [Octokit.Gist](Octokit#gist) is private or public. | 
| `DateTimeOffset` | UpdatedAt | The `System.DateTimeOffset` for when this [Octokit.Gist](Octokit#gist) was last updated. | 
| `String` | Url | The API URL for this [Octokit.Gist](Octokit#gist). | 


## `GistChangeStatus`

Used by [Octokit.GistHistory](Octokit#gisthistory) to indicate the level of change.
```csharp
public class Octokit.GistChangeStatus

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Additions | The number of additions that occurred as part of this change. | 
| `String` | DebuggerDisplay |  | 
| `Int32` | Deletions | The number of deletions that occurred as part of this change. | 
| `Int32` | Total | The total number of changes. | 


## `GistComment`

```csharp
public class Octokit.GistComment

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Body | The body of this gist comment. | 
| `DateTimeOffset` | CreatedAt | The date this comment was created. | 
| `String` | DebuggerDisplay |  | 
| `Int32` | Id | The gist comment id. | 
| `String` | NodeId | GraphQL Node Id | 
| `Nullable<DateTimeOffset>` | UpdatedAt | The date this comment was last updated. | 
| `String` | Url | The URL for this gist comment. | 
| `User` | User | The user that created this gist comment. | 


## `GistCommentsClient`

A client for GitHub's Gist Comments API.
```csharp
public class Octokit.GistCommentsClient
    : ApiClient, IGistCommentsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<GistComment>` | Create(`String` gistId, `String` comment) | Creates a comment for the gist with the specified id. | 
| `Task` | Delete(`String` gistId, `Int32` commentId) | Deletes the comment with the specified gist- and comment id. | 
| `Task<GistComment>` | Get(`String` gistId, `Int32` commentId) | Gets a single comment by gist- and comment id. | 
| `Task<IReadOnlyList<GistComment>>` | GetAllForGist(`String` gistId) | Gets all comments for the gist with the specified id. | 
| `Task<IReadOnlyList<GistComment>>` | GetAllForGist(`String` gistId, `ApiOptions` options) | Gets all comments for the gist with the specified id. | 
| `Task<GistComment>` | Update(`String` gistId, `Int32` commentId, `String` comment) | Updates the comment with the specified gist- and comment id. | 


## `GistFile`

```csharp
public class Octokit.GistFile

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Content | The text content of the file. | 
| `String` | DebuggerDisplay |  | 
| `String` | Filename | The name of the file | 
| `String` | Language | The programming language of the file, if any. | 
| `String` | RawUrl | The url to download the file. | 
| `Int32` | Size | The size in bytes of the file. | 
| `String` | Type | The mime type of the file | 


## `GistFileUpdate`

Used as part of a [Octokit.GistUpdate](Octokit#gistupdate) to update the name or contents of an existing gist file
```csharp
public class Octokit.GistFileUpdate

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Content | Gets or sets the content. | 
| `String` | DebuggerDisplay |  | 
| `String` | NewFileName | Gets or sets the new name of the file. | 


## `GistFork`

```csharp
public class Octokit.GistFork

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `DateTimeOffset` | CreatedAt | The `System.DateTimeOffset` for when this [Octokit.Gist](Octokit#gist) was created. | 
| `String` | DebuggerDisplay |  | 
| `String` | NodeId | GraphQL Node Id | 
| `String` | Url | The API URL for this [Octokit.GistFork](Octokit#gistfork). | 
| `User` | User | The [Octokit.GistFork.User](Octokit.GistFork#user) that created this [Octokit.GistFork](Octokit#gistfork) | 


## `GistHistory`

A historical version of a [Octokit.Gist](Octokit#gist)
```csharp
public class Octokit.GistHistory

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `GistChangeStatus` | ChangeStatus | A [Octokit.GistHistory](Octokit#gisthistory) that represents the level of change for this [Octokit.GistHistory](Octokit#gisthistory). | 
| `DateTimeOffset` | CommittedAt | The `System.DateTimeOffset` the version was created. | 
| `String` | DebuggerDisplay |  | 
| `String` | Url | The url that can be used by the API to retrieve this version of the [Octokit.Gist](Octokit#gist). | 
| `User` | User | The [Octokit.GistHistory.User](Octokit.GistHistory#user) who create this version. | 
| `String` | Version | A git sha representing the version. | 


## `GistRequest`

Used to request Gists since a certain date.
```csharp
public class Octokit.GistRequest
    : RequestParameters

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `DateTimeOffset` | Since | Gets or sets the date for which only gists updated at or after this time are returned. | 


## `GistsClient`

A client for GitHub's Gists API.
```csharp
public class Octokit.GistsClient
    : ApiClient, IGistsClient

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IGistCommentsClient` | Comment |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Gist>` | Create(`NewGist` newGist) | Creates a new gist | 
| `Task` | Delete(`String` id) | Deletes a gist | 
| `Task<Gist>` | Edit(`String` id, `GistUpdate` gistUpdate) | Edits a gist | 
| `Task<Gist>` | Fork(`String` id) | Creates a fork of a gist | 
| `Task<Gist>` | Get(`String` id) | Gets a gist | 
| `Task<IReadOnlyList<Gist>>` | GetAll() | List the authenticated user’s gists or if called anonymously,  this will return all public gists | 
| `Task<IReadOnlyList<Gist>>` | GetAll(`ApiOptions` options) | List the authenticated user’s gists or if called anonymously,  this will return all public gists | 
| `Task<IReadOnlyList<Gist>>` | GetAll(`DateTimeOffset` since) | List the authenticated user’s gists or if called anonymously,  this will return all public gists | 
| `Task<IReadOnlyList<Gist>>` | GetAll(`DateTimeOffset` since, `ApiOptions` options) | List the authenticated user’s gists or if called anonymously,  this will return all public gists | 
| `Task<IReadOnlyList<GistHistory>>` | GetAllCommits(`String` id) | List gist commits | 
| `Task<IReadOnlyList<GistHistory>>` | GetAllCommits(`String` id, `ApiOptions` options) | List gist commits | 
| `Task<IReadOnlyList<GistFork>>` | GetAllForks(`String` id) | List gist forks | 
| `Task<IReadOnlyList<GistFork>>` | GetAllForks(`String` id, `ApiOptions` options) | List gist forks | 
| `Task<IReadOnlyList<Gist>>` | GetAllForUser(`String` user) | List a user's gists | 
| `Task<IReadOnlyList<Gist>>` | GetAllForUser(`String` user, `ApiOptions` options) | List a user's gists | 
| `Task<IReadOnlyList<Gist>>` | GetAllForUser(`String` user, `DateTimeOffset` since) | List a user's gists | 
| `Task<IReadOnlyList<Gist>>` | GetAllForUser(`String` user, `DateTimeOffset` since, `ApiOptions` options) | List a user's gists | 
| `Task<IReadOnlyList<Gist>>` | GetAllPublic() | Lists all public gists | 
| `Task<IReadOnlyList<Gist>>` | GetAllPublic(`ApiOptions` options) | Lists all public gists | 
| `Task<IReadOnlyList<Gist>>` | GetAllPublic(`DateTimeOffset` since) | Lists all public gists | 
| `Task<IReadOnlyList<Gist>>` | GetAllPublic(`DateTimeOffset` since, `ApiOptions` options) | Lists all public gists | 
| `Task<IReadOnlyList<Gist>>` | GetAllStarred() | List the authenticated user’s starred gists | 
| `Task<IReadOnlyList<Gist>>` | GetAllStarred(`ApiOptions` options) | List the authenticated user’s starred gists | 
| `Task<IReadOnlyList<Gist>>` | GetAllStarred(`DateTimeOffset` since) | List the authenticated user’s starred gists | 
| `Task<IReadOnlyList<Gist>>` | GetAllStarred(`DateTimeOffset` since, `ApiOptions` options) | List the authenticated user’s starred gists | 
| `Task<Boolean>` | IsStarred(`String` id) | Checks if the gist is starred | 
| `Task` | Star(`String` id) | Stars a gist | 
| `Task` | Unstar(`String` id) | Unstars a gist | 


## `GistUpdate`

Used to update a gist and its contents.
```csharp
public class Octokit.GistUpdate

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | Description |  | 
| `IDictionary<String, GistFileUpdate>` | Files | Gets a dictionary of gist files to update. | 


## `GitDatabaseClient`

A client for GitHub's Git Database API. Gives you access to read and write raw Git objects and to list and update your references.
```csharp
public class Octokit.GitDatabaseClient
    : ApiClient, IGitDatabaseClient

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IBlobsClient` | Blob |  | 
| `ICommitsClient` | Commit |  | 
| `IReferencesClient` | Reference |  | 
| `ITagsClient` | Tag |  | 
| `ITreesClient` | Tree |  | 


## `GitHubApp`

Represents a GitHub application.
```csharp
public class Octokit.GitHubApp

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `DateTimeOffset` | CreatedAt | Date the GitHub App was created. | 
| `String` | DebuggerDisplay |  | 
| `String` | Description | The Description of the GitHub App. | 
| `String` | ExternalUrl | The URL to the GitHub App's external website. | 
| `String` | HtmlUrl | The URL to view the GitHub App on GitHub | 
| `Int64` | Id | The Id of the GitHub App. | 
| `String` | Name | The Name of the GitHub App. | 
| `User` | Owner | The Owner of the GitHub App. | 
| `DateTimeOffset` | UpdatedAt | Date the GitHub App was last updated. | 


## `GitHubAppInstallationsClient`

A client for GitHub Applications Installations API.
```csharp
public class Octokit.GitHubAppInstallationsClient
    : ApiClient, IGitHubAppInstallationsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<RepositoriesResponse>` | GetAllRepositoriesForCurrent() | List repositories of the authenticated GitHub App Installation (requires GitHubApp Installation-Token auth). | 
| `Task<RepositoriesResponse>` | GetAllRepositoriesForCurrent(`ApiOptions` options) | List repositories of the authenticated GitHub App Installation (requires GitHubApp Installation-Token auth). | 
| `Task<RepositoriesResponse>` | GetAllRepositoriesForCurrentUser(`Int64` installationId) | List repositories accessible to the user for an installation (requires GitHubApp User-To-Server Auth). | 
| `Task<RepositoriesResponse>` | GetAllRepositoriesForCurrentUser(`Int64` installationId, `ApiOptions` options) | List repositories accessible to the user for an installation (requires GitHubApp User-To-Server Auth). | 


## `GitHubAppsClient`

A client for GitHub Applications API.
```csharp
public class Octokit.GitHubAppsClient
    : ApiClient, IGitHubAppsClient

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IGitHubAppInstallationsClient` | Installation | Access GitHub's Apps Installations API. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<AccessToken>` | CreateInstallationToken(`Int64` installationId) | Create a time bound access token for a GitHubApp Installation that can be used to access other API endpoints (requires GitHubApp auth). | 
| `Task<GitHubApp>` | Get(`String` slug) | Get a single GitHub App (if private, requires Personal Access Token or GitHubApp auth) | 
| `Task<IReadOnlyList<Installation>>` | GetAllInstallationsForCurrent() | List installations of the authenticated GitHub App (requires GitHubApp auth). | 
| `Task<IReadOnlyList<Installation>>` | GetAllInstallationsForCurrent(`ApiOptions` options) | List installations of the authenticated GitHub App (requires GitHubApp auth). | 
| `Task<InstallationsResponse>` | GetAllInstallationsForCurrentUser() | List installations for the currently authenticated user (requires GitHubApp User-To-Server Auth). | 
| `Task<InstallationsResponse>` | GetAllInstallationsForCurrentUser(`ApiOptions` options) | List installations for the currently authenticated user (requires GitHubApp User-To-Server Auth). | 
| `Task<GitHubApp>` | GetCurrent() | Returns the GitHub App associated with the authentication credentials used (requires GitHubApp auth). | 
| `Task<Installation>` | GetInstallationForCurrent(`Int64` installationId) | Get a single GitHub App Installation (requires GitHubApp auth). | 
| `Task<Installation>` | GetOrganizationInstallationForCurrent(`String` organization) | Enables an authenticated GitHub App to find the organization's installation information (requires GitHubApp auth). | 
| `Task<Installation>` | GetRepositoryInstallationForCurrent(`String` owner, `String` repo) | Enables an authenticated GitHub App to find the repository's installation information (requires GitHubApp auth). | 
| `Task<Installation>` | GetRepositoryInstallationForCurrent(`Int64` repositoryId) | Enables an authenticated GitHub App to find the repository's installation information (requires GitHubApp auth). | 
| `Task<Installation>` | GetUserInstallationForCurrent(`String` user) | Enables an authenticated GitHub App to find the users's installation information (requires GitHubApp auth). | 


## `GitHubClient`

A Client for the GitHub API v3. You can read more about the api here: http://developer.github.com.
```csharp
public class Octokit.GitHubClient
    : IGitHubClient, IApiInfoProvider

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IActivitiesClient` | Activity | Access GitHub's Activity API. | 
| `IAuthorizationsClient` | Authorization | Access GitHub's Authorization API. | 
| `Uri` | BaseAddress | The base address of the GitHub API. This defaults to https://api.github.com,  but you can change it if needed (to talk to a GitHub:Enterprise server for instance). | 
| `IChecksClient` | Check | Access GitHub's Checks API | 
| `IConnection` | Connection | Provides a client connection to make rest requests to HTTP endpoints. | 
| `Credentials` | Credentials | Convenience property for getting and setting credentials. | 
| `IEnterpriseClient` | Enterprise | Access GitHub's Enterprise API. | 
| `IGistsClient` | Gist | Access GitHub's Gists API. | 
| `IGitDatabaseClient` | Git | Access GitHub's Git Data API. | 
| `IGitHubAppsClient` | GitHubApps | Access GitHub's Apps API. | 
| `IIssuesClient` | Issue | Access GitHub's Issue API. | 
| `IMigrationClient` | Migration | Access GitHub's Migration API. | 
| `IMiscellaneousClient` | Miscellaneous | Access GitHub's Miscellaneous API. | 
| `IOauthClient` | Oauth | Access GitHub's OAuth API. | 
| `IOrganizationsClient` | Organization | Access GitHub's Organizations API. | 
| `IPullRequestsClient` | PullRequest | Access GitHub's Pull Requests API. | 
| `IReactionsClient` | Reaction | Access GitHub's Reactions API | 
| `IRepositoriesClient` | Repository | Access GitHub's Repositories API. | 
| `ISearchClient` | Search | Access GitHub's Search API. | 
| `IUsersClient` | User | Access GitHub's Users API. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `ApiInfo` | GetLastApiInfo() | Gets the latest API Info - this will be null if no API calls have been made | 
| `void` | SetRequestTimeout(`TimeSpan` timeout) | Set the GitHub Api request timeout.  Useful to set a specific timeout for lengthy operations, such as uploading release assets | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Uri` | GitHubApiUrl | The base address for the GitHub API | 
| `Uri` | GitHubDotComUrl |  | 


## `GitHubCommit`

An enhanced git commit containing links to additional resources
```csharp
public class Octokit.GitHubCommit
    : GitReference

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Author` | Author | Gets the GitHub account information for the commit author. It attempts to match the email  address used in the commit with the email addresses registered with the GitHub account.  If no account corresponds to the commit email, then this property is null. | 
| `String` | CommentsUrl |  | 
| `Commit` | Commit |  | 
| `Author` | Committer | Gets the GitHub account information for the commit committer. It attempts to match the email  address used in the commit with the email addresses registered with the GitHub account.  If no account corresponds to the commit email, then this property is null. | 
| `IReadOnlyList<GitHubCommitFile>` | Files |  | 
| `String` | HtmlUrl |  | 
| `IReadOnlyList<GitReference>` | Parents |  | 
| `GitHubCommitStats` | Stats |  | 


## `GitHubCommitFile`

The affected files in a [Octokit.GitHubCommit](Octokit#githubcommit).
```csharp
public class Octokit.GitHubCommitFile

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Additions | Number of additions performed on the file. | 
| `String` | BlobUrl | The url to the file blob. | 
| `Int32` | Changes | Number of changes performed on the file. | 
| `String` | ContentsUrl | The url to file contents API. | 
| `String` | DebuggerDisplay |  | 
| `Int32` | Deletions | Number of deletions performed on the file. | 
| `String` | Filename | The name of the file | 
| `String` | Patch | The patch associated with the commit | 
| `String` | PreviousFileName | The previous filename for a renamed file. | 
| `String` | RawUrl | The raw url to download the file. | 
| `String` | Sha | The SHA of the file. | 
| `String` | Status | File status, like modified, added, deleted. | 


## `GitHubCommitStats`

An enhanced git commit containing links to additional resources
```csharp
public class Octokit.GitHubCommitStats

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Additions | The number of additions made within the commit | 
| `String` | DebuggerDisplay |  | 
| `Int32` | Deletions | The number of deletions made within the commit | 
| `Int32` | Total | The total number of modifications within the commit | 


## `GitIgnoreTemplate`

```csharp
public class Octokit.GitIgnoreTemplate

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | Name |  | 
| `String` | Source |  | 


## `GitReference`

```csharp
public class Octokit.GitReference

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | Label | The reference label. | 
| `String` | NodeId | GraphQL Node Id | 
| `String` | Ref | The reference identifier. | 
| `Repository` | Repository | The repository associated with this reference. | 
| `String` | Sha | The sha value of the reference. | 
| `String` | Url | The URL associated with this reference. | 
| `User` | User | The user associated with this reference. | 


## `GitTag`

```csharp
public class Octokit.GitTag
    : GitReference

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Message |  | 
| `TagObject` | Object |  | 
| `String` | Tag |  | 
| `Committer` | Tagger |  | 
| `Verification` | Verification |  | 


## `GpgKey`

```csharp
public class Octokit.GpgKey

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | CanCertify |  | 
| `Boolean` | CanEncryptCommunications |  | 
| `Boolean` | CanEncryptStorage |  | 
| `Boolean` | CanSign |  | 
| `DateTimeOffset` | CreatedAt |  | 
| `String` | DebuggerDisplay |  | 
| `IReadOnlyList<EmailAddress>` | Emails |  | 
| `Nullable<DateTimeOffset>` | ExpiresAt |  | 
| `Int32` | Id |  | 
| `String` | KeyId |  | 
| `Nullable<Int32>` | PrimaryKeyId |  | 
| `String` | PublicKey |  | 
| `IReadOnlyList<GpgKey>` | Subkeys |  | 


## `HttpClientExtensions`

```csharp
public static class Octokit.HttpClientExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<IResponse>` | Send(this `IHttpClient` httpClient, `IRequest` request) |  | 


## `IActivitiesClient`

A client for GitHub's Activity API.
```csharp
public interface Octokit.IActivitiesClient

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEventsClient` | Events | Client for the Events API | 
| `IFeedsClient` | Feeds | Client for the Feeds API | 
| `INotificationsClient` | Notifications | Client for the Notifications API | 
| `IStarredClient` | Starring | Client for the Starring API | 
| `IWatchedClient` | Watching | Client for the Watching API | 


## `IApiConnection`

A connection for making API requests against URI endpoints.  Provides type-friendly convenience methods that wrap [Octokit.IConnection](Octokit#iconnection) methods.
```csharp
public interface Octokit.IApiConnection

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IConnection` | Connection | The underlying connection. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task` | Delete(`Uri` uri) | Deletes the API object at the specified URI. | 
| `Task` | Delete(`Uri` uri, `String` twoFactorAuthenticationCode) | Deletes the API object at the specified URI. | 
| `Task` | Delete(`Uri` uri, `Object` data) | Deletes the API object at the specified URI. | 
| `Task` | Delete(`Uri` uri, `Object` data, `String` accepts) | Deletes the API object at the specified URI. | 
| `Task<T>` | Delete(`Uri` uri, `Object` data) | Deletes the API object at the specified URI. | 
| `Task<T>` | Delete(`Uri` uri, `String` accepts) | Deletes the API object at the specified URI. | 
| `Task<T>` | Delete(`Uri` uri, `Object` data, `String` accepts) | Deletes the API object at the specified URI. | 
| `Task<T>` | Get(`Uri` uri) | Gets the API resource at the specified URI. | 
| `Task<T>` | Get(`Uri` uri, `IDictionary<String, String>` parameters) | Gets the API resource at the specified URI. | 
| `Task<T>` | Get(`Uri` uri, `IDictionary<String, String>` parameters, `String` accepts) | Gets the API resource at the specified URI. | 
| `Task<IReadOnlyList<T>>` | GetAll(`Uri` uri) | Gets all API resources in the list at the specified URI. | 
| `Task<IReadOnlyList<T>>` | GetAll(`Uri` uri, `ApiOptions` options) | Gets all API resources in the list at the specified URI. | 
| `Task<IReadOnlyList<T>>` | GetAll(`Uri` uri, `IDictionary<String, String>` parameters) | Gets all API resources in the list at the specified URI. | 
| `Task<IReadOnlyList<T>>` | GetAll(`Uri` uri, `String` accepts) | Gets all API resources in the list at the specified URI. | 
| `Task<IReadOnlyList<T>>` | GetAll(`Uri` uri, `IDictionary<String, String>` parameters, `ApiOptions` options) | Gets all API resources in the list at the specified URI. | 
| `Task<IReadOnlyList<T>>` | GetAll(`Uri` uri, `IDictionary<String, String>` parameters, `String` accepts) | Gets all API resources in the list at the specified URI. | 
| `Task<IReadOnlyList<T>>` | GetAll(`Uri` uri, `IDictionary<String, String>` parameters, `String` accepts, `ApiOptions` options) | Gets all API resources in the list at the specified URI. | 
| `Task<String>` | GetHtml(`Uri` uri, `IDictionary<String, String>` parameters) | Gets the HTML content of the API resource at the specified URI. | 
| `Task<IReadOnlyList<T>>` | GetQueuedOperation(`Uri` uri, `CancellationToken` cancellationToken) | Executes a GET to the API object at the specified URI. This operation is appropriate for API calls which  queue long running calculations and return a collection of a resource.  It expects the API to respond with an initial 202 Accepted, and queries again until a 200 OK is received.  It returns an empty collection if it receives a 204 No Content response. | 
| `Task<Byte[]>` | GetRaw(`Uri` uri, `IDictionary<String, String>` parameters) | Gets the raw content of the API resource at the specified URI. | 
| `Task` | Patch(`Uri` uri) | Updates the API resource at the specified URI. | 
| `Task` | Patch(`Uri` uri, `String` accepts) | Updates the API resource at the specified URI. | 
| `Task<T>` | Patch(`Uri` uri, `Object` data) | Updates the API resource at the specified URI. | 
| `Task<T>` | Patch(`Uri` uri, `Object` data, `String` accepts) | Updates the API resource at the specified URI. | 
| `Task` | Post(`Uri` uri, `CancellationToken` cancellationToken = null) | Creates a new API resource in the list at the specified URI. | 
| `Task<T>` | Post(`Uri` uri, `CancellationToken` cancellationToken = null) | Creates a new API resource in the list at the specified URI. | 
| `Task<T>` | Post(`Uri` uri, `Object` data, `CancellationToken` cancellationToken = null) | Creates a new API resource in the list at the specified URI. | 
| `Task<T>` | Post(`Uri` uri, `Object` data, `String` accepts, `CancellationToken` cancellationToken = null) | Creates a new API resource in the list at the specified URI. | 
| `Task<T>` | Post(`Uri` uri, `Object` data, `String` accepts, `String` contentType, `CancellationToken` cancellationToken = null) | Creates a new API resource in the list at the specified URI. | 
| `Task<T>` | Post(`Uri` uri, `Object` data, `String` accepts, `String` contentType, `String` twoFactorAuthenticationCode, `CancellationToken` cancellationToken = null) | Creates a new API resource in the list at the specified URI. | 
| `Task<T>` | Post(`Uri` uri, `Object` data, `String` accepts, `String` contentType, `TimeSpan` timeout, `CancellationToken` cancellationToken = null) | Creates a new API resource in the list at the specified URI. | 
| `Task` | Put(`Uri` uri) | Creates or replaces the API resource at the specified URI | 
| `Task<T>` | Put(`Uri` uri, `Object` data) | Creates or replaces the API resource at the specified URI | 
| `Task<T>` | Put(`Uri` uri, `Object` data, `String` twoFactorAuthenticationCode) | Creates or replaces the API resource at the specified URI | 
| `Task<T>` | Put(`Uri` uri, `Object` data, `String` twoFactorAuthenticationCode, `String` accepts) | Creates or replaces the API resource at the specified URI | 


## `IApiInfoProvider`

Provides a property for the Last recorded API information
```csharp
public interface Octokit.IApiInfoProvider

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `ApiInfo` | GetLastApiInfo() | Gets the latest API Info - this will be null if no API calls have been made | 


## `IApiPagination`

Used to paginate through API response results.
```csharp
public interface Octokit.IApiPagination

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<IReadOnlyList<T>>` | GetAllPages(`Func<Task<IReadOnlyPagedCollection<T>>>` getFirstPage, `Uri` uri) | Paginate a request to asynchronous fetch the results until no more are returned | 


## `IApiResponse<T>`

A response from an API call that includes the deserialized object instance.
```csharp
public interface Octokit.IApiResponse<T>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `T` | Body | Object deserialized from the JSON response body. | 
| `IResponse` | HttpResponse | The original non-deserialized http response. | 


## `IAssigneesClient`

A client for GitHub's Issue Assignees API.
```csharp
public interface Octokit.IAssigneesClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Issue>` | AddAssignees(`String` owner, `String` name, `Int32` number, `AssigneesUpdate` assignees) | Add assignees to a specified Issue. | 
| `Task<Boolean>` | CheckAssignee(`String` owner, `String` name, `String` assignee) | Checks to see if a user is an assignee for a repository. | 
| `Task<Boolean>` | CheckAssignee(`Int64` repositoryId, `String` assignee) | Checks to see if a user is an assignee for a repository. | 
| `Task<IReadOnlyList<User>>` | GetAllForRepository(`String` owner, `String` name) | Gets all the available assignees (owner + collaborators) to which issues may be assigned. | 
| `Task<IReadOnlyList<User>>` | GetAllForRepository(`Int64` repositoryId) | Gets all the available assignees (owner + collaborators) to which issues may be assigned. | 
| `Task<IReadOnlyList<User>>` | GetAllForRepository(`String` owner, `String` name, `ApiOptions` options) | Gets all the available assignees (owner + collaborators) to which issues may be assigned. | 
| `Task<IReadOnlyList<User>>` | GetAllForRepository(`Int64` repositoryId, `ApiOptions` options) | Gets all the available assignees (owner + collaborators) to which issues may be assigned. | 
| `Task<Issue>` | RemoveAssignees(`String` owner, `String` name, `Int32` number, `AssigneesUpdate` assignees) | Remove assignees from a specified Issue. | 


## `IAuthorizationsClient`

A client for GitHub's OAuth API.
```csharp
public interface Octokit.IAuthorizationsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<ApplicationAuthorization>` | CheckApplicationAuthentication(`String` clientId, `String` accessToken) | Checks the validity of an OAuth token without running afoul of normal rate limits for failed login attempts. | 
| `Task<ApplicationAuthorization>` | Create(`NewAuthorization` newAuthorization) | Creates a new personal token for the authenticated user. | 
| `Task<ApplicationAuthorization>` | Create(`NewAuthorization` newAuthorization, `String` twoFactorAuthenticationCode) | Creates a new personal token for the authenticated user. | 
| `Task<ApplicationAuthorization>` | Create(`String` clientId, `String` clientSecret, `NewAuthorization` newAuthorization) | Creates a new personal token for the authenticated user. | 
| `Task<ApplicationAuthorization>` | Create(`String` clientId, `String` clientSecret, `NewAuthorization` newAuthorization, `String` twoFactorAuthenticationCode) | Creates a new personal token for the authenticated user. | 
| `Task` | Delete(`Int32` id) | Deletes the specified [Octokit.Authorization](Octokit#authorization). | 
| `Task` | Delete(`Int32` id, `String` twoFactorAuthenticationCode) | Deletes the specified [Octokit.Authorization](Octokit#authorization). | 
| `Task<Authorization>` | Get(`Int32` id) | Gets a specific [Octokit.Authorization](Octokit#authorization) for the authenticated user. | 
| `Task<IReadOnlyList<Authorization>>` | GetAll() | Gets all [Octokit.Authorization](Octokit#authorization)s for the authenticated user. | 
| `Task<IReadOnlyList<Authorization>>` | GetAll(`ApiOptions` options) | Gets all [Octokit.Authorization](Octokit#authorization)s for the authenticated user. | 
| `Task<ApplicationAuthorization>` | GetOrCreateApplicationAuthentication(`String` clientId, `String` clientSecret, `NewAuthorization` newAuthorization) | Creates a new authorization for the specified OAuth application if an authorization for that application doesn’t already  exist for the user; otherwise, returns the user’s existing authorization for that application. | 
| `Task<ApplicationAuthorization>` | GetOrCreateApplicationAuthentication(`String` clientId, `String` clientSecret, `NewAuthorization` newAuthorization, `String` twoFactorAuthenticationCode) | Creates a new authorization for the specified OAuth application if an authorization for that application doesn’t already  exist for the user; otherwise, returns the user’s existing authorization for that application. | 
| `Task<ApplicationAuthorization>` | ResetApplicationAuthentication(`String` clientId, `String` accessToken) | Resets a valid OAuth token for an OAuth application without end user involvement. | 
| `Task` | RevokeApplicationAuthentication(`String` clientId, `String` accessToken) | Revokes a single OAuth token for an OAuth application. | 
| `Task<Authorization>` | Update(`Int32` id, `AuthorizationUpdate` authorizationUpdate) | Updates the specified [Octokit.Authorization](Octokit#authorization). | 


## `IBlobsClient`

A client for GitHub's Git Blobs API.
```csharp
public interface Octokit.IBlobsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<BlobReference>` | Create(`String` owner, `String` name, `NewBlob` newBlob) | Creates a new Blob | 
| `Task<BlobReference>` | Create(`Int64` repositoryId, `NewBlob` newBlob) | Creates a new Blob | 
| `Task<Blob>` | Get(`String` owner, `String` name, `String` reference) | Gets a single Blob by SHA. | 
| `Task<Blob>` | Get(`Int64` repositoryId, `String` reference) | Gets a single Blob by SHA. | 


## `ICheckRunsClient`

A client for GitHub's Check Runs API
```csharp
public interface Octokit.ICheckRunsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<CheckRun>` | Create(`String` owner, `String` name, `NewCheckRun` newCheckRun) | Creates a new check run for a specific commit in a repository | 
| `Task<CheckRun>` | Create(`Int64` repositoryId, `NewCheckRun` newCheckRun) | Creates a new check run for a specific commit in a repository | 
| `Task<CheckRun>` | Get(`String` owner, `String` name, `Int64` checkRunId) | Gets a single check run using its Id | 
| `Task<CheckRun>` | Get(`Int64` repositoryId, `Int64` checkRunId) | Gets a single check run using its Id | 
| `Task<IReadOnlyList<CheckRunAnnotation>>` | GetAllAnnotations(`String` owner, `String` name, `Int64` checkRunId) | Lists annotations for a check run using the check run Id | 
| `Task<IReadOnlyList<CheckRunAnnotation>>` | GetAllAnnotations(`Int64` repositoryId, `Int64` checkRunId) | Lists annotations for a check run using the check run Id | 
| `Task<IReadOnlyList<CheckRunAnnotation>>` | GetAllAnnotations(`String` owner, `String` name, `Int64` checkRunId, `ApiOptions` options) | Lists annotations for a check run using the check run Id | 
| `Task<IReadOnlyList<CheckRunAnnotation>>` | GetAllAnnotations(`Int64` repositoryId, `Int64` checkRunId, `ApiOptions` options) | Lists annotations for a check run using the check run Id | 
| `Task<CheckRunsResponse>` | GetAllForCheckSuite(`String` owner, `String` name, `Int64` checkSuiteId) | Lists check runs for a check suite using its Id | 
| `Task<CheckRunsResponse>` | GetAllForCheckSuite(`Int64` repositoryId, `Int64` checkSuiteId) | Lists check runs for a check suite using its Id | 
| `Task<CheckRunsResponse>` | GetAllForCheckSuite(`String` owner, `String` name, `Int64` checkSuiteId, `CheckRunRequest` checkRunRequest) | Lists check runs for a check suite using its Id | 
| `Task<CheckRunsResponse>` | GetAllForCheckSuite(`Int64` repositoryId, `Int64` checkSuiteId, `CheckRunRequest` checkRunRequest) | Lists check runs for a check suite using its Id | 
| `Task<CheckRunsResponse>` | GetAllForCheckSuite(`String` owner, `String` name, `Int64` checkSuiteId, `CheckRunRequest` checkRunRequest, `ApiOptions` options) | Lists check runs for a check suite using its Id | 
| `Task<CheckRunsResponse>` | GetAllForCheckSuite(`Int64` repositoryId, `Int64` checkSuiteId, `CheckRunRequest` checkRunRequest, `ApiOptions` options) | Lists check runs for a check suite using its Id | 
| `Task<CheckRunsResponse>` | GetAllForReference(`String` owner, `String` name, `String` reference) | Lists check runs for a commit ref. The ref can be a SHA, branch name, or a tag name | 
| `Task<CheckRunsResponse>` | GetAllForReference(`Int64` repositoryId, `String` reference) | Lists check runs for a commit ref. The ref can be a SHA, branch name, or a tag name | 
| `Task<CheckRunsResponse>` | GetAllForReference(`String` owner, `String` name, `String` reference, `CheckRunRequest` checkRunRequest) | Lists check runs for a commit ref. The ref can be a SHA, branch name, or a tag name | 
| `Task<CheckRunsResponse>` | GetAllForReference(`Int64` repositoryId, `String` reference, `CheckRunRequest` checkRunRequest) | Lists check runs for a commit ref. The ref can be a SHA, branch name, or a tag name | 
| `Task<CheckRunsResponse>` | GetAllForReference(`String` owner, `String` name, `String` reference, `CheckRunRequest` checkRunRequest, `ApiOptions` options) | Lists check runs for a commit ref. The ref can be a SHA, branch name, or a tag name | 
| `Task<CheckRunsResponse>` | GetAllForReference(`Int64` repositoryId, `String` reference, `CheckRunRequest` checkRunRequest, `ApiOptions` options) | Lists check runs for a commit ref. The ref can be a SHA, branch name, or a tag name | 
| `Task<CheckRun>` | Update(`String` owner, `String` name, `Int64` checkRunId, `CheckRunUpdate` checkRunUpdate) | Updates a check run for a specific commit in a repository | 
| `Task<CheckRun>` | Update(`Int64` repositoryId, `Int64` checkRunId, `CheckRunUpdate` checkRunUpdate) | Updates a check run for a specific commit in a repository | 


## `IChecksClient`

A client for GitHub's Checks API
```csharp
public interface Octokit.IChecksClient

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `ICheckRunsClient` | Run | A client for GitHub's Check Runs API | 
| `ICheckSuitesClient` | Suite | A client for GitHub's Check Suites API | 


## `ICheckSuitesClient`

A client for GitHub's Check Suites API
```csharp
public interface Octokit.ICheckSuitesClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<CheckSuite>` | Create(`String` owner, `String` name, `NewCheckSuite` newCheckSuite) | Creates a new Check Suite | 
| `Task<CheckSuite>` | Create(`Int64` repositoryId, `NewCheckSuite` newCheckSuite) | Creates a new Check Suite | 
| `Task<CheckSuite>` | Get(`String` owner, `String` name, `Int64` checkSuiteId) | Gets a single Check Suite by Id | 
| `Task<CheckSuite>` | Get(`Int64` repositoryId, `Int64` checkSuiteId) | Gets a single Check Suite by Id | 
| `Task<CheckSuitesResponse>` | GetAllForReference(`String` owner, `String` name, `String` reference) | Lists Check Suites for a commit reference (SHA, branch name or tag name) | 
| `Task<CheckSuitesResponse>` | GetAllForReference(`Int64` repositoryId, `String` reference) | Lists Check Suites for a commit reference (SHA, branch name or tag name) | 
| `Task<CheckSuitesResponse>` | GetAllForReference(`String` owner, `String` name, `String` reference, `CheckSuiteRequest` request) | Lists Check Suites for a commit reference (SHA, branch name or tag name) | 
| `Task<CheckSuitesResponse>` | GetAllForReference(`Int64` repositoryId, `String` reference, `CheckSuiteRequest` request) | Lists Check Suites for a commit reference (SHA, branch name or tag name) | 
| `Task<CheckSuitesResponse>` | GetAllForReference(`String` owner, `String` name, `String` reference, `CheckSuiteRequest` request, `ApiOptions` options) | Lists Check Suites for a commit reference (SHA, branch name or tag name) | 
| `Task<CheckSuitesResponse>` | GetAllForReference(`Int64` repositoryId, `String` reference, `CheckSuiteRequest` request, `ApiOptions` options) | Lists Check Suites for a commit reference (SHA, branch name or tag name) | 
| `Task<Boolean>` | Rerequest(`String` owner, `String` name, `Int64` checkSuiteId) | Triggers GitHub to rerequest an existing check suite, without pushing new code to a repository | 
| `Task<Boolean>` | Rerequest(`Int64` repositoryId, `Int64` checkSuiteId) | Triggers GitHub to rerequest an existing check suite, without pushing new code to a repository | 
| `Task<CheckSuitePreferencesResponse>` | UpdatePreferences(`String` owner, `String` name, `CheckSuitePreferences` preferences) | Updates Check Suites preferences on a repository, such as disabling automatic creation when code is pushed | 
| `Task<CheckSuitePreferencesResponse>` | UpdatePreferences(`Int64` repositoryId, `CheckSuitePreferences` preferences) | Updates Check Suites preferences on a repository, such as disabling automatic creation when code is pushed | 


## `ICommitCommentReactionsClient`

A client for GitHub's Reactions API.
```csharp
public interface Octokit.ICommitCommentReactionsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Reaction>` | Create(`String` owner, `String` name, `Int32` number, `NewReaction` reaction) | Creates a reaction for a specified Commit Comment | 
| `Task<Reaction>` | Create(`Int64` repositoryId, `Int32` number, `NewReaction` reaction) | Creates a reaction for a specified Commit Comment | 
| `Task<IReadOnlyList<Reaction>>` | GetAll(`String` owner, `String` name, `Int32` number) | Get all reactions for a specified Commit Comment | 
| `Task<IReadOnlyList<Reaction>>` | GetAll(`String` owner, `String` name, `Int32` number, `ApiOptions` options) | Get all reactions for a specified Commit Comment | 
| `Task<IReadOnlyList<Reaction>>` | GetAll(`Int64` repositoryId, `Int32` number) | Get all reactions for a specified Commit Comment | 
| `Task<IReadOnlyList<Reaction>>` | GetAll(`Int64` repositoryId, `Int32` number, `ApiOptions` options) | Get all reactions for a specified Commit Comment | 


## `ICommitsClient`

A client for GitHub's Git Commits API.
```csharp
public interface Octokit.ICommitsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Commit>` | Create(`String` owner, `String` name, `NewCommit` commit) | Create a commit for a given repository | 
| `Task<Commit>` | Create(`Int64` repositoryId, `NewCommit` commit) | Create a commit for a given repository | 
| `Task<Commit>` | Get(`String` owner, `String` name, `String` reference) | Gets a commit for a given repository by sha reference | 
| `Task<Commit>` | Get(`Int64` repositoryId, `String` reference) | Gets a commit for a given repository by sha reference | 


## `ICommitStatusClient`

A client for GitHub's Git Repository Status API.
```csharp
public interface Octokit.ICommitStatusClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<CommitStatus>` | Create(`String` owner, `String` name, `String` reference, `NewCommitStatus` newCommitStatus) | Creates a commit status for the specified ref. | 
| `Task<CommitStatus>` | Create(`Int64` repositoryId, `String` reference, `NewCommitStatus` newCommitStatus) | Creates a commit status for the specified ref. | 
| `Task<IReadOnlyList<CommitStatus>>` | GetAll(`String` owner, `String` name, `String` reference) | Retrieves commit statuses for the specified reference. A reference can be a commit SHA, a branch name, or  a tag name. | 
| `Task<IReadOnlyList<CommitStatus>>` | GetAll(`Int64` repositoryId, `String` reference) | Retrieves commit statuses for the specified reference. A reference can be a commit SHA, a branch name, or  a tag name. | 
| `Task<IReadOnlyList<CommitStatus>>` | GetAll(`String` owner, `String` name, `String` reference, `ApiOptions` options) | Retrieves commit statuses for the specified reference. A reference can be a commit SHA, a branch name, or  a tag name. | 
| `Task<IReadOnlyList<CommitStatus>>` | GetAll(`Int64` repositoryId, `String` reference, `ApiOptions` options) | Retrieves commit statuses for the specified reference. A reference can be a commit SHA, a branch name, or  a tag name. | 
| `Task<CombinedCommitStatus>` | GetCombined(`String` owner, `String` name, `String` reference) | Retrieves a combined view of statuses for the specified reference. A reference can be a commit SHA, a branch name, or  a tag name. | 
| `Task<CombinedCommitStatus>` | GetCombined(`Int64` repositoryId, `String` reference) | Retrieves a combined view of statuses for the specified reference. A reference can be a commit SHA, a branch name, or  a tag name. | 


## `IConnection`

A connection for making HTTP requests against URI endpoints.
```csharp
public interface Octokit.IConnection
    : IApiInfoProvider

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Uri` | BaseAddress | Base address for the connection. | 
| `Credentials` | Credentials | Gets or sets the credentials used by the connection. | 
| `ICredentialStore` | CredentialStore | Gets the <seealso cref="T:Octokit.ICredentialStore" /> used to provide credentials for the connection. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<HttpStatusCode>` | Delete(`Uri` uri) | Performs an asynchronous HTTP DELETE request that expects an empty response. | 
| `Task<HttpStatusCode>` | Delete(`Uri` uri, `String` twoFactorAuthenticationCode) | Performs an asynchronous HTTP DELETE request that expects an empty response. | 
| `Task<HttpStatusCode>` | Delete(`Uri` uri, `Object` data) | Performs an asynchronous HTTP DELETE request that expects an empty response. | 
| `Task<HttpStatusCode>` | Delete(`Uri` uri, `Object` data, `String` accepts) | Performs an asynchronous HTTP DELETE request that expects an empty response. | 
| `Task<IApiResponse<T>>` | Delete(`Uri` uri, `Object` data) | Performs an asynchronous HTTP DELETE request that expects an empty response. | 
| `Task<IApiResponse<T>>` | Delete(`Uri` uri, `Object` data, `String` accepts) | Performs an asynchronous HTTP DELETE request that expects an empty response. | 
| `Task<IApiResponse<T>>` | Get(`Uri` uri, `IDictionary<String, String>` parameters, `String` accepts) | Performs an asynchronous HTTP GET request.  Attempts to map the response to an object of type `type` | 
| `Task<IApiResponse<T>>` | Get(`Uri` uri, `IDictionary<String, String>` parameters, `String` accepts, `CancellationToken` cancellationToken) | Performs an asynchronous HTTP GET request.  Attempts to map the response to an object of type `type` | 
| `Task<IApiResponse<T>>` | Get(`Uri` uri, `TimeSpan` timeout) | Performs an asynchronous HTTP GET request.  Attempts to map the response to an object of type `type` | 
| `Task<IApiResponse<String>>` | GetHtml(`Uri` uri, `IDictionary<String, String>` parameters) | Performs an asynchronous HTTP GET request that expects a <seealso cref="T:Octokit.IResponse" /> containing HTML. | 
| `Task<IApiResponse<Byte[]>>` | GetRaw(`Uri` uri, `IDictionary<String, String>` parameters) | Performs an asynchronous HTTP GET request that expects a <seealso cref="T:Octokit.IResponse" /> containing raw data. | 
| `Task<HttpStatusCode>` | Patch(`Uri` uri) | Performs an asynchronous HTTP PATCH request. | 
| `Task<HttpStatusCode>` | Patch(`Uri` uri, `String` accepts) | Performs an asynchronous HTTP PATCH request. | 
| `Task<IApiResponse<T>>` | Patch(`Uri` uri, `Object` body) | Performs an asynchronous HTTP PATCH request. | 
| `Task<IApiResponse<T>>` | Patch(`Uri` uri, `Object` body, `String` accepts) | Performs an asynchronous HTTP PATCH request. | 
| `Task<HttpStatusCode>` | Post(`Uri` uri, `CancellationToken` cancellationToken = null) | Performs an asynchronous HTTP POST request. | 
| `Task<HttpStatusCode>` | Post(`Uri` uri, `Object` body, `String` accepts, `CancellationToken` cancellationToken = null) | Performs an asynchronous HTTP POST request. | 
| `Task<IApiResponse<T>>` | Post(`Uri` uri, `CancellationToken` cancellationToken = null) | Performs an asynchronous HTTP POST request. | 
| `Task<IApiResponse<T>>` | Post(`Uri` uri, `Object` body, `String` accepts, `String` contentType, `IDictionary<String, String>` parameters = null, `CancellationToken` cancellationToken = null) | Performs an asynchronous HTTP POST request. | 
| `Task<IApiResponse<T>>` | Post(`Uri` uri, `Object` body, `String` accepts, `String` contentType, `String` twoFactorAuthenticationCode, `CancellationToken` cancellationToken = null) | Performs an asynchronous HTTP POST request. | 
| `Task<IApiResponse<T>>` | Post(`Uri` uri, `Object` body, `String` accepts, `String` contentType, `TimeSpan` timeout, `CancellationToken` cancellationToken = null) | Performs an asynchronous HTTP POST request. | 
| `Task<IApiResponse<T>>` | Post(`Uri` uri, `Object` body, `String` accepts, `String` contentType, `Uri` baseAddress, `CancellationToken` cancellationToken = null) | Performs an asynchronous HTTP POST request. | 
| `Task<IApiResponse<T>>` | Put(`Uri` uri, `Object` body) | Performs an asynchronous HTTP PUT request.  Attempts to map the response body to an object of type `type` | 
| `Task<IApiResponse<T>>` | Put(`Uri` uri, `Object` body, `String` twoFactorAuthenticationCode) | Performs an asynchronous HTTP PUT request.  Attempts to map the response body to an object of type `type` | 
| `Task<IApiResponse<T>>` | Put(`Uri` uri, `Object` body, `String` twoFactorAuthenticationCode, `String` accepts) | Performs an asynchronous HTTP PUT request.  Attempts to map the response body to an object of type `type` | 
| `Task<HttpStatusCode>` | Put(`Uri` uri) | Performs an asynchronous HTTP PUT request.  Attempts to map the response body to an object of type `type` | 
| `Task<HttpStatusCode>` | Put(`Uri` uri, `String` accepts) | Performs an asynchronous HTTP PUT request.  Attempts to map the response body to an object of type `type` | 
| `void` | SetRequestTimeout(`TimeSpan` timeout) | Set the GitHub Api request timeout. | 


## `ICredentialStore`

Abstraction for interacting with credentials
```csharp
public interface Octokit.ICredentialStore

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Credentials>` | GetCredentials() | Retrieve the credentials from the underlying store | 


## `IDeploymentsClient`

A client for GitHub's Repository Deployments API.  Gets and creates Deployments.
```csharp
public interface Octokit.IDeploymentsClient

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDeploymentStatusClient` | Status | Client for managing deployment status. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Deployment>` | Create(`String` owner, `String` name, `NewDeployment` newDeployment) | Creates a new deployment for the specified repository.  Users with push access can create a deployment for a given ref. | 
| `Task<Deployment>` | Create(`Int64` repositoryId, `NewDeployment` newDeployment) | Creates a new deployment for the specified repository.  Users with push access can create a deployment for a given ref. | 
| `Task<IReadOnlyList<Deployment>>` | GetAll(`String` owner, `String` name) | Gets all the deployments for the specified repository. Any user with pull access  to a repository can view deployments. | 
| `Task<IReadOnlyList<Deployment>>` | GetAll(`Int64` repositoryId) | Gets all the deployments for the specified repository. Any user with pull access  to a repository can view deployments. | 
| `Task<IReadOnlyList<Deployment>>` | GetAll(`String` owner, `String` name, `ApiOptions` options) | Gets all the deployments for the specified repository. Any user with pull access  to a repository can view deployments. | 
| `Task<IReadOnlyList<Deployment>>` | GetAll(`Int64` repositoryId, `ApiOptions` options) | Gets all the deployments for the specified repository. Any user with pull access  to a repository can view deployments. | 


## `IDeploymentStatusClient`

A client for GitHub's Repository Deployment Statuses API.  Gets and creates Deployment Statuses.
```csharp
public interface Octokit.IDeploymentStatusClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<DeploymentStatus>` | Create(`String` owner, `String` name, `Int32` deploymentId, `NewDeploymentStatus` newDeploymentStatus) | Creates a new status for the given deployment. Users with push access can create deployment  statuses for a given deployment. | 
| `Task<DeploymentStatus>` | Create(`Int64` repositoryId, `Int32` deploymentId, `NewDeploymentStatus` newDeploymentStatus) | Creates a new status for the given deployment. Users with push access can create deployment  statuses for a given deployment. | 
| `Task<IReadOnlyList<DeploymentStatus>>` | GetAll(`String` owner, `String` name, `Int32` deploymentId) | Gets all the statuses for the given deployment. Any user with pull access to a repository can  view deployments. | 
| `Task<IReadOnlyList<DeploymentStatus>>` | GetAll(`Int64` repositoryId, `Int32` deploymentId) | Gets all the statuses for the given deployment. Any user with pull access to a repository can  view deployments. | 
| `Task<IReadOnlyList<DeploymentStatus>>` | GetAll(`String` owner, `String` name, `Int32` deploymentId, `ApiOptions` options) | Gets all the statuses for the given deployment. Any user with pull access to a repository can  view deployments. | 
| `Task<IReadOnlyList<DeploymentStatus>>` | GetAll(`Int64` repositoryId, `Int32` deploymentId, `ApiOptions` options) | Gets all the statuses for the given deployment. Any user with pull access to a repository can  view deployments. | 


## `IEnterpriseAdminStatsClient`

A client for GitHub's Enterprise Admin Stats API
```csharp
public interface Octokit.IEnterpriseAdminStatsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<AdminStats>` | GetStatisticsAll() | Gets GitHub Enterprise statistics (must be Site Admin user). | 
| `Task<AdminStatsComments>` | GetStatisticsComments() | Gets GitHub Enterprise Comment statistics (must be Site Admin user). | 
| `Task<AdminStatsGists>` | GetStatisticsGists() | Gets GitHub Enterprise Gist statistics (must be Site Admin user). | 
| `Task<AdminStatsHooks>` | GetStatisticsHooks() | Gets GitHub Enterprise Hook statistics (must be Site Admin user). | 
| `Task<AdminStatsIssues>` | GetStatisticsIssues() | Gets GitHub Enterprise Issue statistics (must be Site Admin user). | 
| `Task<AdminStatsMilestones>` | GetStatisticsMilestones() | Gets GitHub Enterprise Milestone statistics (must be Site Admin user). | 
| `Task<AdminStatsOrgs>` | GetStatisticsOrgs() | Gets GitHub Enterprise Organization statistics (must be Site Admin user). | 
| `Task<AdminStatsPages>` | GetStatisticsPages() | Gets GitHub Enterprise Pages statistics (must be Site Admin user). | 
| `Task<AdminStatsPulls>` | GetStatisticsPulls() | Gets GitHub Enterprise PullRequest statistics (must be Site Admin user). | 
| `Task<AdminStatsRepos>` | GetStatisticsRepos() | Gets GitHub Enterprise Repository statistics (must be Site Admin user). | 
| `Task<AdminStatsUsers>` | GetStatisticsUsers() | Gets GitHub Enterprise User statistics (must be Site Admin user). | 


## `IEnterpriseClient`

A client for GitHub's Enterprise API.
```csharp
public interface Octokit.IEnterpriseClient

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnterpriseAdminStatsClient` | AdminStats | A client for GitHub's Enterprise Admin Stats API | 
| `IEnterpriseLdapClient` | Ldap | A client for GitHub's Enterprise LDAP API | 
| `IEnterpriseLicenseClient` | License | A client for GitHub's Enterprise License API | 
| `IEnterpriseManagementConsoleClient` | ManagementConsole | A client for GitHub's Enterprise Management Console API | 
| `IEnterpriseOrganizationClient` | Organization | A client for GitHub's Enterprise Organization API | 
| `IEnterprisePreReceiveEnvironmentsClient` | PreReceiveEnvironment | A client for GitHub's Enterprise Pre-receive Environments API | 
| `IEnterpriseSearchIndexingClient` | SearchIndexing | A client for GitHub's Enterprise Search Indexing API | 


## `IEnterpriseLdapClient`

A client for GitHub's Enterprise LDAP API
```csharp
public interface Octokit.IEnterpriseLdapClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<LdapSyncResponse>` | QueueSyncTeamMapping(`Int32` teamId) | Queue an LDAP Sync job for a team on a GitHub Enterprise appliance (must be Site Admin user). | 
| `Task<LdapSyncResponse>` | QueueSyncUserMapping(`String` userName) | Queue an LDAP Sync job for a user on a GitHub Enterprise appliance (must be Site Admin user). | 
| `Task<Team>` | UpdateTeamMapping(`Int32` teamId, `NewLdapMapping` newLdapMapping) | Update the LDAP mapping for a team on a GitHub Enterprise appliance (must be Site Admin user). | 
| `Task<User>` | UpdateUserMapping(`String` userName, `NewLdapMapping` newLdapMapping) | Update the LDAP mapping for a user on a GitHub Enterprise appliance (must be Site Admin user). | 


## `IEnterpriseLicenseClient`

A client for GitHub's Enterprise License API
```csharp
public interface Octokit.IEnterpriseLicenseClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<LicenseInfo>` | Get() | Gets GitHub Enterprise License Information (must be Site Admin user). | 


## `IEnterpriseManagementConsoleClient`

A client for GitHub's Enterprise Management Console API
```csharp
public interface Octokit.IEnterpriseManagementConsoleClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<MaintenanceModeResponse>` | EditMaintenanceMode(`UpdateMaintenanceRequest` maintenance, `String` managementConsolePassword) | Sets GitHub Enterprise Maintenance Mode | 
| `Task<MaintenanceModeResponse>` | GetMaintenanceMode(`String` managementConsolePassword) | Gets GitHub Enterprise Maintenance Mode Status | 


## `IEnterpriseOrganizationClient`

A client for GitHub's Enterprise Organization API
```csharp
public interface Octokit.IEnterpriseOrganizationClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Organization>` | Create(`NewOrganization` newOrganization) | Creates an Organization on a GitHub Enterprise appliance (must be Site Admin user). | 


## `IEnterprisePreReceiveEnvironmentsClient`

A client for GitHub's Enterprise Pre-receive Environments API
```csharp
public interface Octokit.IEnterprisePreReceiveEnvironmentsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<PreReceiveEnvironment>` | Create(`NewPreReceiveEnvironment` newPreReceiveEnvironment) | Creates a new [Octokit.PreReceiveEnvironment](Octokit#prereceiveenvironment). | 
| `Task` | Delete(`Int64` environmentId) | Deletes an existing [Octokit.PreReceiveEnvironment](Octokit#prereceiveenvironment). | 
| `Task<PreReceiveEnvironmentDownload>` | DownloadStatus(`Int64` environmentId) | Gets the download status for an existing [Octokit.PreReceiveEnvironment](Octokit#prereceiveenvironment). | 
| `Task<PreReceiveEnvironment>` | Edit(`Int64` environmentId, `UpdatePreReceiveEnvironment` updatePreReceiveEnvironment) | Edits an existing [Octokit.PreReceiveEnvironment](Octokit#prereceiveenvironment). | 
| `Task<PreReceiveEnvironment>` | Get(`Int64` environmentId) | Gets a single [Octokit.PreReceiveEnvironment](Octokit#prereceiveenvironment). | 
| `Task<IReadOnlyList<PreReceiveEnvironment>>` | GetAll() | Gets all [Octokit.PreReceiveEnvironment](Octokit#prereceiveenvironment)s. | 
| `Task<IReadOnlyList<PreReceiveEnvironment>>` | GetAll(`ApiOptions` options) | Gets all [Octokit.PreReceiveEnvironment](Octokit#prereceiveenvironment)s. | 
| `Task<PreReceiveEnvironmentDownload>` | TriggerDownload(`Int64` environmentId) | Triggers a new download of the [Octokit.PreReceiveEnvironment](Octokit#prereceiveenvironment)'s tarball from the environment's [Octokit.PreReceiveEnvironment.ImageUrl](Octokit.PreReceiveEnvironment#imageurl).  When the download is finished, the newly downloaded tarball will overwrite the existing environment. | 


## `IEnterpriseProbe`

Service used to check if a GitHub Enterprise instance lives at a given URL.
```csharp
public interface Octokit.IEnterpriseProbe

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<EnterpriseProbeResult>` | Probe(`Uri` enterpriseBaseUrl) | Makes a request to the specified URL and returns whether or not the probe could definitively determine that a GitHub  Enterprise Instance exists at the specified URL. | 


## `IEnterpriseSearchIndexingClient`

A client for GitHub's Enterprise Search Indexing API
```csharp
public interface Octokit.IEnterpriseSearchIndexingClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<SearchIndexingResponse>` | Queue(`String` owner) | Queue an indexing job for a user or organization account (must be Site Admin user). | 
| `Task<SearchIndexingResponse>` | Queue(`String` owner, `String` repository) | Queue an indexing job for a user or organization account (must be Site Admin user). | 
| `Task<SearchIndexingResponse>` | QueueAll(`String` owner) | Queue an indexing job for all of a user or organization's repositories (must be Site Admin user). | 
| `Task<SearchIndexingResponse>` | QueueAllCode(`String` owner, `String` repository) | Queue an indexing job for all the source code in a repository (must be Site Admin user). | 
| `Task<SearchIndexingResponse>` | QueueAllCode(`String` owner) | Queue an indexing job for all the source code in a repository (must be Site Admin user). | 
| `Task<SearchIndexingResponse>` | QueueAllIssues(`String` owner, `String` repository) | Queue an indexing job for all the issues in a repository (must be Site Admin user). | 
| `Task<SearchIndexingResponse>` | QueueAllIssues(`String` owner) | Queue an indexing job for all the issues in a repository (must be Site Admin user). | 


## `IEventsClient`

A client for GitHub's Activity Events API.
```csharp
public interface Octokit.IEventsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<IReadOnlyList<Activity>>` | GetAll() | Gets all the public events | 
| `Task<IReadOnlyList<Activity>>` | GetAll(`ApiOptions` options) | Gets all the public events | 
| `Task<IReadOnlyList<Activity>>` | GetAllForAnOrganization(`String` user, `String` organization) | Gets all the events that are associated with an organization. | 
| `Task<IReadOnlyList<Activity>>` | GetAllForAnOrganization(`String` user, `String` organization, `ApiOptions` options) | Gets all the events that are associated with an organization. | 
| `Task<IReadOnlyList<Activity>>` | GetAllForOrganization(`String` organization) | Gets all the events for a given organization | 
| `Task<IReadOnlyList<Activity>>` | GetAllForOrganization(`String` organization, `ApiOptions` options) | Gets all the events for a given organization | 
| `Task<IReadOnlyList<Activity>>` | GetAllForRepository(`String` owner, `String` name) | Gets all the events for a given repository | 
| `Task<IReadOnlyList<Activity>>` | GetAllForRepository(`Int64` repositoryId) | Gets all the events for a given repository | 
| `Task<IReadOnlyList<Activity>>` | GetAllForRepository(`String` owner, `String` name, `ApiOptions` options) | Gets all the events for a given repository | 
| `Task<IReadOnlyList<Activity>>` | GetAllForRepository(`Int64` repositoryId, `ApiOptions` options) | Gets all the events for a given repository | 
| `Task<IReadOnlyList<Activity>>` | GetAllForRepositoryNetwork(`String` owner, `String` name) | Gets all the events for a given repository network | 
| `Task<IReadOnlyList<Activity>>` | GetAllForRepositoryNetwork(`String` owner, `String` name, `ApiOptions` options) | Gets all the events for a given repository network | 
| `Task<IReadOnlyList<IssueEvent>>` | GetAllIssuesForRepository(`String` owner, `String` name) | Gets all the issue events for a given repository | 
| `Task<IReadOnlyList<IssueEvent>>` | GetAllIssuesForRepository(`Int64` repositoryId) | Gets all the issue events for a given repository | 
| `Task<IReadOnlyList<IssueEvent>>` | GetAllIssuesForRepository(`String` owner, `String` name, `ApiOptions` options) | Gets all the issue events for a given repository | 
| `Task<IReadOnlyList<IssueEvent>>` | GetAllIssuesForRepository(`Int64` repositoryId, `ApiOptions` options) | Gets all the issue events for a given repository | 
| `Task<IReadOnlyList<Activity>>` | GetAllUserPerformed(`String` user) | Gets all the events that have been performed by a given user. | 
| `Task<IReadOnlyList<Activity>>` | GetAllUserPerformed(`String` user, `ApiOptions` options) | Gets all the events that have been performed by a given user. | 
| `Task<IReadOnlyList<Activity>>` | GetAllUserPerformedPublic(`String` user) | Gets all the public events that have been performed by a given user. | 
| `Task<IReadOnlyList<Activity>>` | GetAllUserPerformedPublic(`String` user, `ApiOptions` options) | Gets all the public events that have been performed by a given user. | 
| `Task<IReadOnlyList<Activity>>` | GetAllUserReceived(`String` user) | Gets all the events that have been received by a given user. | 
| `Task<IReadOnlyList<Activity>>` | GetAllUserReceived(`String` user, `ApiOptions` options) | Gets all the events that have been received by a given user. | 
| `Task<IReadOnlyList<Activity>>` | GetAllUserReceivedPublic(`String` user) | Gets all the events that have been received by a given user. | 
| `Task<IReadOnlyList<Activity>>` | GetAllUserReceivedPublic(`String` user, `ApiOptions` options) | Gets all the events that have been received by a given user. | 


## `IFeedsClient`

A client for GitHub's Feeds API.
```csharp
public interface Octokit.IFeedsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Feed>` | GetFeeds() | Gets all the feeds available to the authenticating user | 


## `IFollowersClient`

A client for GitHub's User Followers API
```csharp
public interface Octokit.IFollowersClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Boolean>` | Follow(`String` login) | Follow a user | 
| `Task<IReadOnlyList<User>>` | GetAll(`String` login) | List a user’s followers | 
| `Task<IReadOnlyList<User>>` | GetAll(`String` login, `ApiOptions` options) | List a user’s followers | 
| `Task<IReadOnlyList<User>>` | GetAllFollowing(`String` login) | List who a user is following | 
| `Task<IReadOnlyList<User>>` | GetAllFollowing(`String` login, `ApiOptions` options) | List who a user is following | 
| `Task<IReadOnlyList<User>>` | GetAllFollowingForCurrent() | List who the authenticated user is following | 
| `Task<IReadOnlyList<User>>` | GetAllFollowingForCurrent(`ApiOptions` options) | List who the authenticated user is following | 
| `Task<IReadOnlyList<User>>` | GetAllForCurrent() | List the authenticated user’s followers | 
| `Task<IReadOnlyList<User>>` | GetAllForCurrent(`ApiOptions` options) | List the authenticated user’s followers | 
| `Task<Boolean>` | IsFollowing(`String` login, `String` following) | Check if one user follows another user | 
| `Task<Boolean>` | IsFollowingForCurrent(`String` following) | Check if the authenticated user follows another user | 
| `Task` | Unfollow(`String` login) | Unfollow a user | 


## `IGistCommentsClient`

A client for GitHub's Gist Comments API.
```csharp
public interface Octokit.IGistCommentsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<GistComment>` | Create(`String` gistId, `String` comment) | Creates a comment for the gist with the specified id. | 
| `Task` | Delete(`String` gistId, `Int32` commentId) | Deletes the comment with the specified gist- and comment id. | 
| `Task<GistComment>` | Get(`String` gistId, `Int32` commentId) | Gets a single comment by gist- and comment id. | 
| `Task<IReadOnlyList<GistComment>>` | GetAllForGist(`String` gistId) | Gets all comments for the gist with the specified id. | 
| `Task<IReadOnlyList<GistComment>>` | GetAllForGist(`String` gistId, `ApiOptions` options) | Gets all comments for the gist with the specified id. | 
| `Task<GistComment>` | Update(`String` gistId, `Int32` commentId, `String` comment) | Updates the comment with the specified gist- and comment id. | 


## `IGistsClient`

A client for GitHub's Gists API.
```csharp
public interface Octokit.IGistsClient

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IGistCommentsClient` | Comment |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Gist>` | Create(`NewGist` newGist) | Creates a new gist | 
| `Task` | Delete(`String` id) | Deletes a gist | 
| `Task<Gist>` | Edit(`String` id, `GistUpdate` gistUpdate) | Edits a gist | 
| `Task<Gist>` | Fork(`String` id) | Creates a fork of a gist | 
| `Task<Gist>` | Get(`String` id) | Gets a gist | 
| `Task<IReadOnlyList<Gist>>` | GetAll() | List the authenticated user’s gists or if called anonymously,  this will return all public gists | 
| `Task<IReadOnlyList<Gist>>` | GetAll(`ApiOptions` options) | List the authenticated user’s gists or if called anonymously,  this will return all public gists | 
| `Task<IReadOnlyList<Gist>>` | GetAll(`DateTimeOffset` since) | List the authenticated user’s gists or if called anonymously,  this will return all public gists | 
| `Task<IReadOnlyList<Gist>>` | GetAll(`DateTimeOffset` since, `ApiOptions` options) | List the authenticated user’s gists or if called anonymously,  this will return all public gists | 
| `Task<IReadOnlyList<GistHistory>>` | GetAllCommits(`String` id) | List gist commits | 
| `Task<IReadOnlyList<GistHistory>>` | GetAllCommits(`String` id, `ApiOptions` options) | List gist commits | 
| `Task<IReadOnlyList<GistFork>>` | GetAllForks(`String` id) | List gist forks | 
| `Task<IReadOnlyList<GistFork>>` | GetAllForks(`String` id, `ApiOptions` options) | List gist forks | 
| `Task<IReadOnlyList<Gist>>` | GetAllForUser(`String` user) | List a user's gists | 
| `Task<IReadOnlyList<Gist>>` | GetAllForUser(`String` user, `ApiOptions` options) | List a user's gists | 
| `Task<IReadOnlyList<Gist>>` | GetAllForUser(`String` user, `DateTimeOffset` since) | List a user's gists | 
| `Task<IReadOnlyList<Gist>>` | GetAllForUser(`String` user, `DateTimeOffset` since, `ApiOptions` options) | List a user's gists | 
| `Task<IReadOnlyList<Gist>>` | GetAllPublic() | Lists all public gists | 
| `Task<IReadOnlyList<Gist>>` | GetAllPublic(`ApiOptions` options) | Lists all public gists | 
| `Task<IReadOnlyList<Gist>>` | GetAllPublic(`DateTimeOffset` since) | Lists all public gists | 
| `Task<IReadOnlyList<Gist>>` | GetAllPublic(`DateTimeOffset` since, `ApiOptions` options) | Lists all public gists | 
| `Task<IReadOnlyList<Gist>>` | GetAllStarred() | List the authenticated user’s starred gists | 
| `Task<IReadOnlyList<Gist>>` | GetAllStarred(`ApiOptions` options) | List the authenticated user’s starred gists | 
| `Task<IReadOnlyList<Gist>>` | GetAllStarred(`DateTimeOffset` since) | List the authenticated user’s starred gists | 
| `Task<IReadOnlyList<Gist>>` | GetAllStarred(`DateTimeOffset` since, `ApiOptions` options) | List the authenticated user’s starred gists | 
| `Task<Boolean>` | IsStarred(`String` id) | Checks if the gist is starred | 
| `Task` | Star(`String` id) | Stars a gist | 
| `Task` | Unstar(`String` id) | Unstars a gist | 


## `IGitDatabaseClient`

A client for GitHub's Git Database API. Gives you access to read and write raw Git objects and to list and update your references.
```csharp
public interface Octokit.IGitDatabaseClient

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IBlobsClient` | Blob |  | 
| `ICommitsClient` | Commit |  | 
| `IReferencesClient` | Reference |  | 
| `ITagsClient` | Tag |  | 
| `ITreesClient` | Tree |  | 


## `IGitHubAppInstallationsClient`

A client for GitHub Applications Installations API.
```csharp
public interface Octokit.IGitHubAppInstallationsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<RepositoriesResponse>` | GetAllRepositoriesForCurrent() | List repositories of the authenticated GitHub App Installation (requires GitHubApp Installation-Token auth). | 
| `Task<RepositoriesResponse>` | GetAllRepositoriesForCurrent(`ApiOptions` options) | List repositories of the authenticated GitHub App Installation (requires GitHubApp Installation-Token auth). | 
| `Task<RepositoriesResponse>` | GetAllRepositoriesForCurrentUser(`Int64` installationId) | List repositories accessible to the user for an installation (requires GitHubApp User-To-Server Auth). | 
| `Task<RepositoriesResponse>` | GetAllRepositoriesForCurrentUser(`Int64` installationId, `ApiOptions` options) | List repositories accessible to the user for an installation (requires GitHubApp User-To-Server Auth). | 


## `IGitHubAppsClient`

A client for GitHub Applications API.
```csharp
public interface Octokit.IGitHubAppsClient

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IGitHubAppInstallationsClient` | Installation | Access GitHub's Apps Installations API. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<AccessToken>` | CreateInstallationToken(`Int64` installationId) | Create a time bound access token for a GitHubApp Installation that can be used to access other API endpoints (requires GitHubApp auth). | 
| `Task<GitHubApp>` | Get(`String` slug) | Get a single GitHub App (if private, requires Personal Access Token or GitHubApp auth) | 
| `Task<IReadOnlyList<Installation>>` | GetAllInstallationsForCurrent() | List installations of the authenticated GitHub App (requires GitHubApp auth). | 
| `Task<IReadOnlyList<Installation>>` | GetAllInstallationsForCurrent(`ApiOptions` options) | List installations of the authenticated GitHub App (requires GitHubApp auth). | 
| `Task<InstallationsResponse>` | GetAllInstallationsForCurrentUser() | List installations for the currently authenticated user (requires GitHubApp User-To-Server Auth). | 
| `Task<InstallationsResponse>` | GetAllInstallationsForCurrentUser(`ApiOptions` options) | List installations for the currently authenticated user (requires GitHubApp User-To-Server Auth). | 
| `Task<GitHubApp>` | GetCurrent() | Returns the GitHub App associated with the authentication credentials used (requires GitHubApp auth). | 
| `Task<Installation>` | GetInstallationForCurrent(`Int64` installationId) | Get a single GitHub App Installation (requires GitHubApp auth). | 
| `Task<Installation>` | GetOrganizationInstallationForCurrent(`String` organization) | Enables an authenticated GitHub App to find the organization's installation information (requires GitHubApp auth). | 
| `Task<Installation>` | GetRepositoryInstallationForCurrent(`String` owner, `String` repo) | Enables an authenticated GitHub App to find the repository's installation information (requires GitHubApp auth). | 
| `Task<Installation>` | GetRepositoryInstallationForCurrent(`Int64` repositoryId) | Enables an authenticated GitHub App to find the repository's installation information (requires GitHubApp auth). | 
| `Task<Installation>` | GetUserInstallationForCurrent(`String` user) | Enables an authenticated GitHub App to find the users's installation information (requires GitHubApp auth). | 


## `IGitHubClient`

A Client for the GitHub API v3. You can read more about the API here: http://developer.github.com.
```csharp
public interface Octokit.IGitHubClient
    : IApiInfoProvider

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IActivitiesClient` | Activity | Access GitHub's Activity API. | 
| `IAuthorizationsClient` | Authorization | Access GitHub's Authorization API. | 
| `IChecksClient` | Check | Access GitHub's Checks API. | 
| `IConnection` | Connection | Provides a client connection to make rest requests to HTTP endpoints. | 
| `IEnterpriseClient` | Enterprise | Access GitHub's Enterprise API | 
| `IGistsClient` | Gist | Access GitHub's Gists API. | 
| `IGitDatabaseClient` | Git | Access GitHub's Git Data API. | 
| `IGitHubAppsClient` | GitHubApps | Access GitHub's Application API. | 
| `IIssuesClient` | Issue | Access GitHub's Issue API. | 
| `IMigrationClient` | Migration | Access GitHub's Migration API. | 
| `IMiscellaneousClient` | Miscellaneous | Access GitHub's Miscellaneous API. | 
| `IOauthClient` | Oauth | Access GitHub's OAuth API. | 
| `IOrganizationsClient` | Organization | Access GitHub's Organizations API. | 
| `IPullRequestsClient` | PullRequest | Access GitHub's Pull Requests API. | 
| `IReactionsClient` | Reaction | Access GitHub's Reactions API | 
| `IRepositoriesClient` | Repository | Access GitHub's Repositories API. | 
| `ISearchClient` | Search | Access GitHub's Search API. | 
| `IUsersClient` | User | Access GitHub's Users API. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | SetRequestTimeout(`TimeSpan` timeout) | Set the GitHub API request timeout.  Useful to set a specific timeout for lengthy operations, such as uploading release assets | 


## `IIssueCommentReactionsClient`

A client for GitHub's Reactions API.
```csharp
public interface Octokit.IIssueCommentReactionsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Reaction>` | Create(`String` owner, `String` name, `Int32` number, `NewReaction` reaction) | Creates a reaction for a specified Issue Comment | 
| `Task<Reaction>` | Create(`Int64` repositoryId, `Int32` number, `NewReaction` reaction) | Creates a reaction for a specified Issue Comment | 
| `Task<IReadOnlyList<Reaction>>` | GetAll(`String` owner, `String` name, `Int32` number) | Get all reactions for a specified Issue Comment | 
| `Task<IReadOnlyList<Reaction>>` | GetAll(`String` owner, `String` name, `Int32` number, `ApiOptions` options) | Get all reactions for a specified Issue Comment | 
| `Task<IReadOnlyList<Reaction>>` | GetAll(`Int64` repositoryId, `Int32` number) | Get all reactions for a specified Issue Comment | 
| `Task<IReadOnlyList<Reaction>>` | GetAll(`Int64` repositoryId, `Int32` number, `ApiOptions` options) | Get all reactions for a specified Issue Comment | 


## `IIssueCommentsClient`

A client for GitHub's Issue Comments API.
```csharp
public interface Octokit.IIssueCommentsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<IssueComment>` | Create(`String` owner, `String` name, `Int32` number, `String` newComment) | Creates a new Issue Comment for a specified Issue. | 
| `Task<IssueComment>` | Create(`Int64` repositoryId, `Int32` number, `String` newComment) | Creates a new Issue Comment for a specified Issue. | 
| `Task` | Delete(`String` owner, `String` name, `Int32` id) | Deletes the specified Issue Comment | 
| `Task` | Delete(`Int64` repositoryId, `Int32` id) | Deletes the specified Issue Comment | 
| `Task<IssueComment>` | Get(`String` owner, `String` name, `Int32` id) | Gets a single Issue Comment by id. | 
| `Task<IssueComment>` | Get(`Int64` repositoryId, `Int32` id) | Gets a single Issue Comment by id. | 
| `Task<IReadOnlyList<IssueComment>>` | GetAllForIssue(`String` owner, `String` name, `Int32` number) | Gets Issue Comments for a specified Issue. | 
| `Task<IReadOnlyList<IssueComment>>` | GetAllForIssue(`Int64` repositoryId, `Int32` number) | Gets Issue Comments for a specified Issue. | 
| `Task<IReadOnlyList<IssueComment>>` | GetAllForIssue(`String` owner, `String` name, `Int32` number, `ApiOptions` options) | Gets Issue Comments for a specified Issue. | 
| `Task<IReadOnlyList<IssueComment>>` | GetAllForIssue(`Int64` repositoryId, `Int32` number, `ApiOptions` options) | Gets Issue Comments for a specified Issue. | 
| `Task<IReadOnlyList<IssueComment>>` | GetAllForIssue(`String` owner, `String` name, `Int32` number, `IssueCommentRequest` request) | Gets Issue Comments for a specified Issue. | 
| `Task<IReadOnlyList<IssueComment>>` | GetAllForIssue(`Int64` repositoryId, `Int32` number, `IssueCommentRequest` request) | Gets Issue Comments for a specified Issue. | 
| `Task<IReadOnlyList<IssueComment>>` | GetAllForIssue(`String` owner, `String` name, `Int32` number, `IssueCommentRequest` request, `ApiOptions` options) | Gets Issue Comments for a specified Issue. | 
| `Task<IReadOnlyList<IssueComment>>` | GetAllForIssue(`Int64` repositoryId, `Int32` number, `IssueCommentRequest` request, `ApiOptions` options) | Gets Issue Comments for a specified Issue. | 
| `Task<IReadOnlyList<IssueComment>>` | GetAllForRepository(`String` owner, `String` name) | Gets Issue Comments for a repository. | 
| `Task<IReadOnlyList<IssueComment>>` | GetAllForRepository(`Int64` repositoryId) | Gets Issue Comments for a repository. | 
| `Task<IReadOnlyList<IssueComment>>` | GetAllForRepository(`String` owner, `String` name, `ApiOptions` options) | Gets Issue Comments for a repository. | 
| `Task<IReadOnlyList<IssueComment>>` | GetAllForRepository(`Int64` repositoryId, `ApiOptions` options) | Gets Issue Comments for a repository. | 
| `Task<IReadOnlyList<IssueComment>>` | GetAllForRepository(`String` owner, `String` name, `IssueCommentRequest` request) | Gets Issue Comments for a repository. | 
| `Task<IReadOnlyList<IssueComment>>` | GetAllForRepository(`Int64` repositoryId, `IssueCommentRequest` request) | Gets Issue Comments for a repository. | 
| `Task<IReadOnlyList<IssueComment>>` | GetAllForRepository(`String` owner, `String` name, `IssueCommentRequest` request, `ApiOptions` options) | Gets Issue Comments for a repository. | 
| `Task<IReadOnlyList<IssueComment>>` | GetAllForRepository(`Int64` repositoryId, `IssueCommentRequest` request, `ApiOptions` options) | Gets Issue Comments for a repository. | 
| `Task<IssueComment>` | Update(`String` owner, `String` name, `Int32` id, `String` commentUpdate) | Updates a specified Issue Comment. | 
| `Task<IssueComment>` | Update(`Int64` repositoryId, `Int32` id, `String` commentUpdate) | Updates a specified Issue Comment. | 


## `IIssueReactionsClient`

A client for GitHub's Reactions API.
```csharp
public interface Octokit.IIssueReactionsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Reaction>` | Create(`String` owner, `String` name, `Int32` number, `NewReaction` reaction) | Creates a reaction for a specified Issue | 
| `Task<Reaction>` | Create(`Int64` repositoryId, `Int32` number, `NewReaction` reaction) | Creates a reaction for a specified Issue | 
| `Task<IReadOnlyList<Reaction>>` | GetAll(`String` owner, `String` name, `Int32` number) | Get all reactions for a specified Issue | 
| `Task<IReadOnlyList<Reaction>>` | GetAll(`String` owner, `String` name, `Int32` number, `ApiOptions` options) | Get all reactions for a specified Issue | 
| `Task<IReadOnlyList<Reaction>>` | GetAll(`Int64` repositoryId, `Int32` number) | Get all reactions for a specified Issue | 
| `Task<IReadOnlyList<Reaction>>` | GetAll(`Int64` repositoryId, `Int32` number, `ApiOptions` options) | Get all reactions for a specified Issue | 


## `IIssuesClient`

A client for GitHub's Issues API.
```csharp
public interface Octokit.IIssuesClient

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IAssigneesClient` | Assignee | Client for managing assignees. | 
| `IIssueCommentsClient` | Comment | Client for managing comments. | 
| `IIssuesEventsClient` | Events | Client for reading various event information associated with issues/pull requests.  This is useful both for display on issue/pull request information pages and also to  determine who should be notified of comments. | 
| `IIssuesLabelsClient` | Labels | Client for managing labels. | 
| `IMilestonesClient` | Milestone | Client for managing milestones. | 
| `IIssueTimelineClient` | Timeline |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Issue>` | Create(`String` owner, `String` name, `NewIssue` newIssue) | Creates an issue for the specified repository. Any user with pull access to a repository can create an  issue. | 
| `Task<Issue>` | Create(`Int64` repositoryId, `NewIssue` newIssue) | Creates an issue for the specified repository. Any user with pull access to a repository can create an  issue. | 
| `Task<Issue>` | Get(`String` owner, `String` name, `Int32` number) | Gets a single Issue by number. | 
| `Task<Issue>` | Get(`Int64` repositoryId, `Int32` number) | Gets a single Issue by number. | 
| `Task<IReadOnlyList<Issue>>` | GetAllForCurrent() | Gets all open issues assigned to the authenticated user across all the authenticated user’s visible  repositories including owned repositories, member repositories, and organization repositories. | 
| `Task<IReadOnlyList<Issue>>` | GetAllForCurrent(`ApiOptions` options) | Gets all open issues assigned to the authenticated user across all the authenticated user’s visible  repositories including owned repositories, member repositories, and organization repositories. | 
| `Task<IReadOnlyList<Issue>>` | GetAllForCurrent(`IssueRequest` request) | Gets all open issues assigned to the authenticated user across all the authenticated user’s visible  repositories including owned repositories, member repositories, and organization repositories. | 
| `Task<IReadOnlyList<Issue>>` | GetAllForCurrent(`IssueRequest` request, `ApiOptions` options) | Gets all open issues assigned to the authenticated user across all the authenticated user’s visible  repositories including owned repositories, member repositories, and organization repositories. | 
| `Task<IReadOnlyList<Issue>>` | GetAllForOrganization(`String` organization) | Gets all open issues assigned to the authenticated user for a given organization for the authenticated user. | 
| `Task<IReadOnlyList<Issue>>` | GetAllForOrganization(`String` organization, `ApiOptions` options) | Gets all open issues assigned to the authenticated user for a given organization for the authenticated user. | 
| `Task<IReadOnlyList<Issue>>` | GetAllForOrganization(`String` organization, `IssueRequest` request) | Gets all open issues assigned to the authenticated user for a given organization for the authenticated user. | 
| `Task<IReadOnlyList<Issue>>` | GetAllForOrganization(`String` organization, `IssueRequest` request, `ApiOptions` options) | Gets all open issues assigned to the authenticated user for a given organization for the authenticated user. | 
| `Task<IReadOnlyList<Issue>>` | GetAllForOwnedAndMemberRepositories() | Gets all open issues assigned to the authenticated user across owned and member repositories for the  authenticated user. | 
| `Task<IReadOnlyList<Issue>>` | GetAllForOwnedAndMemberRepositories(`ApiOptions` options) | Gets all open issues assigned to the authenticated user across owned and member repositories for the  authenticated user. | 
| `Task<IReadOnlyList<Issue>>` | GetAllForOwnedAndMemberRepositories(`IssueRequest` request) | Gets all open issues assigned to the authenticated user across owned and member repositories for the  authenticated user. | 
| `Task<IReadOnlyList<Issue>>` | GetAllForOwnedAndMemberRepositories(`IssueRequest` request, `ApiOptions` options) | Gets all open issues assigned to the authenticated user across owned and member repositories for the  authenticated user. | 
| `Task<IReadOnlyList<Issue>>` | GetAllForRepository(`String` owner, `String` name) | Gets all open issues assigned to the authenticated user for the repository. | 
| `Task<IReadOnlyList<Issue>>` | GetAllForRepository(`Int64` repositoryId) | Gets all open issues assigned to the authenticated user for the repository. | 
| `Task<IReadOnlyList<Issue>>` | GetAllForRepository(`String` owner, `String` name, `ApiOptions` options) | Gets all open issues assigned to the authenticated user for the repository. | 
| `Task<IReadOnlyList<Issue>>` | GetAllForRepository(`Int64` repositoryId, `ApiOptions` options) | Gets all open issues assigned to the authenticated user for the repository. | 
| `Task<IReadOnlyList<Issue>>` | GetAllForRepository(`String` owner, `String` name, `RepositoryIssueRequest` request) | Gets all open issues assigned to the authenticated user for the repository. | 
| `Task<IReadOnlyList<Issue>>` | GetAllForRepository(`Int64` repositoryId, `RepositoryIssueRequest` request) | Gets all open issues assigned to the authenticated user for the repository. | 
| `Task<IReadOnlyList<Issue>>` | GetAllForRepository(`String` owner, `String` name, `RepositoryIssueRequest` request, `ApiOptions` options) | Gets all open issues assigned to the authenticated user for the repository. | 
| `Task<IReadOnlyList<Issue>>` | GetAllForRepository(`Int64` repositoryId, `RepositoryIssueRequest` request, `ApiOptions` options) | Gets all open issues assigned to the authenticated user for the repository. | 
| `Task` | Lock(`String` owner, `String` name, `Int32` number) | Locks an issue for the specified repository. Issue owners and users with push access can lock an issue. | 
| `Task` | Lock(`Int64` repositoryId, `Int32` number) | Locks an issue for the specified repository. Issue owners and users with push access can lock an issue. | 
| `Task` | Unlock(`String` owner, `String` name, `Int32` number) | Unlocks an issue for the specified repository. Issue owners and users with push access can unlock an issue. | 
| `Task` | Unlock(`Int64` repositoryId, `Int32` number) | Unlocks an issue for the specified repository. Issue owners and users with push access can unlock an issue. | 
| `Task<Issue>` | Update(`String` owner, `String` name, `Int32` number, `IssueUpdate` issueUpdate) | Updates an issue for the specified repository. Any user with pull access to a repository can update an  issue. | 
| `Task<Issue>` | Update(`Int64` repositoryId, `Int32` number, `IssueUpdate` issueUpdate) | Updates an issue for the specified repository. Any user with pull access to a repository can update an  issue. | 


## `IIssuesEventsClient`

A client for GitHub's Issue Events API.
```csharp
public interface Octokit.IIssuesEventsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<IssueEvent>` | Get(`String` owner, `String` name, `Int64` eventId) | Gets a single event | 
| `Task<IssueEvent>` | Get(`Int64` repositoryId, `Int64` eventId) | Gets a single event | 
| `Task<IReadOnlyList<IssueEvent>>` | GetAllForIssue(`String` owner, `String` name, `Int32` number) | Gets all events for the issue. | 
| `Task<IReadOnlyList<IssueEvent>>` | GetAllForIssue(`Int64` repositoryId, `Int32` number) | Gets all events for the issue. | 
| `Task<IReadOnlyList<IssueEvent>>` | GetAllForIssue(`String` owner, `String` name, `Int32` number, `ApiOptions` options) | Gets all events for the issue. | 
| `Task<IReadOnlyList<IssueEvent>>` | GetAllForIssue(`Int64` repositoryId, `Int32` number, `ApiOptions` options) | Gets all events for the issue. | 
| `Task<IReadOnlyList<IssueEvent>>` | GetAllForRepository(`String` owner, `String` name) | Gets all events for the repository. | 
| `Task<IReadOnlyList<IssueEvent>>` | GetAllForRepository(`Int64` repositoryId) | Gets all events for the repository. | 
| `Task<IReadOnlyList<IssueEvent>>` | GetAllForRepository(`String` owner, `String` name, `ApiOptions` options) | Gets all events for the repository. | 
| `Task<IReadOnlyList<IssueEvent>>` | GetAllForRepository(`Int64` repositoryId, `ApiOptions` options) | Gets all events for the repository. | 


## `IIssuesLabelsClient`

A client for GitHub's Issue Labels API.
```csharp
public interface Octokit.IIssuesLabelsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<IReadOnlyList<Label>>` | AddToIssue(`String` owner, `String` name, `Int32` number, `String[]` labels) | Adds a label to an issue | 
| `Task<IReadOnlyList<Label>>` | AddToIssue(`Int64` repositoryId, `Int32` number, `String[]` labels) | Adds a label to an issue | 
| `Task<Label>` | Create(`String` owner, `String` name, `NewLabel` newLabel) | Creates a label. | 
| `Task<Label>` | Create(`Int64` repositoryId, `NewLabel` newLabel) | Creates a label. | 
| `Task` | Delete(`String` owner, `String` name, `String` labelName) | Deletes a label. | 
| `Task` | Delete(`Int64` repositoryId, `String` labelName) | Deletes a label. | 
| `Task<Label>` | Get(`String` owner, `String` name, `String` labelName) | Gets a single Label by name. | 
| `Task<Label>` | Get(`Int64` repositoryId, `String` labelName) | Gets a single Label by name. | 
| `Task<IReadOnlyList<Label>>` | GetAllForIssue(`String` owner, `String` name, `Int32` number) | Gets all  labels for the issue. | 
| `Task<IReadOnlyList<Label>>` | GetAllForIssue(`Int64` repositoryId, `Int32` number) | Gets all  labels for the issue. | 
| `Task<IReadOnlyList<Label>>` | GetAllForIssue(`String` owner, `String` name, `Int32` number, `ApiOptions` options) | Gets all  labels for the issue. | 
| `Task<IReadOnlyList<Label>>` | GetAllForIssue(`Int64` repositoryId, `Int32` number, `ApiOptions` options) | Gets all  labels for the issue. | 
| `Task<IReadOnlyList<Label>>` | GetAllForMilestone(`String` owner, `String` name, `Int32` number) | Gets labels for every issue in a milestone | 
| `Task<IReadOnlyList<Label>>` | GetAllForMilestone(`Int64` repositoryId, `Int32` number) | Gets labels for every issue in a milestone | 
| `Task<IReadOnlyList<Label>>` | GetAllForMilestone(`String` owner, `String` name, `Int32` number, `ApiOptions` options) | Gets labels for every issue in a milestone | 
| `Task<IReadOnlyList<Label>>` | GetAllForMilestone(`Int64` repositoryId, `Int32` number, `ApiOptions` options) | Gets labels for every issue in a milestone | 
| `Task<IReadOnlyList<Label>>` | GetAllForRepository(`String` owner, `String` name) | Gets all  labels for the repository. | 
| `Task<IReadOnlyList<Label>>` | GetAllForRepository(`Int64` repositoryId) | Gets all  labels for the repository. | 
| `Task<IReadOnlyList<Label>>` | GetAllForRepository(`String` owner, `String` name, `ApiOptions` options) | Gets all  labels for the repository. | 
| `Task<IReadOnlyList<Label>>` | GetAllForRepository(`Int64` repositoryId, `ApiOptions` options) | Gets all  labels for the repository. | 
| `Task` | RemoveAllFromIssue(`String` owner, `String` name, `Int32` number) | Removes all labels from an issue | 
| `Task` | RemoveAllFromIssue(`Int64` repositoryId, `Int32` number) | Removes all labels from an issue | 
| `Task<IReadOnlyList<Label>>` | RemoveFromIssue(`String` owner, `String` name, `Int32` number, `String` labelName) | Removes a label from an issue | 
| `Task<IReadOnlyList<Label>>` | RemoveFromIssue(`Int64` repositoryId, `Int32` number, `String` labelName) | Removes a label from an issue | 
| `Task<IReadOnlyList<Label>>` | ReplaceAllForIssue(`String` owner, `String` name, `Int32` number, `String[]` labels) | Replaces all labels on the specified issues with the provided labels | 
| `Task<IReadOnlyList<Label>>` | ReplaceAllForIssue(`Int64` repositoryId, `Int32` number, `String[]` labels) | Replaces all labels on the specified issues with the provided labels | 
| `Task<Label>` | Update(`String` owner, `String` name, `String` labelName, `LabelUpdate` labelUpdate) | Updates a label. | 
| `Task<Label>` | Update(`Int64` repositoryId, `String` labelName, `LabelUpdate` labelUpdate) | Updates a label. | 


## `IIssueTimelineClient`

A client for GitHub's Issue Timeline API.
```csharp
public interface Octokit.IIssueTimelineClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<IReadOnlyList<TimelineEventInfo>>` | GetAllForIssue(`String` owner, `String` repo, `Int32` number) | Gets all the various events that have occurred around an issue or pull request. | 
| `Task<IReadOnlyList<TimelineEventInfo>>` | GetAllForIssue(`String` owner, `String` repo, `Int32` number, `ApiOptions` options) | Gets all the various events that have occurred around an issue or pull request. | 
| `Task<IReadOnlyList<TimelineEventInfo>>` | GetAllForIssue(`Int64` repositoryId, `Int32` number) | Gets all the various events that have occurred around an issue or pull request. | 
| `Task<IReadOnlyList<TimelineEventInfo>>` | GetAllForIssue(`Int64` repositoryId, `Int32` number, `ApiOptions` options) | Gets all the various events that have occurred around an issue or pull request. | 


## `IMergingClient`

A client for GitHub's Git Merging API.
```csharp
public interface Octokit.IMergingClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Merge>` | Create(`String` owner, `String` name, `NewMerge` merge) | Create a merge for a given repository | 
| `Task<Merge>` | Create(`Int64` repositoryId, `NewMerge` merge) | Create a merge for a given repository | 


## `IMigrationClient`

A client for GitHub's Migration API. These APIs help you move projects to or from GitHub.
```csharp
public interface Octokit.IMigrationClient

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IMigrationsClient` | Migrations | The Enterprise Migrations API lets you move a repository from GitHub to GitHub Enterprise. | 


## `IMigrationsClient`

An interface for GitHub's Migrations API client.
```csharp
public interface Octokit.IMigrationsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task` | DeleteArchive(`String` org, `Int32` id) | Deletes a previous migration archive. | 
| `Task<Migration>` | Get(`String` org, `Int32` id) | Get the status of a migration | 
| `Task<IReadOnlyList<Migration>>` | GetAll(`String` org) | Gets the list of the most recent migrations of the organization. | 
| `Task<IReadOnlyList<Migration>>` | GetAll(`String` org, `ApiOptions` options) | Gets the list of the most recent migrations of the organization. | 
| `Task<Byte[]>` | GetArchive(`String` org, `Int32` id) | Get the migration archive. | 
| `Task<Migration>` | Start(`String` org, `StartMigrationRequest` migration) | Starts a new migration specified for the given organization. | 
| `Task` | UnlockRepository(`String` org, `Int32` id, `String` repo) | Unlocks a repository that was locked for migration. | 


## `IMilestonesClient`

A client for GitHub's Issue Milestones API.
```csharp
public interface Octokit.IMilestonesClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Milestone>` | Create(`String` owner, `String` name, `NewMilestone` newMilestone) | Creates a milestone for the specified repository. Any user with pull access to a repository can create an  Milestone. | 
| `Task<Milestone>` | Create(`Int64` repositoryId, `NewMilestone` newMilestone) | Creates a milestone for the specified repository. Any user with pull access to a repository can create an  Milestone. | 
| `Task` | Delete(`String` owner, `String` name, `Int32` number) | Deletes a milestone for the specified repository. Any user with pull access to a repository can create an  Milestone. | 
| `Task` | Delete(`Int64` repositoryId, `Int32` number) | Deletes a milestone for the specified repository. Any user with pull access to a repository can create an  Milestone. | 
| `Task<Milestone>` | Get(`String` owner, `String` name, `Int32` number) | Gets a single Milestone by number. | 
| `Task<Milestone>` | Get(`Int64` repositoryId, `Int32` number) | Gets a single Milestone by number. | 
| `Task<IReadOnlyList<Milestone>>` | GetAllForRepository(`String` owner, `String` name) | Gets all open milestones for the repository. | 
| `Task<IReadOnlyList<Milestone>>` | GetAllForRepository(`Int64` repositoryId) | Gets all open milestones for the repository. | 
| `Task<IReadOnlyList<Milestone>>` | GetAllForRepository(`String` owner, `String` name, `ApiOptions` options) | Gets all open milestones for the repository. | 
| `Task<IReadOnlyList<Milestone>>` | GetAllForRepository(`Int64` repositoryId, `ApiOptions` options) | Gets all open milestones for the repository. | 
| `Task<IReadOnlyList<Milestone>>` | GetAllForRepository(`String` owner, `String` name, `MilestoneRequest` request) | Gets all open milestones for the repository. | 
| `Task<IReadOnlyList<Milestone>>` | GetAllForRepository(`Int64` repositoryId, `MilestoneRequest` request) | Gets all open milestones for the repository. | 
| `Task<IReadOnlyList<Milestone>>` | GetAllForRepository(`String` owner, `String` name, `MilestoneRequest` request, `ApiOptions` options) | Gets all open milestones for the repository. | 
| `Task<IReadOnlyList<Milestone>>` | GetAllForRepository(`Int64` repositoryId, `MilestoneRequest` request, `ApiOptions` options) | Gets all open milestones for the repository. | 
| `Task<Milestone>` | Update(`String` owner, `String` name, `Int32` number, `MilestoneUpdate` milestoneUpdate) | Creates a milestone for the specified repository. Any user with pull access to a repository can create an  Milestone. | 
| `Task<Milestone>` | Update(`Int64` repositoryId, `Int32` number, `MilestoneUpdate` milestoneUpdate) | Creates a milestone for the specified repository. Any user with pull access to a repository can create an  Milestone. | 


## `IMiscellaneousClient`

A client for GitHub's miscellaneous APIs.
```csharp
public interface Octokit.IMiscellaneousClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<IReadOnlyList<Emoji>>` | GetAllEmojis() | Gets all the emojis available to use on GitHub. | 
| `Task<IReadOnlyList<String>>` | GetAllGitIgnoreTemplates() | List all templates available to pass as an option when creating a repository. | 
| `Task<IReadOnlyList<LicenseMetadata>>` | GetAllLicenses() | Returns a list of the licenses shown in the license picker on GitHub.com. This is not a comprehensive  list of all possible OSS licenses. | 
| `Task<IReadOnlyList<LicenseMetadata>>` | GetAllLicenses(`ApiOptions` options) | Returns a list of the licenses shown in the license picker on GitHub.com. This is not a comprehensive  list of all possible OSS licenses. | 
| `Task<GitIgnoreTemplate>` | GetGitIgnoreTemplate(`String` templateName) | Retrieves the source for a single GitIgnore template | 
| `Task<License>` | GetLicense(`String` key) | Retrieves a license based on the license key such as "MIT" | 
| `Task<Meta>` | GetMetadata() | Retrieves information about GitHub.com, the service or a GitHub Enterprise installation. | 
| `Task<MiscellaneousRateLimit>` | GetRateLimits() | Gets API Rate Limits (API service rather than header info). | 
| `Task<String>` | RenderArbitraryMarkdown(`NewArbitraryMarkdown` markdown) | Gets the rendered Markdown for an arbitrary markdown document. | 
| `Task<String>` | RenderRawMarkdown(`String` markdown) | Gets the rendered Markdown for the specified plain-text Markdown document. | 


## `INotificationsClient`

A client for GitHub's Activity Notifications API.
```csharp
public interface Octokit.INotificationsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task` | DeleteThreadSubscription(`Int32` id) | Deletes the authenticated user's subscription to a given thread. | 
| `Task<Notification>` | Get(`Int32` id) | Retrives a single [Octokit.Notification](Octokit#notification) by Id. | 
| `Task<IReadOnlyList<Notification>>` | GetAllForCurrent() | Retrieves all of the [Octokit.Notification](Octokit#notification)s for the current user. | 
| `Task<IReadOnlyList<Notification>>` | GetAllForCurrent(`ApiOptions` options) | Retrieves all of the [Octokit.Notification](Octokit#notification)s for the current user. | 
| `Task<IReadOnlyList<Notification>>` | GetAllForCurrent(`NotificationsRequest` request) | Retrieves all of the [Octokit.Notification](Octokit#notification)s for the current user. | 
| `Task<IReadOnlyList<Notification>>` | GetAllForCurrent(`NotificationsRequest` request, `ApiOptions` options) | Retrieves all of the [Octokit.Notification](Octokit#notification)s for the current user. | 
| `Task<IReadOnlyList<Notification>>` | GetAllForRepository(`String` owner, `String` name) | Retrieves all of the [Octokit.Notification](Octokit#notification)s for the current user specific to the specified repository. | 
| `Task<IReadOnlyList<Notification>>` | GetAllForRepository(`Int64` repositoryId) | Retrieves all of the [Octokit.Notification](Octokit#notification)s for the current user specific to the specified repository. | 
| `Task<IReadOnlyList<Notification>>` | GetAllForRepository(`String` owner, `String` name, `ApiOptions` options) | Retrieves all of the [Octokit.Notification](Octokit#notification)s for the current user specific to the specified repository. | 
| `Task<IReadOnlyList<Notification>>` | GetAllForRepository(`Int64` repositoryId, `ApiOptions` options) | Retrieves all of the [Octokit.Notification](Octokit#notification)s for the current user specific to the specified repository. | 
| `Task<IReadOnlyList<Notification>>` | GetAllForRepository(`String` owner, `String` name, `NotificationsRequest` request) | Retrieves all of the [Octokit.Notification](Octokit#notification)s for the current user specific to the specified repository. | 
| `Task<IReadOnlyList<Notification>>` | GetAllForRepository(`Int64` repositoryId, `NotificationsRequest` request) | Retrieves all of the [Octokit.Notification](Octokit#notification)s for the current user specific to the specified repository. | 
| `Task<IReadOnlyList<Notification>>` | GetAllForRepository(`String` owner, `String` name, `NotificationsRequest` request, `ApiOptions` options) | Retrieves all of the [Octokit.Notification](Octokit#notification)s for the current user specific to the specified repository. | 
| `Task<IReadOnlyList<Notification>>` | GetAllForRepository(`Int64` repositoryId, `NotificationsRequest` request, `ApiOptions` options) | Retrieves all of the [Octokit.Notification](Octokit#notification)s for the current user specific to the specified repository. | 
| `Task<ThreadSubscription>` | GetThreadSubscription(`Int32` id) | Retrives a [Octokit.ThreadSubscription](Octokit#threadsubscription) for the provided thread id. | 
| `Task` | MarkAsRead() | Marks all notifications as read. | 
| `Task` | MarkAsRead(`MarkAsReadRequest` markAsReadRequest) | Marks all notifications as read. | 
| `Task` | MarkAsRead(`Int32` id) | Marks all notifications as read. | 
| `Task` | MarkAsReadForRepository(`String` owner, `String` name) | Marks the notifications for a given repository as read. | 
| `Task` | MarkAsReadForRepository(`Int64` repositoryId) | Marks the notifications for a given repository as read. | 
| `Task` | MarkAsReadForRepository(`String` owner, `String` name, `MarkAsReadRequest` markAsReadRequest) | Marks the notifications for a given repository as read. | 
| `Task` | MarkAsReadForRepository(`Int64` repositoryId, `MarkAsReadRequest` markAsReadRequest) | Marks the notifications for a given repository as read. | 
| `Task<ThreadSubscription>` | SetThreadSubscription(`Int32` id, `NewThreadSubscription` threadSubscription) | Sets the authenticated user's subscription settings for a given thread. | 


## `InQualifier`

https://help.github.com/articles/searching-repositories#search-in  The in qualifier limits what fields are searched. With this qualifier you can restrict the search to just the  repository name, description, README, or any combination of these.
```csharp
public enum Octokit.InQualifier
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Name |  | 
| `1` | Description |  | 
| `2` | Readme |  | 


## `Installation`

Represents an application installation.
```csharp
public class Octokit.Installation
    : InstallationId

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `User` | Account | The user who owns the Installation. | 
| `Int64` | AppId | The Id of the associated GitHub App. | 
| `String` | DebuggerDisplay |  | 
| `IReadOnlyList<String>` | Events | The Events subscribed to by the Installation | 
| `String` | HtmlUrl | The URL to view the Installation on GitHub. | 
| `InstallationPermissions` | Permissions | The Permissions granted to the Installation | 
| `StringEnum<InstallationRepositorySelection>` | RepositorySelection | The choice of repositories the installation is on. Can be either "selected" or "all". | 
| `String` | SingleFileName | The single file the GitHub App can manage (when Permissions.SingleFile is set to read or write) | 
| `Int64` | TargetId | The Id of the User/Organization the Installation is installed in | 
| `StringEnum<AccountType>` | TargetType | The type of the target (User or Organization) | 


## `InstallationId`

```csharp
public class Octokit.InstallationId

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `Int64` | Id | The Installation Id. | 


## `InstallationPermissionLevel`

```csharp
public enum Octokit.InstallationPermissionLevel
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Read |  | 
| `1` | Write |  | 


## `InstallationPermissions`

```csharp
public class Octokit.InstallationPermissions

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Nullable<StringEnum<InstallationPermissionLevel>>` | Administration | Repository administration  Repository creation, deletion, settings, teams, and collaborators. | 
| `Nullable<StringEnum<InstallationPermissionLevel>>` | Checks | Checks  Detailed information about CI checks | 
| `Nullable<StringEnum<InstallationPermissionLevel>>` | Contents | Repository contents  Repository contents, commits, branches, downloads, releases, and merges. | 
| `String` | DebuggerDisplay |  | 
| `Nullable<StringEnum<InstallationPermissionLevel>>` | Deployments | Deployments  Deployments and deployment statuses. | 
| `Nullable<StringEnum<InstallationPermissionLevel>>` | Issues | Issues  Issues and related comments, assignees, labels, and milestones. | 
| `Nullable<StringEnum<InstallationPermissionLevel>>` | Members | Organization members (only applicable when installed for an Organization )  Organization members and teams. | 
| `Nullable<StringEnum<InstallationPermissionLevel>>` | Metadata | Repository metadata  Search repositories, list collaborators, and access repository metadata. | 
| `Nullable<StringEnum<InstallationPermissionLevel>>` | OrganizationProjects | Organization projects (only applicable when installed for an Organization )  Manage organization projects, columns, and cards. | 
| `Nullable<StringEnum<InstallationPermissionLevel>>` | Pages | Pages  Retrieve Pages statuses, configuration, and builds, as well as create new builds. | 
| `Nullable<StringEnum<InstallationPermissionLevel>>` | PullRequests | Pull requests  Pull requests and related comments, assignees, labels, milestones, and merges. | 
| `Nullable<StringEnum<InstallationPermissionLevel>>` | RepositoryProjects | Repository projects  Manage repository projects, columns, and cards. | 
| `Nullable<StringEnum<InstallationPermissionLevel>>` | SingleFile | Single file  Manage just a single file. | 
| `Nullable<StringEnum<InstallationPermissionLevel>>` | Statuses | Commit statuses  Commit statuses. | 
| `Nullable<StringEnum<InstallationPermissionLevel>>` | TeamDiscussions | Team discussions (only applicable when installed for an Organization )  Team discussions. | 


## `InstallationRepositorySelection`

```csharp
public enum Octokit.InstallationRepositorySelection
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | All |  | 
| `1` | Selected |  | 


## `InstallationsResponse`

```csharp
public class Octokit.InstallationsResponse

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `IReadOnlyList<Installation>` | Installations | The retrieved check suites | 
| `Int32` | TotalCount | The total number of check suites that match the request filter | 


## `InvalidGitIgnoreTemplateException`

Represents a HTTP 403 - Forbidden response returned from the API.
```csharp
public class Octokit.InvalidGitIgnoreTemplateException
    : ApiValidationException, ISerializable, _Exception

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Message |  | 


## `InvitationPermissionType`

```csharp
public enum Octokit.InvitationPermissionType
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Read |  | 
| `1` | Write |  | 
| `2` | Admin |  | 


## `InvitationUpdate`

Used to update a invitation.
```csharp
public class Octokit.InvitationUpdate

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `InvitationPermissionType` | Permissions |  | 


## `IOauthClient`

Provides methods used in the OAuth web flow.
```csharp
public interface Octokit.IOauthClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<OauthToken>` | CreateAccessToken(`OauthTokenRequest` request) | Makes a request to get an access token using the code returned when GitHub.com redirects back from the URL  <see cref="M:Octokit.IOauthClient.GetGitHubLoginUrl(Octokit.OauthLoginRequest)">GitHub login url</see> to the application. | 
| `Uri` | GetGitHubLoginUrl(`OauthLoginRequest` request) | Gets the URL used in the first step of the web flow. The Web application should redirect to this URL. | 


## `IOrganizationHooksClient`

A client for GitHub's Organization Webhooks API.
```csharp
public interface Octokit.IOrganizationHooksClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<OrganizationHook>` | Create(`String` org, `NewOrganizationHook` hook) | Creates a hook for a organization | 
| `Task` | Delete(`String` org, `Int32` hookId) | Deletes a hook for a organization | 
| `Task<OrganizationHook>` | Edit(`String` org, `Int32` hookId, `EditOrganizationHook` hook) | Edits a hook for a organization | 
| `Task<OrganizationHook>` | Get(`String` org, `Int32` hookId) | Gets a single hook by Id | 
| `Task<IReadOnlyList<OrganizationHook>>` | GetAll(`String` org) | Gets the list of hooks defined for a organization | 
| `Task<IReadOnlyList<OrganizationHook>>` | GetAll(`String` org, `ApiOptions` options) | Gets the list of hooks defined for a organization | 
| `Task` | Ping(`String` org, `Int32` hookId) | This will trigger a ping event to be sent to the hook. | 


## `IOrganizationMembersClient`

A client for GitHub's Organization Members API.
```csharp
public interface Octokit.IOrganizationMembersClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<OrganizationMembership>` | AddOrUpdateOrganizationMembership(`String` org, `String` user, `OrganizationMembershipUpdate` addOrUpdateRequest) | Add a user to the organization or update the user's role withing the organization. | 
| `Task<Boolean>` | CheckMember(`String` org, `String` user) | Check if a user is, publicly or privately, a member of the organization. | 
| `Task<Boolean>` | CheckMemberPublic(`String` org, `String` user) | Check is a user is publicly a member of the organization. | 
| `Task` | Conceal(`String` org, `String` user) | Make the authenticated user's organization membership private. | 
| `Task` | Delete(`String` org, `String` user) | Removes a user from the organization, this will also remove them from all teams  within the organization and they will no longer have any access to the organization's  repositories. | 
| `Task<IReadOnlyList<User>>` | GetAll(`String` org) | <para>  List all users who are members of an organization. A member is a user that  belongs to at least 1 team in the organization.  </para>  <para>  If the authenticated user is also an owner of this organization then both  concealed and public member will be returned.  </para>  <para>  If the requester is not an owner of the organization the query will be redirected  to the public members list.  </para> | 
| `Task<IReadOnlyList<User>>` | GetAll(`String` org, `ApiOptions` options) | <para>  List all users who are members of an organization. A member is a user that  belongs to at least 1 team in the organization.  </para>  <para>  If the authenticated user is also an owner of this organization then both  concealed and public member will be returned.  </para>  <para>  If the requester is not an owner of the organization the query will be redirected  to the public members list.  </para> | 
| `Task<IReadOnlyList<User>>` | GetAll(`String` org, `OrganizationMembersFilter` filter) | <para>  List all users who are members of an organization. A member is a user that  belongs to at least 1 team in the organization.  </para>  <para>  If the authenticated user is also an owner of this organization then both  concealed and public member will be returned.  </para>  <para>  If the requester is not an owner of the organization the query will be redirected  to the public members list.  </para> | 
| `Task<IReadOnlyList<User>>` | GetAll(`String` org, `OrganizationMembersFilter` filter, `ApiOptions` options) | <para>  List all users who are members of an organization. A member is a user that  belongs to at least 1 team in the organization.  </para>  <para>  If the authenticated user is also an owner of this organization then both  concealed and public member will be returned.  </para>  <para>  If the requester is not an owner of the organization the query will be redirected  to the public members list.  </para> | 
| `Task<IReadOnlyList<User>>` | GetAll(`String` org, `OrganizationMembersRole` role) | <para>  List all users who are members of an organization. A member is a user that  belongs to at least 1 team in the organization.  </para>  <para>  If the authenticated user is also an owner of this organization then both  concealed and public member will be returned.  </para>  <para>  If the requester is not an owner of the organization the query will be redirected  to the public members list.  </para> | 
| `Task<IReadOnlyList<User>>` | GetAll(`String` org, `OrganizationMembersRole` role, `ApiOptions` options) | <para>  List all users who are members of an organization. A member is a user that  belongs to at least 1 team in the organization.  </para>  <para>  If the authenticated user is also an owner of this organization then both  concealed and public member will be returned.  </para>  <para>  If the requester is not an owner of the organization the query will be redirected  to the public members list.  </para> | 
| `Task<IReadOnlyList<User>>` | GetAll(`String` org, `OrganizationMembersFilter` filter, `OrganizationMembersRole` role) | <para>  List all users who are members of an organization. A member is a user that  belongs to at least 1 team in the organization.  </para>  <para>  If the authenticated user is also an owner of this organization then both  concealed and public member will be returned.  </para>  <para>  If the requester is not an owner of the organization the query will be redirected  to the public members list.  </para> | 
| `Task<IReadOnlyList<User>>` | GetAll(`String` org, `OrganizationMembersFilter` filter, `OrganizationMembersRole` role, `ApiOptions` options) | <para>  List all users who are members of an organization. A member is a user that  belongs to at least 1 team in the organization.  </para>  <para>  If the authenticated user is also an owner of this organization then both  concealed and public member will be returned.  </para>  <para>  If the requester is not an owner of the organization the query will be redirected  to the public members list.  </para> | 
| `Task<IReadOnlyList<OrganizationMembershipInvitation>>` | GetAllPendingInvitations(`String` org) | List all pending invitations for the organization. | 
| `Task<IReadOnlyList<OrganizationMembershipInvitation>>` | GetAllPendingInvitations(`String` org, `ApiOptions` options) | List all pending invitations for the organization. | 
| `Task<IReadOnlyList<User>>` | GetAllPublic(`String` org) | List all users who have publicized their membership of the organization. | 
| `Task<IReadOnlyList<User>>` | GetAllPublic(`String` org, `ApiOptions` options) | List all users who have publicized their membership of the organization. | 
| `Task<OrganizationMembership>` | GetOrganizationMembership(`String` org, `String` user) | Get a user's membership with an organization. | 
| `Task<Boolean>` | Publicize(`String` org, `String` user) | Make the authenticated user's organization membership public. | 
| `Task` | RemoveOrganizationMembership(`String` org, `String` user) | Remove a user's membership with an organization. | 


## `IOrganizationOutsideCollaboratorsClient`

```csharp
public interface Octokit.IOrganizationOutsideCollaboratorsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Boolean>` | ConvertFromMember(`String` org, `String` user) | Converts an organization member to an outside collaborator,  when an organization member is converted to an outside collaborator,  they'll only have access to the repositories that their current team membership allows.  The user will no longer be a member of the organization. | 
| `Task<Boolean>` | Delete(`String` org, `String` user) | Removes a user as an outside collaborator from the organization, this will remove them from all repositories  within the organization. | 
| `Task<IReadOnlyList<User>>` | GetAll(`String` org) | List all users who are outside collaborators of an organization. An outside collaborator is a user that  is not a member of the organization. | 
| `Task<IReadOnlyList<User>>` | GetAll(`String` org, `ApiOptions` options) | List all users who are outside collaborators of an organization. An outside collaborator is a user that  is not a member of the organization. | 
| `Task<IReadOnlyList<User>>` | GetAll(`String` org, `OrganizationMembersFilter` filter) | List all users who are outside collaborators of an organization. An outside collaborator is a user that  is not a member of the organization. | 
| `Task<IReadOnlyList<User>>` | GetAll(`String` org, `OrganizationMembersFilter` filter, `ApiOptions` options) | List all users who are outside collaborators of an organization. An outside collaborator is a user that  is not a member of the organization. | 


## `IOrganizationsClient`

A client for GitHub's Orgs API.
```csharp
public interface Octokit.IOrganizationsClient

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IOrganizationHooksClient` | Hook | A client for GitHub's Organization Hooks API. | 
| `IOrganizationMembersClient` | Member | Returns a client to manage members of an organization. | 
| `IOrganizationOutsideCollaboratorsClient` | OutsideCollaborator | Returns a client to manage outside collaborators of an organization. | 
| `ITeamsClient` | Team | Returns a client to manage teams of an organization. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Organization>` | Get(`String` org) | Returns the specified [Octokit.Organization](Octokit#organization). | 
| `Task<IReadOnlyList<Organization>>` | GetAll() | Returns all [Octokit.Organization](Octokit#organization)s. | 
| `Task<IReadOnlyList<Organization>>` | GetAll(`OrganizationRequest` request) | Returns all [Octokit.Organization](Octokit#organization)s. | 
| `Task<IReadOnlyList<Organization>>` | GetAllForCurrent() | Returns all [Octokit.Organization](Octokit#organization)s for the current user. | 
| `Task<IReadOnlyList<Organization>>` | GetAllForCurrent(`ApiOptions` options) | Returns all [Octokit.Organization](Octokit#organization)s for the current user. | 
| `Task<IReadOnlyList<Organization>>` | GetAllForUser(`String` user) | Returns all [Octokit.Organization](Octokit#organization)s for the specified user. | 
| `Task<IReadOnlyList<Organization>>` | GetAllForUser(`String` user, `ApiOptions` options) | Returns all [Octokit.Organization](Octokit#organization)s for the specified user. | 
| `Task<Organization>` | Update(`String` org, `OrganizationUpdate` updateRequest) | Update the specified organization with data from [Octokit.OrganizationUpdate](Octokit#organizationupdate). | 


## `IProjectCardsClient`

A client for GitHub's Project Cards API.
```csharp
public interface Octokit.IProjectCardsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<ProjectCard>` | Create(`Int32` columnId, `NewProjectCard` newProjectCard) | Creates a card. | 
| `Task<Boolean>` | Delete(`Int32` id) | Deletes a card. | 
| `Task<ProjectCard>` | Get(`Int32` id) | Gets a single card. | 
| `Task<IReadOnlyList<ProjectCard>>` | GetAll(`Int32` columnId) | Gets all cards. | 
| `Task<IReadOnlyList<ProjectCard>>` | GetAll(`Int32` columnId, `ApiOptions` options) | Gets all cards. | 
| `Task<IReadOnlyList<ProjectCard>>` | GetAll(`Int32` columnId, `ProjectCardRequest` request) | Gets all cards. | 
| `Task<IReadOnlyList<ProjectCard>>` | GetAll(`Int32` columnId, `ProjectCardRequest` request, `ApiOptions` options) | Gets all cards. | 
| `Task<Boolean>` | Move(`Int32` id, `ProjectCardMove` position) | Moves a card. | 
| `Task<ProjectCard>` | Update(`Int32` id, `ProjectCardUpdate` projectCardUpdate) | Updates a card. | 


## `IProjectColumnsClient`

A client for GitHub's Project Columns API.
```csharp
public interface Octokit.IProjectColumnsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<ProjectColumn>` | Create(`Int32` projectId, `NewProjectColumn` newProjectColumn) | Creates a column. | 
| `Task<Boolean>` | Delete(`Int32` id) | Deletes a column. | 
| `Task<ProjectColumn>` | Get(`Int32` id) | Gets a single column. | 
| `Task<IReadOnlyList<ProjectColumn>>` | GetAll(`Int32` projectId) | Gets all columns. | 
| `Task<IReadOnlyList<ProjectColumn>>` | GetAll(`Int32` projectId, `ApiOptions` options) | Gets all columns. | 
| `Task<Boolean>` | Move(`Int32` id, `ProjectColumnMove` position) | Moves a column. | 
| `Task<ProjectColumn>` | Update(`Int32` id, `ProjectColumnUpdate` projectColumnUpdate) | Updates a column. | 


## `IProjectsClient`

A client for GitHub's Repository Projects API.
```csharp
public interface Octokit.IProjectsClient

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IProjectCardsClient` | Card | A client for GitHub's Project Cards API. | 
| `IProjectColumnsClient` | Column | A client for GitHub's Project Columns API. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Project>` | CreateForOrganization(`String` organization, `NewProject` newProject) | Creates a project for the specified organization. | 
| `Task<Project>` | CreateForRepository(`Int64` repositoryId, `NewProject` newProject) | Creates a project for this repository. | 
| `Task<Boolean>` | Delete(`Int32` id) | Deletes a project. | 
| `Task<Project>` | Get(`Int32` id) | Gets a single project for this repository. | 
| `Task<IReadOnlyList<Project>>` | GetAllForOrganization(`String` organization) | Get all projects for the specified organization. | 
| `Task<IReadOnlyList<Project>>` | GetAllForOrganization(`String` organization, `ProjectRequest` request) | Get all projects for the specified organization. | 
| `Task<IReadOnlyList<Project>>` | GetAllForOrganization(`String` organization, `ApiOptions` options) | Get all projects for the specified organization. | 
| `Task<IReadOnlyList<Project>>` | GetAllForOrganization(`String` organization, `ProjectRequest` request, `ApiOptions` options) | Get all projects for the specified organization. | 
| `Task<IReadOnlyList<Project>>` | GetAllForRepository(`String` owner, `String` name) | Get all projects for this repository. | 
| `Task<IReadOnlyList<Project>>` | GetAllForRepository(`String` owner, `String` name, `ProjectRequest` request) | Get all projects for this repository. | 
| `Task<IReadOnlyList<Project>>` | GetAllForRepository(`Int64` repositoryId) | Get all projects for this repository. | 
| `Task<IReadOnlyList<Project>>` | GetAllForRepository(`Int64` repositoryId, `ProjectRequest` request) | Get all projects for this repository. | 
| `Task<IReadOnlyList<Project>>` | GetAllForRepository(`String` owner, `String` name, `ApiOptions` options) | Get all projects for this repository. | 
| `Task<IReadOnlyList<Project>>` | GetAllForRepository(`String` owner, `String` name, `ProjectRequest` request, `ApiOptions` options) | Get all projects for this repository. | 
| `Task<IReadOnlyList<Project>>` | GetAllForRepository(`Int64` repositoryId, `ApiOptions` options) | Get all projects for this repository. | 
| `Task<IReadOnlyList<Project>>` | GetAllForRepository(`Int64` repositoryId, `ProjectRequest` request, `ApiOptions` options) | Get all projects for this repository. | 
| `Task<Project>` | Update(`Int32` id, `ProjectUpdate` projectUpdate) | Updates a project for this repository. | 


## `IPullRequestReviewCommentReactionsClient`

A client for GitHub's Reactions API.
```csharp
public interface Octokit.IPullRequestReviewCommentReactionsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Reaction>` | Create(`String` owner, `String` name, `Int32` number, `NewReaction` reaction) | Creates a reaction for a specified Pull Request Review Comment. | 
| `Task<Reaction>` | Create(`Int64` repositoryId, `Int32` number, `NewReaction` reaction) | Creates a reaction for a specified Pull Request Review Comment. | 
| `Task<IReadOnlyList<Reaction>>` | GetAll(`String` owner, `String` name, `Int32` number) | Get all reactions for a specified Pull Request Review Comment. | 
| `Task<IReadOnlyList<Reaction>>` | GetAll(`String` owner, `String` name, `Int32` number, `ApiOptions` options) | Get all reactions for a specified Pull Request Review Comment. | 
| `Task<IReadOnlyList<Reaction>>` | GetAll(`Int64` repositoryId, `Int32` number) | Get all reactions for a specified Pull Request Review Comment. | 
| `Task<IReadOnlyList<Reaction>>` | GetAll(`Int64` repositoryId, `Int32` number, `ApiOptions` options) | Get all reactions for a specified Pull Request Review Comment. | 


## `IPullRequestReviewCommentsClient`

A client for GitHub's Pull Request Review Comments API.
```csharp
public interface Octokit.IPullRequestReviewCommentsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<PullRequestReviewComment>` | Create(`String` owner, `String` name, `Int32` number, `PullRequestReviewCommentCreate` comment) | Creates a comment on a pull request review. | 
| `Task<PullRequestReviewComment>` | Create(`Int64` repositoryId, `Int32` number, `PullRequestReviewCommentCreate` comment) | Creates a comment on a pull request review. | 
| `Task<PullRequestReviewComment>` | CreateReply(`String` owner, `String` name, `Int32` number, `PullRequestReviewCommentReplyCreate` comment) | Creates a comment on a pull request review as a reply to another comment. | 
| `Task<PullRequestReviewComment>` | CreateReply(`Int64` repositoryId, `Int32` number, `PullRequestReviewCommentReplyCreate` comment) | Creates a comment on a pull request review as a reply to another comment. | 
| `Task` | Delete(`String` owner, `String` name, `Int32` number) | Deletes a comment on a pull request review. | 
| `Task` | Delete(`Int64` repositoryId, `Int32` number) | Deletes a comment on a pull request review. | 
| `Task<PullRequestReviewComment>` | Edit(`String` owner, `String` name, `Int32` number, `PullRequestReviewCommentEdit` comment) | Edits a comment on a pull request review. | 
| `Task<PullRequestReviewComment>` | Edit(`Int64` repositoryId, `Int32` number, `PullRequestReviewCommentEdit` comment) | Edits a comment on a pull request review. | 
| `Task<IReadOnlyList<PullRequestReviewComment>>` | GetAll(`String` owner, `String` name, `Int32` number) | Gets review comments for a specified pull request. | 
| `Task<IReadOnlyList<PullRequestReviewComment>>` | GetAll(`Int64` repositoryId, `Int32` number) | Gets review comments for a specified pull request. | 
| `Task<IReadOnlyList<PullRequestReviewComment>>` | GetAll(`String` owner, `String` name, `Int32` number, `ApiOptions` options) | Gets review comments for a specified pull request. | 
| `Task<IReadOnlyList<PullRequestReviewComment>>` | GetAll(`Int64` repositoryId, `Int32` number, `ApiOptions` options) | Gets review comments for a specified pull request. | 
| `Task<IReadOnlyList<PullRequestReviewComment>>` | GetAllForRepository(`String` owner, `String` name) | Gets a list of the pull request review comments in a specified repository. | 
| `Task<IReadOnlyList<PullRequestReviewComment>>` | GetAllForRepository(`Int64` repositoryId) | Gets a list of the pull request review comments in a specified repository. | 
| `Task<IReadOnlyList<PullRequestReviewComment>>` | GetAllForRepository(`String` owner, `String` name, `ApiOptions` options) | Gets a list of the pull request review comments in a specified repository. | 
| `Task<IReadOnlyList<PullRequestReviewComment>>` | GetAllForRepository(`Int64` repositoryId, `ApiOptions` options) | Gets a list of the pull request review comments in a specified repository. | 
| `Task<IReadOnlyList<PullRequestReviewComment>>` | GetAllForRepository(`String` owner, `String` name, `PullRequestReviewCommentRequest` request) | Gets a list of the pull request review comments in a specified repository. | 
| `Task<IReadOnlyList<PullRequestReviewComment>>` | GetAllForRepository(`Int64` repositoryId, `PullRequestReviewCommentRequest` request) | Gets a list of the pull request review comments in a specified repository. | 
| `Task<IReadOnlyList<PullRequestReviewComment>>` | GetAllForRepository(`String` owner, `String` name, `PullRequestReviewCommentRequest` request, `ApiOptions` options) | Gets a list of the pull request review comments in a specified repository. | 
| `Task<IReadOnlyList<PullRequestReviewComment>>` | GetAllForRepository(`Int64` repositoryId, `PullRequestReviewCommentRequest` request, `ApiOptions` options) | Gets a list of the pull request review comments in a specified repository. | 
| `Task<PullRequestReviewComment>` | GetComment(`String` owner, `String` name, `Int32` number) | Gets a single pull request review comment by number. | 
| `Task<PullRequestReviewComment>` | GetComment(`Int64` repositoryId, `Int32` number) | Gets a single pull request review comment by number. | 


## `IPullRequestReviewRequestsClient`

A client for GitHub's Pull Request Review Requests API.
```csharp
public interface Octokit.IPullRequestReviewRequestsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<PullRequest>` | Create(`String` owner, `String` name, `Int32` number, `PullRequestReviewRequest` users) | Creates review requests on a pull request for specified users. | 
| `Task<PullRequest>` | Create(`Int64` repositoryId, `Int32` number, `PullRequestReviewRequest` users) | Creates review requests on a pull request for specified users. | 
| `Task` | Delete(`String` owner, `String` name, `Int32` number, `PullRequestReviewRequest` users) | Deletes review request for given users on a pull request. | 
| `Task` | Delete(`Int64` repositoryId, `Int32` number, `PullRequestReviewRequest` users) | Deletes review request for given users on a pull request. | 
| `Task<RequestedReviews>` | Get(`String` owner, `String` name, `Int32` number) | Gets review requests for a specified pull request. | 
| `Task<RequestedReviews>` | Get(`Int64` repositoryId, `Int32` number) | Gets review requests for a specified pull request. | 


## `IPullRequestReviewsClient`

A client for GitHub's Pull Request Review API.
```csharp
public interface Octokit.IPullRequestReviewsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<PullRequestReview>` | Create(`String` owner, `String` name, `Int32` number, `PullRequestReviewCreate` review) | Creates a pull request review. | 
| `Task<PullRequestReview>` | Create(`Int64` repositoryId, `Int32` number, `PullRequestReviewCreate` review) | Creates a pull request review. | 
| `Task` | Delete(`String` owner, `String` name, `Int32` number, `Int64` reviewId) | Deletes a pull request review. | 
| `Task` | Delete(`Int64` repositoryId, `Int32` number, `Int64` reviewId) | Deletes a pull request review. | 
| `Task<PullRequestReview>` | Dismiss(`String` owner, `String` name, `Int32` number, `Int64` reviewId, `PullRequestReviewDismiss` dismissMessage) | Dismisses a pull request review. | 
| `Task<PullRequestReview>` | Dismiss(`Int64` repositoryId, `Int32` number, `Int64` reviewId, `PullRequestReviewDismiss` dismissMessage) | Dismisses a pull request review. | 
| `Task<PullRequestReview>` | Get(`String` owner, `String` name, `Int32` number, `Int64` reviewId) | Gets a single pull request review by ID. | 
| `Task<PullRequestReview>` | Get(`Int64` repositoryId, `Int32` number, `Int64` reviewId) | Gets a single pull request review by ID. | 
| `Task<IReadOnlyList<PullRequestReview>>` | GetAll(`String` owner, `String` name, `Int32` number) | Gets reviews for a specified pull request. | 
| `Task<IReadOnlyList<PullRequestReview>>` | GetAll(`Int64` repositoryId, `Int32` number) | Gets reviews for a specified pull request. | 
| `Task<IReadOnlyList<PullRequestReview>>` | GetAll(`String` owner, `String` name, `Int32` number, `ApiOptions` options) | Gets reviews for a specified pull request. | 
| `Task<IReadOnlyList<PullRequestReview>>` | GetAll(`Int64` repositoryId, `Int32` number, `ApiOptions` options) | Gets reviews for a specified pull request. | 
| `Task<IReadOnlyList<PullRequestReviewComment>>` | GetAllComments(`String` owner, `String` name, `Int32` number, `Int64` reviewId) | Lists comments for a single review | 
| `Task<IReadOnlyList<PullRequestReviewComment>>` | GetAllComments(`Int64` repositoryId, `Int32` number, `Int64` reviewId) | Lists comments for a single review | 
| `Task<IReadOnlyList<PullRequestReviewComment>>` | GetAllComments(`String` owner, `String` name, `Int32` number, `Int64` reviewId, `ApiOptions` options) | Lists comments for a single review | 
| `Task<IReadOnlyList<PullRequestReviewComment>>` | GetAllComments(`Int64` repositoryId, `Int32` number, `Int64` reviewId, `ApiOptions` options) | Lists comments for a single review | 
| `Task<PullRequestReview>` | Submit(`String` owner, `String` name, `Int32` number, `Int64` reviewId, `PullRequestReviewSubmit` submitMessage) | Submits a pull request review. | 
| `Task<PullRequestReview>` | Submit(`Int64` repositoryId, `Int32` number, `Int64` reviewId, `PullRequestReviewSubmit` submitMessage) | Submits a pull request review. | 


## `IPullRequestsClient`

A client for GitHub's Pull Requests API.
```csharp
public interface Octokit.IPullRequestsClient

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IPullRequestReviewsClient` | Review | Client for managing reviews. | 
| `IPullRequestReviewCommentsClient` | ReviewComment | Client for managing review comments. | 
| `IPullRequestReviewRequestsClient` | ReviewRequest | Client for managing review requests. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<IReadOnlyList<PullRequestCommit>>` | Commits(`String` owner, `String` name, `Int32` number) | Get the list of commits on a pull request. | 
| `Task<IReadOnlyList<PullRequestCommit>>` | Commits(`Int64` repositoryId, `Int32` number) | Get the list of commits on a pull request. | 
| `Task<PullRequest>` | Create(`String` owner, `String` name, `NewPullRequest` newPullRequest) | Create a pull request for the specified repository. | 
| `Task<PullRequest>` | Create(`Int64` repositoryId, `NewPullRequest` newPullRequest) | Create a pull request for the specified repository. | 
| `Task<IReadOnlyList<PullRequestFile>>` | Files(`String` owner, `String` name, `Int32` number) | Get the list of files on a pull request. | 
| `Task<IReadOnlyList<PullRequestFile>>` | Files(`Int64` repositoryId, `Int32` number) | Get the list of files on a pull request. | 
| `Task<PullRequest>` | Get(`String` owner, `String` name, `Int32` number) | Get a pull request by number. | 
| `Task<PullRequest>` | Get(`Int64` repositoryId, `Int32` number) | Get a pull request by number. | 
| `Task<IReadOnlyList<PullRequest>>` | GetAllForRepository(`String` owner, `String` name) | Get all open pull requests for the repository. | 
| `Task<IReadOnlyList<PullRequest>>` | GetAllForRepository(`Int64` repositoryId) | Get all open pull requests for the repository. | 
| `Task<IReadOnlyList<PullRequest>>` | GetAllForRepository(`String` owner, `String` name, `ApiOptions` options) | Get all open pull requests for the repository. | 
| `Task<IReadOnlyList<PullRequest>>` | GetAllForRepository(`Int64` repositoryId, `ApiOptions` options) | Get all open pull requests for the repository. | 
| `Task<IReadOnlyList<PullRequest>>` | GetAllForRepository(`String` owner, `String` name, `PullRequestRequest` request) | Get all open pull requests for the repository. | 
| `Task<IReadOnlyList<PullRequest>>` | GetAllForRepository(`Int64` repositoryId, `PullRequestRequest` request) | Get all open pull requests for the repository. | 
| `Task<IReadOnlyList<PullRequest>>` | GetAllForRepository(`String` owner, `String` name, `PullRequestRequest` request, `ApiOptions` options) | Get all open pull requests for the repository. | 
| `Task<IReadOnlyList<PullRequest>>` | GetAllForRepository(`Int64` repositoryId, `PullRequestRequest` request, `ApiOptions` options) | Get all open pull requests for the repository. | 
| `Task<PullRequestMerge>` | Merge(`String` owner, `String` name, `Int32` number, `MergePullRequest` mergePullRequest) | Merge a pull request. | 
| `Task<PullRequestMerge>` | Merge(`Int64` repositoryId, `Int32` number, `MergePullRequest` mergePullRequest) | Merge a pull request. | 
| `Task<Boolean>` | Merged(`String` owner, `String` name, `Int32` number) | Get the pull request merge status. | 
| `Task<Boolean>` | Merged(`Int64` repositoryId, `Int32` number) | Get the pull request merge status. | 
| `Task<PullRequest>` | Update(`String` owner, `String` name, `Int32` number, `PullRequestUpdate` pullRequestUpdate) | Create a pull request for the specified repository. | 
| `Task<PullRequest>` | Update(`Int64` repositoryId, `Int32` number, `PullRequestUpdate` pullRequestUpdate) | Create a pull request for the specified repository. | 


## `IReactionsClient`

A client for GitHub's Reactions Events API.
```csharp
public interface Octokit.IReactionsClient

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `ICommitCommentReactionsClient` | CommitComment | Access GitHub's Reactions API for Commit Comments. | 
| `IIssueReactionsClient` | Issue | Access GitHub's Reactions API for Issues. | 
| `IIssueCommentReactionsClient` | IssueComment | Access GitHub's Reactions API for Issue Comments. | 
| `IPullRequestReviewCommentReactionsClient` | PullRequestReviewComment | Access GitHub's Reactions API for Issue Comments. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task` | Delete(`Int32` number) | Delete a reaction. | 


## `IReadOnlyPagedCollection<T>`

Reflects a collection of data returned from an API that can be paged.
```csharp
public interface Octokit.IReadOnlyPagedCollection<T>
    : IReadOnlyList<T>, IReadOnlyCollection<T>, IEnumerable<T>, IEnumerable

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<IReadOnlyPagedCollection<T>>` | GetNextPage() | Returns the next page of items. | 


## `IReferencesClient`

A client for GitHub's References API.
```csharp
public interface Octokit.IReferencesClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Reference>` | Create(`String` owner, `String` name, `NewReference` reference) | Creates a reference for a given repository | 
| `Task<Reference>` | Create(`Int64` repositoryId, `NewReference` reference) | Creates a reference for a given repository | 
| `Task` | Delete(`String` owner, `String` name, `String` reference) | Deletes a reference for a given repository by reference name | 
| `Task` | Delete(`Int64` repositoryId, `String` reference) | Deletes a reference for a given repository by reference name | 
| `Task<Reference>` | Get(`String` owner, `String` name, `String` reference) | Gets a reference for a given repository by reference name | 
| `Task<Reference>` | Get(`Int64` repositoryId, `String` reference) | Gets a reference for a given repository by reference name | 
| `Task<IReadOnlyList<Reference>>` | GetAll(`String` owner, `String` name) | Gets all references for a given repository | 
| `Task<IReadOnlyList<Reference>>` | GetAll(`String` owner, `String` name, `ApiOptions` options) | Gets all references for a given repository | 
| `Task<IReadOnlyList<Reference>>` | GetAll(`Int64` repositoryId) | Gets all references for a given repository | 
| `Task<IReadOnlyList<Reference>>` | GetAll(`Int64` repositoryId, `ApiOptions` options) | Gets all references for a given repository | 
| `Task<IReadOnlyList<Reference>>` | GetAllForSubNamespace(`String` owner, `String` name, `String` subNamespace) | Gets references for a given repository by sub-namespace, i.e. "tags" or "heads" | 
| `Task<IReadOnlyList<Reference>>` | GetAllForSubNamespace(`String` owner, `String` name, `String` subNamespace, `ApiOptions` options) | Gets references for a given repository by sub-namespace, i.e. "tags" or "heads" | 
| `Task<IReadOnlyList<Reference>>` | GetAllForSubNamespace(`Int64` repositoryId, `String` subNamespace) | Gets references for a given repository by sub-namespace, i.e. "tags" or "heads" | 
| `Task<IReadOnlyList<Reference>>` | GetAllForSubNamespace(`Int64` repositoryId, `String` subNamespace, `ApiOptions` options) | Gets references for a given repository by sub-namespace, i.e. "tags" or "heads" | 
| `Task<Reference>` | Update(`String` owner, `String` name, `String` reference, `ReferenceUpdate` referenceUpdate) | Updates a reference for a given repository by reference name | 
| `Task<Reference>` | Update(`Int64` repositoryId, `String` reference, `ReferenceUpdate` referenceUpdate) | Updates a reference for a given repository by reference name | 


## `IReleasesClient`

A client for GitHub's Releases API.
```csharp
public interface Octokit.IReleasesClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Release>` | Create(`String` owner, `String` name, `NewRelease` data) | Creates a new [Octokit.Release](Octokit#release) for the specified repository. | 
| `Task<Release>` | Create(`Int64` repositoryId, `NewRelease` data) | Creates a new [Octokit.Release](Octokit#release) for the specified repository. | 
| `Task` | Delete(`String` owner, `String` name, `Int32` id) | Deletes an existing [Octokit.Release](Octokit#release) for the specified repository. | 
| `Task` | Delete(`Int64` repositoryId, `Int32` id) | Deletes an existing [Octokit.Release](Octokit#release) for the specified repository. | 
| `Task` | DeleteAsset(`String` owner, `String` name, `Int32` id) | Deletes the specified [Octokit.ReleaseAsset](Octokit#releaseasset) from the specified repository | 
| `Task` | DeleteAsset(`Int64` repositoryId, `Int32` id) | Deletes the specified [Octokit.ReleaseAsset](Octokit#releaseasset) from the specified repository | 
| `Task<Release>` | Edit(`String` owner, `String` name, `Int32` id, `ReleaseUpdate` data) | Edits an existing [Octokit.Release](Octokit#release) for the specified repository. | 
| `Task<Release>` | Edit(`Int64` repositoryId, `Int32` id, `ReleaseUpdate` data) | Edits an existing [Octokit.Release](Octokit#release) for the specified repository. | 
| `Task<ReleaseAsset>` | EditAsset(`String` owner, `String` name, `Int32` assetId, `ReleaseAssetUpdate` data) | Edits the [Octokit.ReleaseAsset](Octokit#releaseasset) for the specified release of the specified repository. | 
| `Task<ReleaseAsset>` | EditAsset(`Int64` repositoryId, `Int32` assetId, `ReleaseAssetUpdate` data) | Edits the [Octokit.ReleaseAsset](Octokit#releaseasset) for the specified release of the specified repository. | 
| `Task<Release>` | Get(`String` owner, `String` name, `Int32` id) | Gets a single [Octokit.Release](Octokit#release) for the specified repository. | 
| `Task<Release>` | Get(`String` owner, `String` name, `String` tag) | Gets a single [Octokit.Release](Octokit#release) for the specified repository. | 
| `Task<Release>` | Get(`Int64` repositoryId, `Int32` id) | Gets a single [Octokit.Release](Octokit#release) for the specified repository. | 
| `Task<Release>` | Get(`Int64` repositoryId, `String` tag) | Gets a single [Octokit.Release](Octokit#release) for the specified repository. | 
| `Task<IReadOnlyList<Release>>` | GetAll(`String` owner, `String` name) | Gets all [Octokit.Release](Octokit#release)s for the specified repository. | 
| `Task<IReadOnlyList<Release>>` | GetAll(`Int64` repositoryId) | Gets all [Octokit.Release](Octokit#release)s for the specified repository. | 
| `Task<IReadOnlyList<Release>>` | GetAll(`String` owner, `String` name, `ApiOptions` options) | Gets all [Octokit.Release](Octokit#release)s for the specified repository. | 
| `Task<IReadOnlyList<Release>>` | GetAll(`Int64` repositoryId, `ApiOptions` options) | Gets all [Octokit.Release](Octokit#release)s for the specified repository. | 
| `Task<IReadOnlyList<ReleaseAsset>>` | GetAllAssets(`String` owner, `String` name, `Int32` id) | Gets all [Octokit.ReleaseAsset](Octokit#releaseasset) for the specified release of the specified repository. | 
| `Task<IReadOnlyList<ReleaseAsset>>` | GetAllAssets(`Int64` repositoryId, `Int32` id) | Gets all [Octokit.ReleaseAsset](Octokit#releaseasset) for the specified release of the specified repository. | 
| `Task<IReadOnlyList<ReleaseAsset>>` | GetAllAssets(`String` owner, `String` name, `Int32` id, `ApiOptions` options) | Gets all [Octokit.ReleaseAsset](Octokit#releaseasset) for the specified release of the specified repository. | 
| `Task<IReadOnlyList<ReleaseAsset>>` | GetAllAssets(`Int64` repositoryId, `Int32` id, `ApiOptions` options) | Gets all [Octokit.ReleaseAsset](Octokit#releaseasset) for the specified release of the specified repository. | 
| `Task<ReleaseAsset>` | GetAsset(`String` owner, `String` name, `Int32` assetId) | Gets the specified [Octokit.ReleaseAsset](Octokit#releaseasset) for the specified release of the specified repository. | 
| `Task<ReleaseAsset>` | GetAsset(`Int64` repositoryId, `Int32` assetId) | Gets the specified [Octokit.ReleaseAsset](Octokit#releaseasset) for the specified release of the specified repository. | 
| `Task<Release>` | GetLatest(`String` owner, `String` name) | Gets the latest [Octokit.Release](Octokit#release) for the specified repository. | 
| `Task<Release>` | GetLatest(`Int64` repositoryId) | Gets the latest [Octokit.Release](Octokit#release) for the specified repository. | 
| `Task<ReleaseAsset>` | UploadAsset(`Release` release, `ReleaseAssetUpload` data, `CancellationToken` cancellationToken = null) | Uploads a [Octokit.ReleaseAsset](Octokit#releaseasset) for the specified release. | 


## `IRepoCollaboratorsClient`

A client for GitHub's Collaborators on a Repository.
```csharp
public interface Octokit.IRepoCollaboratorsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task` | Add(`String` owner, `String` name, `String` user) | Adds a new collaborator to the repository. | 
| `Task<Boolean>` | Add(`String` owner, `String` name, `String` user, `CollaboratorRequest` permission) | Adds a new collaborator to the repository. | 
| `Task` | Add(`Int64` repositoryId, `String` user) | Adds a new collaborator to the repository. | 
| `Task<Boolean>` | Add(`Int64` repositoryId, `String` user, `CollaboratorRequest` permission) | Adds a new collaborator to the repository. | 
| `Task` | Delete(`String` owner, `String` name, `String` user) | Deletes a collaborator from the repository. | 
| `Task` | Delete(`Int64` repositoryId, `String` user) | Deletes a collaborator from the repository. | 
| `Task<IReadOnlyList<User>>` | GetAll(`String` owner, `String` name) | Gets all the collaborators on a repository. | 
| `Task<IReadOnlyList<User>>` | GetAll(`Int64` repositoryId) | Gets all the collaborators on a repository. | 
| `Task<IReadOnlyList<User>>` | GetAll(`String` owner, `String` name, `ApiOptions` options) | Gets all the collaborators on a repository. | 
| `Task<IReadOnlyList<User>>` | GetAll(`Int64` repositoryId, `ApiOptions` options) | Gets all the collaborators on a repository. | 
| `Task<IReadOnlyList<User>>` | GetAll(`String` owner, `String` name, `RepositoryCollaboratorListRequest` request) | Gets all the collaborators on a repository. | 
| `Task<IReadOnlyList<User>>` | GetAll(`Int64` repositoryId, `RepositoryCollaboratorListRequest` request) | Gets all the collaborators on a repository. | 
| `Task<IReadOnlyList<User>>` | GetAll(`String` owner, `String` name, `RepositoryCollaboratorListRequest` request, `ApiOptions` options) | Gets all the collaborators on a repository. | 
| `Task<IReadOnlyList<User>>` | GetAll(`Int64` repositoryId, `RepositoryCollaboratorListRequest` request, `ApiOptions` options) | Gets all the collaborators on a repository. | 
| `Task<RepositoryInvitation>` | Invite(`String` owner, `String` name, `String` user) | Invites a new collaborator to the repo | 
| `Task<RepositoryInvitation>` | Invite(`String` owner, `String` name, `String` user, `CollaboratorRequest` permission) | Invites a new collaborator to the repo | 
| `Task<RepositoryInvitation>` | Invite(`Int64` repositoryId, `String` user) | Invites a new collaborator to the repo | 
| `Task<RepositoryInvitation>` | Invite(`Int64` repositoryId, `String` user, `CollaboratorRequest` permission) | Invites a new collaborator to the repo | 
| `Task<Boolean>` | IsCollaborator(`String` owner, `String` name, `String` user) | Checks if a user is a collaborator on a repository. | 
| `Task<Boolean>` | IsCollaborator(`Int64` repositoryId, `String` user) | Checks if a user is a collaborator on a repository. | 
| `Task<CollaboratorPermission>` | ReviewPermission(`String` owner, `String` name, `String` user) | Review a user's permission level in a repository | 
| `Task<CollaboratorPermission>` | ReviewPermission(`Int64` repositoryId, `String` user) | Review a user's permission level in a repository | 


## `IRepositoriesClient`

A client for GitHub's Repositories API.
```csharp
public interface Octokit.IRepositoriesClient

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IRepositoryBranchesClient` | Branch | Client for managing branches in a repository. | 
| `IRepoCollaboratorsClient` | Collaborator | A client for GitHub's Repo Collaborators. | 
| `IRepositoryCommentsClient` | Comment | Client for managing commit comments in a repository. | 
| `IRepositoryCommitsClient` | Commit | Client for GitHub's Repository Commits API | 
| `IRepositoryContentsClient` | Content | Client for managing the contents of a repository. | 
| `IRepositoryDeployKeysClient` | DeployKeys | Client for managing deploy keys in a repository. | 
| `IDeploymentsClient` | Deployment | Client for GitHub's Repository Deployments API | 
| `IRepositoryForksClient` | Forks | A client for GitHub's Repository Forks API. | 
| `IRepositoryHooksClient` | Hooks | A client for GitHub's Repository Hooks API. | 
| `IRepositoryInvitationsClient` | Invitation | A client for GitHub's Repository Invitations API. | 
| `IMergingClient` | Merging | Client for GitHub's Repository Merging API | 
| `IRepositoryPagesClient` | Page | A client for GitHub's Repository Pages API. | 
| `IProjectsClient` | Project | Access GitHub's Repository Projects API | 
| `IPullRequestsClient` | PullRequest | Client for managing pull requests. | 
| `IReleasesClient` | Release | Access GitHub's Releases API. | 
| `IStatisticsClient` | Statistics | Client for GitHub's Repository Statistics API.  Note that the GitHub API uses caching on these endpoints,  see <a href="https://developer.github.com/v3/repos/statistics/#a-word-about-caching">a word about caching</a> for more details. | 
| `ICommitStatusClient` | Status | A client for GitHub's Commit Status API. | 
| `IRepositoryTrafficClient` | Traffic | Access GitHub's Repository Traffic API | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Repository>` | Create(`NewRepository` newRepository) | Creates a new repository for the current user. | 
| `Task<Repository>` | Create(`String` organizationLogin, `NewRepository` newRepository) | Creates a new repository for the current user. | 
| `Task` | Delete(`String` owner, `String` name) | Deletes the specified repository. | 
| `Task` | Delete(`Int64` repositoryId) | Deletes the specified repository. | 
| `Task<Repository>` | Edit(`String` owner, `String` name, `RepositoryUpdate` update) | Updates the specified repository with the values given in `` | 
| `Task<Repository>` | Edit(`Int64` repositoryId, `RepositoryUpdate` update) | Updates the specified repository with the values given in `` | 
| `Task<Repository>` | Get(`String` owner, `String` name) | Gets the specified repository. | 
| `Task<Repository>` | Get(`Int64` repositoryId) | Gets the specified repository. | 
| `Task<IReadOnlyList<RepositoryContributor>>` | GetAllContributors(`String` owner, `String` name) | Gets all contributors for the specified repository. Does not include anonymous contributors. | 
| `Task<IReadOnlyList<RepositoryContributor>>` | GetAllContributors(`Int64` repositoryId) | Gets all contributors for the specified repository. Does not include anonymous contributors. | 
| `Task<IReadOnlyList<RepositoryContributor>>` | GetAllContributors(`String` owner, `String` name, `ApiOptions` options) | Gets all contributors for the specified repository. Does not include anonymous contributors. | 
| `Task<IReadOnlyList<RepositoryContributor>>` | GetAllContributors(`Int64` repositoryId, `ApiOptions` options) | Gets all contributors for the specified repository. Does not include anonymous contributors. | 
| `Task<IReadOnlyList<RepositoryContributor>>` | GetAllContributors(`String` owner, `String` name, `Boolean` includeAnonymous) | Gets all contributors for the specified repository. Does not include anonymous contributors. | 
| `Task<IReadOnlyList<RepositoryContributor>>` | GetAllContributors(`Int64` repositoryId, `Boolean` includeAnonymous) | Gets all contributors for the specified repository. Does not include anonymous contributors. | 
| `Task<IReadOnlyList<RepositoryContributor>>` | GetAllContributors(`String` owner, `String` name, `Boolean` includeAnonymous, `ApiOptions` options) | Gets all contributors for the specified repository. Does not include anonymous contributors. | 
| `Task<IReadOnlyList<RepositoryContributor>>` | GetAllContributors(`Int64` repositoryId, `Boolean` includeAnonymous, `ApiOptions` options) | Gets all contributors for the specified repository. Does not include anonymous contributors. | 
| `Task<IReadOnlyList<Repository>>` | GetAllForCurrent() | Gets all repositories owned by the current user. | 
| `Task<IReadOnlyList<Repository>>` | GetAllForCurrent(`ApiOptions` options) | Gets all repositories owned by the current user. | 
| `Task<IReadOnlyList<Repository>>` | GetAllForCurrent(`RepositoryRequest` request) | Gets all repositories owned by the current user. | 
| `Task<IReadOnlyList<Repository>>` | GetAllForCurrent(`RepositoryRequest` request, `ApiOptions` options) | Gets all repositories owned by the current user. | 
| `Task<IReadOnlyList<Repository>>` | GetAllForOrg(`String` organization) | Gets all repositories owned by the specified organization. | 
| `Task<IReadOnlyList<Repository>>` | GetAllForOrg(`String` organization, `ApiOptions` options) | Gets all repositories owned by the specified organization. | 
| `Task<IReadOnlyList<Repository>>` | GetAllForUser(`String` login) | Gets all repositories owned by the specified user. | 
| `Task<IReadOnlyList<Repository>>` | GetAllForUser(`String` login, `ApiOptions` options) | Gets all repositories owned by the specified user. | 
| `Task<IReadOnlyList<RepositoryLanguage>>` | GetAllLanguages(`String` owner, `String` name) | Gets all languages for the specified repository. | 
| `Task<IReadOnlyList<RepositoryLanguage>>` | GetAllLanguages(`Int64` repositoryId) | Gets all languages for the specified repository. | 
| `Task<IReadOnlyList<Repository>>` | GetAllPublic() | Gets all public repositories. | 
| `Task<IReadOnlyList<Repository>>` | GetAllPublic(`PublicRepositoryRequest` request) | Gets all public repositories. | 
| `Task<IReadOnlyList<RepositoryTag>>` | GetAllTags(`String` owner, `String` name) | Gets all tags for the specified repository. | 
| `Task<IReadOnlyList<RepositoryTag>>` | GetAllTags(`Int64` repositoryId) | Gets all tags for the specified repository. | 
| `Task<IReadOnlyList<RepositoryTag>>` | GetAllTags(`String` owner, `String` name, `ApiOptions` options) | Gets all tags for the specified repository. | 
| `Task<IReadOnlyList<RepositoryTag>>` | GetAllTags(`Int64` repositoryId, `ApiOptions` options) | Gets all tags for the specified repository. | 
| `Task<IReadOnlyList<Team>>` | GetAllTeams(`String` owner, `String` name) | Gets all teams for the specified repository. | 
| `Task<IReadOnlyList<Team>>` | GetAllTeams(`Int64` repositoryId) | Gets all teams for the specified repository. | 
| `Task<IReadOnlyList<Team>>` | GetAllTeams(`String` owner, `String` name, `ApiOptions` options) | Gets all teams for the specified repository. | 
| `Task<IReadOnlyList<Team>>` | GetAllTeams(`Int64` repositoryId, `ApiOptions` options) | Gets all teams for the specified repository. | 
| `Task<RepositoryContentLicense>` | GetLicenseContents(`String` owner, `String` name) | Get the contents of a repository's license | 
| `Task<RepositoryContentLicense>` | GetLicenseContents(`Int64` repositoryId) | Get the contents of a repository's license | 
| `Task<Repository>` | Transfer(`String` owner, `String` name, `RepositoryTransfer` repositoryTransfer) | Transfers the ownership of the specified repository. | 
| `Task<Repository>` | Transfer(`Int64` repositoryId, `RepositoryTransfer` repositoryTransfer) | Transfers the ownership of the specified repository. | 


## `IRepositoryBranchesClient`

A client for GitHub's Repository Branches API.
```csharp
public interface Octokit.IRepositoryBranchesClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<EnforceAdmins>` | AddAdminEnforcement(`String` owner, `String` name, `String` branch) | Add admin enforcement to protected branch | 
| `Task<EnforceAdmins>` | AddAdminEnforcement(`Int64` repositoryId, `String` branch) | Add admin enforcement to protected branch | 
| `Task<IReadOnlyList<Team>>` | AddProtectedBranchTeamRestrictions(`String` owner, `String` name, `String` branch, `BranchProtectionTeamCollection` teams) | Add team restrictions for the specified branch (applies only to Organization owned repositories) | 
| `Task<IReadOnlyList<Team>>` | AddProtectedBranchTeamRestrictions(`Int64` repositoryId, `String` branch, `BranchProtectionTeamCollection` teams) | Add team restrictions for the specified branch (applies only to Organization owned repositories) | 
| `Task<IReadOnlyList<User>>` | AddProtectedBranchUserRestrictions(`String` owner, `String` name, `String` branch, `BranchProtectionUserCollection` users) | Add user restrictions for the specified branch (applies only to Organization owned repositories) | 
| `Task<IReadOnlyList<User>>` | AddProtectedBranchUserRestrictions(`Int64` repositoryId, `String` branch, `BranchProtectionUserCollection` users) | Add user restrictions for the specified branch (applies only to Organization owned repositories) | 
| `Task<IReadOnlyList<String>>` | AddRequiredStatusChecksContexts(`String` owner, `String` name, `String` branch, `IReadOnlyList<String>` contexts) | Add the required status checks context for the specified branch | 
| `Task<IReadOnlyList<String>>` | AddRequiredStatusChecksContexts(`Int64` repositoryId, `String` branch, `IReadOnlyList<String>` contexts) | Add the required status checks context for the specified branch | 
| `Task<Boolean>` | DeleteBranchProtection(`String` owner, `String` name, `String` branch) | Remove the branch protection settings for the specified branch | 
| `Task<Boolean>` | DeleteBranchProtection(`Int64` repositoryId, `String` branch) | Remove the branch protection settings for the specified branch | 
| `Task<Boolean>` | DeleteProtectedBranchRestrictions(`String` owner, `String` name, `String` branch) | Remove restrictions for the specified branch (applies only to Organization owned repositories) | 
| `Task<Boolean>` | DeleteProtectedBranchRestrictions(`Int64` repositoryId, `String` branch) | Remove restrictions for the specified branch (applies only to Organization owned repositories) | 
| `Task<IReadOnlyList<Team>>` | DeleteProtectedBranchTeamRestrictions(`String` owner, `String` name, `String` branch, `BranchProtectionTeamCollection` teams) | Remove team restrictions for the specified branch (applies only to Organization owned repositories) | 
| `Task<IReadOnlyList<Team>>` | DeleteProtectedBranchTeamRestrictions(`Int64` repositoryId, `String` branch, `BranchProtectionTeamCollection` teams) | Remove team restrictions for the specified branch (applies only to Organization owned repositories) | 
| `Task<IReadOnlyList<User>>` | DeleteProtectedBranchUserRestrictions(`String` owner, `String` name, `String` branch, `BranchProtectionUserCollection` users) | Remove user restrictions for the specified branch (applies only to Organization owned repositories) | 
| `Task<IReadOnlyList<User>>` | DeleteProtectedBranchUserRestrictions(`Int64` repositoryId, `String` branch, `BranchProtectionUserCollection` users) | Remove user restrictions for the specified branch (applies only to Organization owned repositories) | 
| `Task<Boolean>` | DeleteRequiredStatusChecks(`String` owner, `String` name, `String` branch) | Remove required status checks for the specified branch | 
| `Task<Boolean>` | DeleteRequiredStatusChecks(`Int64` repositoryId, `String` branch) | Remove required status checks for the specified branch | 
| `Task<IReadOnlyList<String>>` | DeleteRequiredStatusChecksContexts(`String` owner, `String` name, `String` branch, `IReadOnlyList<String>` contexts) | Remove the required status checks contexts for the specified branch | 
| `Task<IReadOnlyList<String>>` | DeleteRequiredStatusChecksContexts(`Int64` repositoryId, `String` branch, `IReadOnlyList<String>` contexts) | Remove the required status checks contexts for the specified branch | 
| `Task<Branch>` | Get(`String` owner, `String` name, `String` branch) | Gets the specified branch. | 
| `Task<Branch>` | Get(`Int64` repositoryId, `String` branch) | Gets the specified branch. | 
| `Task<EnforceAdmins>` | GetAdminEnforcement(`String` owner, `String` name, `String` branch) | Get admin enforcement of protected branch | 
| `Task<EnforceAdmins>` | GetAdminEnforcement(`Int64` repositoryId, `String` branch) | Get admin enforcement of protected branch | 
| `Task<IReadOnlyList<Branch>>` | GetAll(`String` owner, `String` name) | Gets all the branches for the specified repository. | 
| `Task<IReadOnlyList<Branch>>` | GetAll(`Int64` repositoryId) | Gets all the branches for the specified repository. | 
| `Task<IReadOnlyList<Branch>>` | GetAll(`String` owner, `String` name, `ApiOptions` options) | Gets all the branches for the specified repository. | 
| `Task<IReadOnlyList<Branch>>` | GetAll(`Int64` repositoryId, `ApiOptions` options) | Gets all the branches for the specified repository. | 
| `Task<IReadOnlyList<Team>>` | GetAllProtectedBranchTeamRestrictions(`String` owner, `String` name, `String` branch) | Get team restrictions for the specified branch (applies only to Organization owned repositories) | 
| `Task<IReadOnlyList<Team>>` | GetAllProtectedBranchTeamRestrictions(`Int64` repositoryId, `String` branch) | Get team restrictions for the specified branch (applies only to Organization owned repositories) | 
| `Task<IReadOnlyList<User>>` | GetAllProtectedBranchUserRestrictions(`String` owner, `String` name, `String` branch) | Get user restrictions for the specified branch (applies only to Organization owned repositories) | 
| `Task<IReadOnlyList<User>>` | GetAllProtectedBranchUserRestrictions(`Int64` repositoryId, `String` branch) | Get user restrictions for the specified branch (applies only to Organization owned repositories) | 
| `Task<IReadOnlyList<String>>` | GetAllRequiredStatusChecksContexts(`String` owner, `String` name, `String` branch) | Get the required status checks contexts for the specified branch | 
| `Task<IReadOnlyList<String>>` | GetAllRequiredStatusChecksContexts(`Int64` repositoryId, `String` branch) | Get the required status checks contexts for the specified branch | 
| `Task<BranchProtectionSettings>` | GetBranchProtection(`String` owner, `String` name, `String` branch) | Get the branch protection settings for the specified branch | 
| `Task<BranchProtectionSettings>` | GetBranchProtection(`Int64` repositoryId, `String` branch) | Get the branch protection settings for the specified branch | 
| `Task<BranchProtectionPushRestrictions>` | GetProtectedBranchRestrictions(`String` owner, `String` name, `String` branch) | Get restrictions for the specified branch (applies only to Organization owned repositories) | 
| `Task<BranchProtectionPushRestrictions>` | GetProtectedBranchRestrictions(`Int64` repositoryId, `String` branch) | Get restrictions for the specified branch (applies only to Organization owned repositories) | 
| `Task<BranchProtectionRequiredStatusChecks>` | GetRequiredStatusChecks(`String` owner, `String` name, `String` branch) | Get the required status checks for the specified branch | 
| `Task<BranchProtectionRequiredStatusChecks>` | GetRequiredStatusChecks(`Int64` repositoryId, `String` branch) | Get the required status checks for the specified branch | 
| `Task<BranchProtectionRequiredReviews>` | GetReviewEnforcement(`String` owner, `String` name, `String` branch) | Get required pull request review enforcement of protected branch | 
| `Task<BranchProtectionRequiredReviews>` | GetReviewEnforcement(`Int64` repositoryId, `String` branch) | Get required pull request review enforcement of protected branch | 
| `Task<Boolean>` | RemoveAdminEnforcement(`String` owner, `String` name, `String` branch) | Remove admin enforcement on protected branch | 
| `Task<Boolean>` | RemoveAdminEnforcement(`Int64` repositoryId, `String` branch) | Remove admin enforcement on protected branch | 
| `Task<Boolean>` | RemoveReviewEnforcement(`String` owner, `String` name, `String` branch) | Remove required pull request review enforcement of protected branch | 
| `Task<Boolean>` | RemoveReviewEnforcement(`Int64` repositoryId, `String` branch) | Remove required pull request review enforcement of protected branch | 
| `Task<BranchProtectionSettings>` | UpdateBranchProtection(`String` owner, `String` name, `String` branch, `BranchProtectionSettingsUpdate` update) | Update the branch protection settings for the specified branch | 
| `Task<BranchProtectionSettings>` | UpdateBranchProtection(`Int64` repositoryId, `String` branch, `BranchProtectionSettingsUpdate` update) | Update the branch protection settings for the specified branch | 
| `Task<IReadOnlyList<Team>>` | UpdateProtectedBranchTeamRestrictions(`String` owner, `String` name, `String` branch, `BranchProtectionTeamCollection` teams) | Replace team restrictions for the specified branch (applies only to Organization owned repositories) | 
| `Task<IReadOnlyList<Team>>` | UpdateProtectedBranchTeamRestrictions(`Int64` repositoryId, `String` branch, `BranchProtectionTeamCollection` teams) | Replace team restrictions for the specified branch (applies only to Organization owned repositories) | 
| `Task<IReadOnlyList<User>>` | UpdateProtectedBranchUserRestrictions(`String` owner, `String` name, `String` branch, `BranchProtectionUserCollection` users) | Replace user restrictions for the specified branch (applies only to Organization owned repositories) | 
| `Task<IReadOnlyList<User>>` | UpdateProtectedBranchUserRestrictions(`Int64` repositoryId, `String` branch, `BranchProtectionUserCollection` users) | Replace user restrictions for the specified branch (applies only to Organization owned repositories) | 
| `Task<BranchProtectionRequiredStatusChecks>` | UpdateRequiredStatusChecks(`String` owner, `String` name, `String` branch, `BranchProtectionRequiredStatusChecksUpdate` update) | Replace required status checks for the specified branch | 
| `Task<BranchProtectionRequiredStatusChecks>` | UpdateRequiredStatusChecks(`Int64` repositoryId, `String` branch, `BranchProtectionRequiredStatusChecksUpdate` update) | Replace required status checks for the specified branch | 
| `Task<IReadOnlyList<String>>` | UpdateRequiredStatusChecksContexts(`String` owner, `String` name, `String` branch, `IReadOnlyList<String>` contexts) | Replace the required status checks contexts for the specified branch | 
| `Task<IReadOnlyList<String>>` | UpdateRequiredStatusChecksContexts(`Int64` repositoryId, `String` branch, `IReadOnlyList<String>` contexts) | Replace the required status checks contexts for the specified branch | 
| `Task<BranchProtectionRequiredReviews>` | UpdateReviewEnforcement(`String` owner, `String` name, `String` branch, `BranchProtectionRequiredReviewsUpdate` update) | Update required pull request review enforcement of protected branch | 
| `Task<BranchProtectionRequiredReviews>` | UpdateReviewEnforcement(`Int64` repositoryId, `String` branch, `BranchProtectionRequiredReviewsUpdate` update) | Update required pull request review enforcement of protected branch | 


## `IRepositoryCommentsClient`

A client for GitHub's Repository Comments API.
```csharp
public interface Octokit.IRepositoryCommentsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<CommitComment>` | Create(`String` owner, `String` name, `String` sha, `NewCommitComment` newCommitComment) | Creates a new Commit Comment for a specified Commit. | 
| `Task<CommitComment>` | Create(`Int64` repositoryId, `String` sha, `NewCommitComment` newCommitComment) | Creates a new Commit Comment for a specified Commit. | 
| `Task` | Delete(`String` owner, `String` name, `Int32` number) | Deletes the specified Commit Comment | 
| `Task` | Delete(`Int64` repositoryId, `Int32` number) | Deletes the specified Commit Comment | 
| `Task<CommitComment>` | Get(`String` owner, `String` name, `Int32` number) | Gets a single Repository Comment by number. | 
| `Task<CommitComment>` | Get(`Int64` repositoryId, `Int32` number) | Gets a single Repository Comment by number. | 
| `Task<IReadOnlyList<CommitComment>>` | GetAllForCommit(`String` owner, `String` name, `String` sha) | Gets Commit Comments for a specified Commit. | 
| `Task<IReadOnlyList<CommitComment>>` | GetAllForCommit(`Int64` repositoryId, `String` sha) | Gets Commit Comments for a specified Commit. | 
| `Task<IReadOnlyList<CommitComment>>` | GetAllForCommit(`String` owner, `String` name, `String` sha, `ApiOptions` options) | Gets Commit Comments for a specified Commit. | 
| `Task<IReadOnlyList<CommitComment>>` | GetAllForCommit(`Int64` repositoryId, `String` sha, `ApiOptions` options) | Gets Commit Comments for a specified Commit. | 
| `Task<IReadOnlyList<CommitComment>>` | GetAllForRepository(`String` owner, `String` name) | Gets Commit Comments for a repository. | 
| `Task<IReadOnlyList<CommitComment>>` | GetAllForRepository(`Int64` repositoryId) | Gets Commit Comments for a repository. | 
| `Task<IReadOnlyList<CommitComment>>` | GetAllForRepository(`String` owner, `String` name, `ApiOptions` options) | Gets Commit Comments for a repository. | 
| `Task<IReadOnlyList<CommitComment>>` | GetAllForRepository(`Int64` repositoryId, `ApiOptions` options) | Gets Commit Comments for a repository. | 
| `Task<CommitComment>` | Update(`String` owner, `String` name, `Int32` number, `String` commentUpdate) | Updates a specified Commit Comment. | 
| `Task<CommitComment>` | Update(`Int64` repositoryId, `Int32` number, `String` commentUpdate) | Updates a specified Commit Comment. | 


## `IRepositoryCommitsClient`

A client for GitHub's Repository Commits API.
```csharp
public interface Octokit.IRepositoryCommitsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<CompareResult>` | Compare(`String` owner, `String` name, `String` base, `String` head) | Compare two references in a repository | 
| `Task<CompareResult>` | Compare(`Int64` repositoryId, `String` base, `String` head) | Compare two references in a repository | 
| `Task<GitHubCommit>` | Get(`String` owner, `String` name, `String` reference) | Gets a single commit for a given repository | 
| `Task<GitHubCommit>` | Get(`Int64` repositoryId, `String` reference) | Gets a single commit for a given repository | 
| `Task<IReadOnlyList<GitHubCommit>>` | GetAll(`String` owner, `String` name) | Gets all commits for a given repository | 
| `Task<IReadOnlyList<GitHubCommit>>` | GetAll(`Int64` repositoryId) | Gets all commits for a given repository | 
| `Task<IReadOnlyList<GitHubCommit>>` | GetAll(`String` owner, `String` name, `ApiOptions` options) | Gets all commits for a given repository | 
| `Task<IReadOnlyList<GitHubCommit>>` | GetAll(`Int64` repositoryId, `ApiOptions` options) | Gets all commits for a given repository | 
| `Task<IReadOnlyList<GitHubCommit>>` | GetAll(`String` owner, `String` name, `CommitRequest` request) | Gets all commits for a given repository | 
| `Task<IReadOnlyList<GitHubCommit>>` | GetAll(`Int64` repositoryId, `CommitRequest` request) | Gets all commits for a given repository | 
| `Task<IReadOnlyList<GitHubCommit>>` | GetAll(`String` owner, `String` name, `CommitRequest` request, `ApiOptions` options) | Gets all commits for a given repository | 
| `Task<IReadOnlyList<GitHubCommit>>` | GetAll(`Int64` repositoryId, `CommitRequest` request, `ApiOptions` options) | Gets all commits for a given repository | 
| `Task<String>` | GetSha1(`String` owner, `String` name, `String` reference) | Get the SHA-1 of a commit reference | 
| `Task<String>` | GetSha1(`Int64` repositoryId, `String` reference) | Get the SHA-1 of a commit reference | 


## `IRepositoryContentsClient`

Client for accessing contents of files within a repository as base64 encoded content.
```csharp
public interface Octokit.IRepositoryContentsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<RepositoryContentChangeSet>` | CreateFile(`String` owner, `String` name, `String` path, `CreateFileRequest` request) | Creates a commit that creates a new file in a repository. | 
| `Task<RepositoryContentChangeSet>` | CreateFile(`Int64` repositoryId, `String` path, `CreateFileRequest` request) | Creates a commit that creates a new file in a repository. | 
| `Task` | DeleteFile(`String` owner, `String` name, `String` path, `DeleteFileRequest` request) | Creates a commit that deletes a file in a repository. | 
| `Task` | DeleteFile(`Int64` repositoryId, `String` path, `DeleteFileRequest` request) | Creates a commit that deletes a file in a repository. | 
| `Task<IReadOnlyList<RepositoryContent>>` | GetAllContents(`String` owner, `String` name, `String` path) | Returns the contents of a file or directory in a repository. | 
| `Task<IReadOnlyList<RepositoryContent>>` | GetAllContents(`Int64` repositoryId, `String` path) | Returns the contents of a file or directory in a repository. | 
| `Task<IReadOnlyList<RepositoryContent>>` | GetAllContents(`String` owner, `String` name) | Returns the contents of a file or directory in a repository. | 
| `Task<IReadOnlyList<RepositoryContent>>` | GetAllContents(`Int64` repositoryId) | Returns the contents of a file or directory in a repository. | 
| `Task<IReadOnlyList<RepositoryContent>>` | GetAllContentsByRef(`String` owner, `String` name, `String` path, `String` reference) | Returns the contents of a file or directory in a repository. | 
| `Task<IReadOnlyList<RepositoryContent>>` | GetAllContentsByRef(`Int64` repositoryId, `String` path, `String` reference) | Returns the contents of a file or directory in a repository. | 
| `Task<IReadOnlyList<RepositoryContent>>` | GetAllContentsByRef(`String` owner, `String` name, `String` reference) | Returns the contents of a file or directory in a repository. | 
| `Task<IReadOnlyList<RepositoryContent>>` | GetAllContentsByRef(`Int64` repositoryId, `String` reference) | Returns the contents of a file or directory in a repository. | 
| `Task<Byte[]>` | GetArchive(`String` owner, `String` name) | Get an archive of a given repository's contents | 
| `Task<Byte[]>` | GetArchive(`Int64` repositoryId) | Get an archive of a given repository's contents | 
| `Task<Byte[]>` | GetArchive(`String` owner, `String` name, `ArchiveFormat` archiveFormat) | Get an archive of a given repository's contents | 
| `Task<Byte[]>` | GetArchive(`Int64` repositoryId, `ArchiveFormat` archiveFormat) | Get an archive of a given repository's contents | 
| `Task<Byte[]>` | GetArchive(`String` owner, `String` name, `ArchiveFormat` archiveFormat, `String` reference) | Get an archive of a given repository's contents | 
| `Task<Byte[]>` | GetArchive(`Int64` repositoryId, `ArchiveFormat` archiveFormat, `String` reference) | Get an archive of a given repository's contents | 
| `Task<Byte[]>` | GetArchive(`String` owner, `String` name, `ArchiveFormat` archiveFormat, `String` reference, `TimeSpan` timeout) | Get an archive of a given repository's contents | 
| `Task<Byte[]>` | GetArchive(`Int64` repositoryId, `ArchiveFormat` archiveFormat, `String` reference, `TimeSpan` timeout) | Get an archive of a given repository's contents | 
| `Task<Byte[]>` | GetRawContent(`String` owner, `String` name, `String` path) | Returns the raw content of the file at the given `` or <c>null</c> if the path is a directory. | 
| `Task<Byte[]>` | GetRawContentByRef(`String` owner, `String` name, `String` path, `String` reference) | Returns the raw content of the file at the given `` or <c>null</c> if the path is a directory. | 
| `Task<Readme>` | GetReadme(`String` owner, `String` name) | Gets the preferred README for the specified repository. | 
| `Task<Readme>` | GetReadme(`Int64` repositoryId) | Gets the preferred README for the specified repository. | 
| `Task<String>` | GetReadmeHtml(`String` owner, `String` name) | Gets the preferred README's HTML for the specified repository. | 
| `Task<String>` | GetReadmeHtml(`Int64` repositoryId) | Gets the preferred README's HTML for the specified repository. | 
| `Task<RepositoryContentChangeSet>` | UpdateFile(`String` owner, `String` name, `String` path, `UpdateFileRequest` request) | Creates a commit that updates the contents of a file in a repository. | 
| `Task<RepositoryContentChangeSet>` | UpdateFile(`Int64` repositoryId, `String` path, `UpdateFileRequest` request) | Creates a commit that updates the contents of a file in a repository. | 


## `IRepositoryDeployKeysClient`

A client for GitHub's Repository Deploy Keys API.
```csharp
public interface Octokit.IRepositoryDeployKeysClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<DeployKey>` | Create(`String` owner, `String` name, `NewDeployKey` newDeployKey) | Creates a new deploy key for a repository. | 
| `Task<DeployKey>` | Create(`Int64` repositoryId, `NewDeployKey` newDeployKey) | Creates a new deploy key for a repository. | 
| `Task` | Delete(`String` owner, `String` name, `Int32` number) | Deletes a deploy key from a repository. | 
| `Task` | Delete(`Int64` repositoryId, `Int32` number) | Deletes a deploy key from a repository. | 
| `Task<DeployKey>` | Get(`String` owner, `String` name, `Int32` number) | Get a single deploy key by number for a repository. | 
| `Task<DeployKey>` | Get(`Int64` repositoryId, `Int32` number) | Get a single deploy key by number for a repository. | 
| `Task<IReadOnlyList<DeployKey>>` | GetAll(`String` owner, `String` name) | Get all deploy keys for a repository. | 
| `Task<IReadOnlyList<DeployKey>>` | GetAll(`Int64` repositoryId) | Get all deploy keys for a repository. | 
| `Task<IReadOnlyList<DeployKey>>` | GetAll(`String` owner, `String` name, `ApiOptions` options) | Get all deploy keys for a repository. | 
| `Task<IReadOnlyList<DeployKey>>` | GetAll(`Int64` repositoryId, `ApiOptions` options) | Get all deploy keys for a repository. | 


## `IRepositoryForksClient`

A client for GitHub's Repository Forks API.
```csharp
public interface Octokit.IRepositoryForksClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Repository>` | Create(`String` owner, `String` name, `NewRepositoryFork` fork) | Creates a fork for a repository. Specify organization in the fork parameter to create for an organization. | 
| `Task<Repository>` | Create(`Int64` repositoryId, `NewRepositoryFork` fork) | Creates a fork for a repository. Specify organization in the fork parameter to create for an organization. | 
| `Task<IReadOnlyList<Repository>>` | GetAll(`String` owner, `String` name) | Gets the list of forks defined for a repository | 
| `Task<IReadOnlyList<Repository>>` | GetAll(`Int64` repositoryId) | Gets the list of forks defined for a repository | 
| `Task<IReadOnlyList<Repository>>` | GetAll(`String` owner, `String` name, `ApiOptions` options) | Gets the list of forks defined for a repository | 
| `Task<IReadOnlyList<Repository>>` | GetAll(`Int64` repositoryId, `ApiOptions` options) | Gets the list of forks defined for a repository | 
| `Task<IReadOnlyList<Repository>>` | GetAll(`String` owner, `String` name, `RepositoryForksListRequest` request) | Gets the list of forks defined for a repository | 
| `Task<IReadOnlyList<Repository>>` | GetAll(`Int64` repositoryId, `RepositoryForksListRequest` request) | Gets the list of forks defined for a repository | 
| `Task<IReadOnlyList<Repository>>` | GetAll(`String` owner, `String` name, `RepositoryForksListRequest` request, `ApiOptions` options) | Gets the list of forks defined for a repository | 
| `Task<IReadOnlyList<Repository>>` | GetAll(`Int64` repositoryId, `RepositoryForksListRequest` request, `ApiOptions` options) | Gets the list of forks defined for a repository | 


## `IRepositoryHooksClient`

A client for GitHub's Repository Webhooks API.
```csharp
public interface Octokit.IRepositoryHooksClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<RepositoryHook>` | Create(`String` owner, `String` name, `NewRepositoryHook` hook) | Creates a hook for a repository | 
| `Task<RepositoryHook>` | Create(`Int64` repositoryId, `NewRepositoryHook` hook) | Creates a hook for a repository | 
| `Task` | Delete(`String` owner, `String` name, `Int32` hookId) | Deletes a hook for a repository | 
| `Task` | Delete(`Int64` repositoryId, `Int32` hookId) | Deletes a hook for a repository | 
| `Task<RepositoryHook>` | Edit(`String` owner, `String` name, `Int32` hookId, `EditRepositoryHook` hook) | Edits a hook for a repository | 
| `Task<RepositoryHook>` | Edit(`Int64` repositoryId, `Int32` hookId, `EditRepositoryHook` hook) | Edits a hook for a repository | 
| `Task<RepositoryHook>` | Get(`String` owner, `String` name, `Int32` hookId) | Gets a single hook by Id | 
| `Task<RepositoryHook>` | Get(`Int64` repositoryId, `Int32` hookId) | Gets a single hook by Id | 
| `Task<IReadOnlyList<RepositoryHook>>` | GetAll(`String` owner, `String` name) | Gets the list of hooks defined for a repository | 
| `Task<IReadOnlyList<RepositoryHook>>` | GetAll(`Int64` repositoryId) | Gets the list of hooks defined for a repository | 
| `Task<IReadOnlyList<RepositoryHook>>` | GetAll(`String` owner, `String` name, `ApiOptions` options) | Gets the list of hooks defined for a repository | 
| `Task<IReadOnlyList<RepositoryHook>>` | GetAll(`Int64` repositoryId, `ApiOptions` options) | Gets the list of hooks defined for a repository | 
| `Task` | Ping(`String` owner, `String` name, `Int32` hookId) | This will trigger a ping event to be sent to the hook. | 
| `Task` | Ping(`Int64` repositoryId, `Int32` hookId) | This will trigger a ping event to be sent to the hook. | 
| `Task` | Test(`String` owner, `String` name, `Int32` hookId) | Tests a hook for a repository | 
| `Task` | Test(`Int64` repositoryId, `Int32` hookId) | Tests a hook for a repository | 


## `IRepositoryInvitationsClient`

A client for GitHub's Invitations on a Repository.
```csharp
public interface Octokit.IRepositoryInvitationsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Boolean>` | Accept(`Int32` invitationId) | Accept a repository invitation. | 
| `Task<Boolean>` | Decline(`Int32` invitationId) | Decline a repository invitation. | 
| `Task<Boolean>` | Delete(`Int64` repositoryId, `Int32` invitationId) | Deletes a repository invitation. | 
| `Task<RepositoryInvitation>` | Edit(`Int64` repositoryId, `Int32` invitationId, `InvitationUpdate` permissions) | Updates a repository invitation. | 
| `Task<IReadOnlyList<RepositoryInvitation>>` | GetAllForCurrent() | Gets all invitations for the current user. | 
| `Task<IReadOnlyList<RepositoryInvitation>>` | GetAllForCurrent(`ApiOptions` options) | Gets all invitations for the current user. | 
| `Task<IReadOnlyList<RepositoryInvitation>>` | GetAllForRepository(`Int64` repositoryId) | Gets all the invitations on a repository. | 
| `Task<IReadOnlyList<RepositoryInvitation>>` | GetAllForRepository(`Int64` repositoryId, `ApiOptions` options) | Gets all the invitations on a repository. | 


## `IRepositoryPagesClient`

A client for GitHub's Repository Pages API.
```csharp
public interface Octokit.IRepositoryPagesClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Page>` | Get(`String` owner, `String` name) | Gets the page metadata for a given repository | 
| `Task<Page>` | Get(`Int64` repositoryId) | Gets the page metadata for a given repository | 
| `Task<IReadOnlyList<PagesBuild>>` | GetAll(`String` owner, `String` name) | Gets all build metadata for a given repository | 
| `Task<IReadOnlyList<PagesBuild>>` | GetAll(`Int64` repositoryId) | Gets all build metadata for a given repository | 
| `Task<IReadOnlyList<PagesBuild>>` | GetAll(`String` owner, `String` name, `ApiOptions` options) | Gets all build metadata for a given repository | 
| `Task<IReadOnlyList<PagesBuild>>` | GetAll(`Int64` repositoryId, `ApiOptions` options) | Gets all build metadata for a given repository | 
| `Task<PagesBuild>` | GetLatest(`String` owner, `String` name) | Gets the build metadata for the last build for a given repository | 
| `Task<PagesBuild>` | GetLatest(`Int64` repositoryId) | Gets the build metadata for the last build for a given repository | 
| `Task<PagesBuild>` | RequestPageBuild(`String` owner, `String` name) | Requests your site be built from the latest revision on the default branch for a given repository | 
| `Task<PagesBuild>` | RequestPageBuild(`Int64` repositoryId) | Requests your site be built from the latest revision on the default branch for a given repository | 


## `IRepositoryTrafficClient`

A client for GitHub's Repository Traffic API.
```csharp
public interface Octokit.IRepositoryTrafficClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<IReadOnlyList<RepositoryTrafficPath>>` | GetAllPaths(`String` owner, `String` name) | List the top 10 popular contents over the last 14 days | 
| `Task<IReadOnlyList<RepositoryTrafficPath>>` | GetAllPaths(`Int64` repositoryId) | List the top 10 popular contents over the last 14 days | 
| `Task<IReadOnlyList<RepositoryTrafficReferrer>>` | GetAllReferrers(`String` owner, `String` name) | List the top 10 referrers over the last 14 days | 
| `Task<IReadOnlyList<RepositoryTrafficReferrer>>` | GetAllReferrers(`Int64` repositoryId) | List the top 10 referrers over the last 14 days | 
| `Task<RepositoryTrafficCloneSummary>` | GetClones(`String` owner, `String` name, `RepositoryTrafficRequest` per) | Get the total number of clones and breakdown per day or week for the last 14 days | 
| `Task<RepositoryTrafficCloneSummary>` | GetClones(`Int64` repositoryId, `RepositoryTrafficRequest` per) | Get the total number of clones and breakdown per day or week for the last 14 days | 
| `Task<RepositoryTrafficViewSummary>` | GetViews(`String` owner, `String` name, `RepositoryTrafficRequest` per) | Get the total number of views and breakdown per day or week for the last 14 days | 
| `Task<RepositoryTrafficViewSummary>` | GetViews(`Int64` repositoryId, `RepositoryTrafficRequest` per) | Get the total number of views and breakdown per day or week for the last 14 days | 


## `IResponse`

Represents a generic HTTP response
```csharp
public interface Octokit.IResponse

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `ApiInfo` | ApiInfo | Information about the API response parsed from the response headers. | 
| `Object` | Body | Raw response body. Typically a string, but when requesting images, it will be a byte array. | 
| `String` | ContentType | The content type of the response. | 
| `IReadOnlyDictionary<String, String>` | Headers | Information about the API. | 
| `HttpStatusCode` | StatusCode | The response status code. | 


## `ISearchClient`

A client for GitHub's Search API.
```csharp
public interface Octokit.ISearchClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<SearchCodeResult>` | SearchCode(`SearchCodeRequest` search) | search code  http://developer.github.com/v3/search/#search-code | 
| `Task<SearchIssuesResult>` | SearchIssues(`SearchIssuesRequest` search) | search issues  http://developer.github.com/v3/search/#search-issues | 
| `Task<SearchLabelsResult>` | SearchLabels(`SearchLabelsRequest` search) | search labels  https://developer.github.com/v3/search/#search-labels | 
| `Task<SearchRepositoryResult>` | SearchRepo(`SearchRepositoriesRequest` search) | search repos  http://developer.github.com/v3/search/#search-repositories | 
| `Task<SearchUsersResult>` | SearchUsers(`SearchUsersRequest` search) | search users  http://developer.github.com/v3/search/#search-users | 


## `Issue`

```csharp
public class Octokit.Issue

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `User` | Assignee | The user this issue is assigned to. | 
| `IReadOnlyList<User>` | Assignees | The multiple users this issue is assigned to. | 
| `String` | Body | Details about the issue. | 
| `Nullable<DateTimeOffset>` | ClosedAt | The date the issue was closed if closed. | 
| `User` | ClosedBy | Details about the user who has closed this issue. | 
| `Int32` | Comments | The number of comments on the issue. | 
| `String` | CommentsUrl | The Comments URL of this issue. | 
| `DateTimeOffset` | CreatedAt | The date the issue was created. | 
| `String` | DebuggerDisplay |  | 
| `String` | EventsUrl | The Events URL of this issue. | 
| `String` | HtmlUrl | The URL for the HTML view of this issue. | 
| `Int32` | Id | The internal Id for this issue (not the issue number) | 
| `IReadOnlyList<Label>` | Labels | The set of labels applied to the issue | 
| `Boolean` | Locked | If the issue is locked or not. | 
| `Milestone` | Milestone | The milestone, if any, that this issue is assigned to. | 
| `String` | NodeId | GraphQL Node Id | 
| `Int32` | Number | The issue number. | 
| `PullRequest` | PullRequest |  | 
| `ReactionSummary` | Reactions | The reaction summary for this issue. | 
| `Repository` | Repository | The repository the issue comes from. | 
| `StringEnum<ItemState>` | State | Whether the issue is open or closed. | 
| `String` | Title | Title of the issue | 
| `Nullable<DateTimeOffset>` | UpdatedAt | The date the issue was last updated. | 
| `String` | Url | The URL for this issue. | 
| `User` | User | The user that created the issue. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IssueUpdate` | ToUpdate() |  | 


## `IssueComment`

```csharp
public class Octokit.IssueComment

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `StringEnum<AuthorAssociation>` | AuthorAssociation | The comment author association with repository. | 
| `String` | Body | Details about the issue comment. | 
| `DateTimeOffset` | CreatedAt | The date the issue comment was created. | 
| `String` | DebuggerDisplay |  | 
| `String` | HtmlUrl | The html URL for this issue comment. | 
| `Int32` | Id | The issue comment Id. | 
| `String` | NodeId | GraphQL Node Id | 
| `ReactionSummary` | Reactions | The reaction summary for this comment. | 
| `Nullable<DateTimeOffset>` | UpdatedAt | The date the issue comment was last updated. | 
| `String` | Url | The URL for this issue comment. | 
| `User` | User | The user that created the issue comment. | 


## `IssueCommentPayload`

```csharp
public class Octokit.IssueCommentPayload
    : ActivityPayload

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Action |  | 
| `IssueComment` | Comment |  | 
| `Issue` | Issue |  | 


## `IssueCommentReactionsClient`

A client for GitHub's Reactions API.
```csharp
public class Octokit.IssueCommentReactionsClient
    : ApiClient, IIssueCommentReactionsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Reaction>` | Create(`String` owner, `String` name, `Int32` number, `NewReaction` reaction) | Creates a reaction for a specified Issue Comment | 
| `Task<Reaction>` | Create(`Int64` repositoryId, `Int32` number, `NewReaction` reaction) | Creates a reaction for a specified Issue Comment | 
| `Task<IReadOnlyList<Reaction>>` | GetAll(`String` owner, `String` name, `Int32` number) | Get all reactions for a specified Issue Comment | 
| `Task<IReadOnlyList<Reaction>>` | GetAll(`String` owner, `String` name, `Int32` number, `ApiOptions` options) | Get all reactions for a specified Issue Comment | 
| `Task<IReadOnlyList<Reaction>>` | GetAll(`Int64` repositoryId, `Int32` number) | Get all reactions for a specified Issue Comment | 
| `Task<IReadOnlyList<Reaction>>` | GetAll(`Int64` repositoryId, `Int32` number, `ApiOptions` options) | Get all reactions for a specified Issue Comment | 


## `IssueCommentRequest`

Used to filter issue comments.
```csharp
public class Octokit.IssueCommentRequest
    : RequestParameters

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `SortDirection` | Direction | Can be either asc or desc. Default: asc. | 
| `Nullable<DateTimeOffset>` | Since | Only comments updated at or after this time are returned. This is a timestamp in ISO 8601 format: YYYY-MM-DDTHH:MM:SSZ. | 
| `IssueCommentSort` | Sort | Can be either created or updated. Default: created. | 


## `IssueCommentsClient`

A client for GitHub's Issue Comments API.
```csharp
public class Octokit.IssueCommentsClient
    : ApiClient, IIssueCommentsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<IssueComment>` | Create(`String` owner, `String` name, `Int32` number, `String` newComment) | Creates a new Issue Comment for a specified Issue. | 
| `Task<IssueComment>` | Create(`Int64` repositoryId, `Int32` number, `String` newComment) | Creates a new Issue Comment for a specified Issue. | 
| `Task` | Delete(`String` owner, `String` name, `Int32` id) | Deletes the specified Issue Comment | 
| `Task` | Delete(`Int64` repositoryId, `Int32` id) | Deletes the specified Issue Comment | 
| `Task<IssueComment>` | Get(`String` owner, `String` name, `Int32` id) | Gets a single Issue Comment by id. | 
| `Task<IssueComment>` | Get(`Int64` repositoryId, `Int32` id) | Gets a single Issue Comment by id. | 
| `Task<IReadOnlyList<IssueComment>>` | GetAllForIssue(`String` owner, `String` name, `Int32` number) | Gets Issue Comments for a specified Issue. | 
| `Task<IReadOnlyList<IssueComment>>` | GetAllForIssue(`Int64` repositoryId, `Int32` number) | Gets Issue Comments for a specified Issue. | 
| `Task<IReadOnlyList<IssueComment>>` | GetAllForIssue(`String` owner, `String` name, `Int32` number, `ApiOptions` options) | Gets Issue Comments for a specified Issue. | 
| `Task<IReadOnlyList<IssueComment>>` | GetAllForIssue(`Int64` repositoryId, `Int32` number, `ApiOptions` options) | Gets Issue Comments for a specified Issue. | 
| `Task<IReadOnlyList<IssueComment>>` | GetAllForIssue(`String` owner, `String` name, `Int32` number, `IssueCommentRequest` request) | Gets Issue Comments for a specified Issue. | 
| `Task<IReadOnlyList<IssueComment>>` | GetAllForIssue(`Int64` repositoryId, `Int32` number, `IssueCommentRequest` request) | Gets Issue Comments for a specified Issue. | 
| `Task<IReadOnlyList<IssueComment>>` | GetAllForIssue(`String` owner, `String` name, `Int32` number, `IssueCommentRequest` request, `ApiOptions` options) | Gets Issue Comments for a specified Issue. | 
| `Task<IReadOnlyList<IssueComment>>` | GetAllForIssue(`Int64` repositoryId, `Int32` number, `IssueCommentRequest` request, `ApiOptions` options) | Gets Issue Comments for a specified Issue. | 
| `Task<IReadOnlyList<IssueComment>>` | GetAllForRepository(`String` owner, `String` name) | Gets Issue Comments for a repository. | 
| `Task<IReadOnlyList<IssueComment>>` | GetAllForRepository(`Int64` repositoryId) | Gets Issue Comments for a repository. | 
| `Task<IReadOnlyList<IssueComment>>` | GetAllForRepository(`String` owner, `String` name, `ApiOptions` options) | Gets Issue Comments for a repository. | 
| `Task<IReadOnlyList<IssueComment>>` | GetAllForRepository(`Int64` repositoryId, `ApiOptions` options) | Gets Issue Comments for a repository. | 
| `Task<IReadOnlyList<IssueComment>>` | GetAllForRepository(`String` owner, `String` name, `IssueCommentRequest` request) | Gets Issue Comments for a repository. | 
| `Task<IReadOnlyList<IssueComment>>` | GetAllForRepository(`Int64` repositoryId, `IssueCommentRequest` request) | Gets Issue Comments for a repository. | 
| `Task<IReadOnlyList<IssueComment>>` | GetAllForRepository(`String` owner, `String` name, `IssueCommentRequest` request, `ApiOptions` options) | Gets Issue Comments for a repository. | 
| `Task<IReadOnlyList<IssueComment>>` | GetAllForRepository(`Int64` repositoryId, `IssueCommentRequest` request, `ApiOptions` options) | Gets Issue Comments for a repository. | 
| `Task<IssueComment>` | Update(`String` owner, `String` name, `Int32` id, `String` commentUpdate) | Updates a specified Issue Comment. | 
| `Task<IssueComment>` | Update(`Int64` repositoryId, `Int32` id, `String` commentUpdate) | Updates a specified Issue Comment. | 


## `IssueCommentSort`

```csharp
public enum Octokit.IssueCommentSort
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Created | Sort by create date (default) | 
| `1` | Updated | Sort by the date of the last update | 


## `IssueEvent`

```csharp
public class Octokit.IssueEvent

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `User` | Actor | Always the User that generated the event. | 
| `User` | Assignee | The user that was assigned, if the event was 'Assigned'. | 
| `String` | CommitId | The String SHA of a commit that referenced this Issue. | 
| `String` | CommitUrl | The commit URL of a commit that referenced this issue. | 
| `DateTimeOffset` | CreatedAt | Date the event occurred for the issue/pull request. | 
| `String` | DebuggerDisplay |  | 
| `StringEnum<EventInfoState>` | Event | Identifies the actual type of Event that occurred. | 
| `Int64` | Id | The id of the issue/pull request event. | 
| `Issue` | Issue | The issue associated to this event. | 
| `Label` | Label | The label that was assigned, if the event was 'Labeled' | 
| `String` | NodeId | GraphQL Node Id | 
| `IssueEventProjectCard` | ProjectCard | Information about the project card that triggered the event.  The project_card attribute is not returned if someone deletes the project board, or if you do not have permission to view it. | 
| `RenameInfo` | Rename | An object containing rename details  Only provided for renamed events | 
| `String` | Url | The URL for this issue/pull request event. | 


## `IssueEventPayload`

```csharp
public class Octokit.IssueEventPayload
    : ActivityPayload

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Action |  | 
| `Issue` | Issue |  | 


## `IssueEventProjectCard`

```csharp
public class Octokit.IssueEventProjectCard

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ColumnName | The name of the column that the card is listed in. | 
| `String` | DebuggerDisplay |  | 
| `Int64` | Id | The identification number of the project card. | 
| `String` | PreviousColumnName | The name of the column that the card was listed in prior to column_name  Only returned for moved_columns_in_project events. | 
| `Int64` | ProjectId | The identification number of the project. | 
| `String` | ProjectUrl | The API URL of the project. | 
| `String` | Url | The API URL of the project card, if the card still exists.  Not included for removed_from_project events. | 


## `IssueFilter`

The range of filters available for issues.
```csharp
public enum Octokit.IssueFilter
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Assigned | Issues assigned to the authenticated user. (Default) | 
| `1` | Created | Issues created by the authenticated user. | 
| `2` | Mentioned | Issues mentioning the authenticated user. | 
| `3` | Subscribed | Issues the authenticated user is subscribed to for updates. | 
| `4` | All | All issues the authenticated user can see, regardless of participation or creation. | 


## `IssueInQualifier`

```csharp
public enum Octokit.IssueInQualifier
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Title |  | 
| `1` | Body |  | 
| `2` | Comment |  | 


## `IssueIsQualifier`

```csharp
public enum Octokit.IssueIsQualifier
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Open |  | 
| `1` | Closed |  | 
| `2` | Merged |  | 
| `3` | Unmerged |  | 
| `4` | PullRequest |  | 
| `5` | Issue |  | 
| `6` | Private |  | 
| `7` | Public |  | 


## `IssueNoMetadataQualifier`

```csharp
public enum Octokit.IssueNoMetadataQualifier
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Label |  | 
| `1` | Milestone |  | 
| `2` | Assignee |  | 
| `3` | Project |  | 


## `IssueReactionsClient`

A client for GitHub's Reactions API.
```csharp
public class Octokit.IssueReactionsClient
    : ApiClient, IIssueReactionsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Reaction>` | Create(`String` owner, `String` name, `Int32` number, `NewReaction` reaction) | Creates a reaction for a specified Issue | 
| `Task<Reaction>` | Create(`Int64` repositoryId, `Int32` number, `NewReaction` reaction) | Creates a reaction for a specified Issue | 
| `Task<IReadOnlyList<Reaction>>` | GetAll(`String` owner, `String` name, `Int32` number) | Get all reactions for a specified Issue | 
| `Task<IReadOnlyList<Reaction>>` | GetAll(`String` owner, `String` name, `Int32` number, `ApiOptions` options) | Get all reactions for a specified Issue | 
| `Task<IReadOnlyList<Reaction>>` | GetAll(`Int64` repositoryId, `Int32` number) | Get all reactions for a specified Issue | 
| `Task<IReadOnlyList<Reaction>>` | GetAll(`Int64` repositoryId, `Int32` number, `ApiOptions` options) | Get all reactions for a specified Issue | 


## `IssueRequest`

Used to filter a request to list issues.
```csharp
public class Octokit.IssueRequest
    : RequestParameters

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `IssueFilter` | Filter | Gets or sets the [Octokit.IssueFilter](Octokit#issuefilter) which indicates which sorts of issues to return. | 
| `Collection<String>` | Labels | Gets the labels to filter by. Add labels to the collection to only request issues with those labels. | 
| `Nullable<DateTimeOffset>` | Since | Gets or sets the date for which only issues updated at or after this time are returned. | 
| `SortDirection` | SortDirection | Gets or sets the sort direction. | 
| `IssueSort` | SortProperty | Gets or sets the [Octokit.IssueSort](Octokit#issuesort) property to sort the returned issues by.  Combine this with [Octokit.IssueRequest.SortDirection](Octokit.IssueRequest#sortdirection) to specify sort direction. | 
| `ItemStateFilter` | State | Gets or sets the [Octokit.ItemStateFilter](Octokit#itemstatefilter) for the issues to return. | 


## `IssuesClient`

A client for GitHub's Issues API.
```csharp
public class Octokit.IssuesClient
    : ApiClient, IIssuesClient

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IAssigneesClient` | Assignee | Client for managing assignees. | 
| `IIssueCommentsClient` | Comment | Client for managing comments. | 
| `IIssuesEventsClient` | Events | Client for reading various event information associated with issues/pull requests.  This is useful both for display on issue/pull request information pages and also to  determine who should be notified of comments. | 
| `IIssuesLabelsClient` | Labels | Client for managing labels. | 
| `IMilestonesClient` | Milestone | Client for managing milestones. | 
| `IIssueTimelineClient` | Timeline | Client for reading the timeline of events for an issue | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Issue>` | Create(`String` owner, `String` name, `NewIssue` newIssue) | Creates an issue for the specified repository. Any user with pull access to a repository can create an  issue. | 
| `Task<Issue>` | Create(`Int64` repositoryId, `NewIssue` newIssue) | Creates an issue for the specified repository. Any user with pull access to a repository can create an  issue. | 
| `Task<Issue>` | Get(`String` owner, `String` name, `Int32` number) | Gets a single Issue by number. | 
| `Task<Issue>` | Get(`Int64` repositoryId, `Int32` number) | Gets a single Issue by number. | 
| `Task<IReadOnlyList<Issue>>` | GetAllForCurrent() | Gets all open issues assigned to the authenticated user across all the authenticated user’s visible  repositories including owned repositories, member repositories, and organization repositories. | 
| `Task<IReadOnlyList<Issue>>` | GetAllForCurrent(`ApiOptions` options) | Gets all open issues assigned to the authenticated user across all the authenticated user’s visible  repositories including owned repositories, member repositories, and organization repositories. | 
| `Task<IReadOnlyList<Issue>>` | GetAllForCurrent(`IssueRequest` request) | Gets all open issues assigned to the authenticated user across all the authenticated user’s visible  repositories including owned repositories, member repositories, and organization repositories. | 
| `Task<IReadOnlyList<Issue>>` | GetAllForCurrent(`IssueRequest` request, `ApiOptions` options) | Gets all open issues assigned to the authenticated user across all the authenticated user’s visible  repositories including owned repositories, member repositories, and organization repositories. | 
| `Task<IReadOnlyList<Issue>>` | GetAllForOrganization(`String` organization) | Gets all open issues assigned to the authenticated user for a given organization for the authenticated user. | 
| `Task<IReadOnlyList<Issue>>` | GetAllForOrganization(`String` organization, `ApiOptions` options) | Gets all open issues assigned to the authenticated user for a given organization for the authenticated user. | 
| `Task<IReadOnlyList<Issue>>` | GetAllForOrganization(`String` organization, `IssueRequest` request) | Gets all open issues assigned to the authenticated user for a given organization for the authenticated user. | 
| `Task<IReadOnlyList<Issue>>` | GetAllForOrganization(`String` organization, `IssueRequest` request, `ApiOptions` options) | Gets all open issues assigned to the authenticated user for a given organization for the authenticated user. | 
| `Task<IReadOnlyList<Issue>>` | GetAllForOwnedAndMemberRepositories() | Gets all open issues assigned to the authenticated user across owned and member repositories for the  authenticated user. | 
| `Task<IReadOnlyList<Issue>>` | GetAllForOwnedAndMemberRepositories(`ApiOptions` options) | Gets all open issues assigned to the authenticated user across owned and member repositories for the  authenticated user. | 
| `Task<IReadOnlyList<Issue>>` | GetAllForOwnedAndMemberRepositories(`IssueRequest` request) | Gets all open issues assigned to the authenticated user across owned and member repositories for the  authenticated user. | 
| `Task<IReadOnlyList<Issue>>` | GetAllForOwnedAndMemberRepositories(`IssueRequest` request, `ApiOptions` options) | Gets all open issues assigned to the authenticated user across owned and member repositories for the  authenticated user. | 
| `Task<IReadOnlyList<Issue>>` | GetAllForRepository(`String` owner, `String` name) | Gets all open issues assigned to the authenticated user for the repository. | 
| `Task<IReadOnlyList<Issue>>` | GetAllForRepository(`Int64` repositoryId) | Gets all open issues assigned to the authenticated user for the repository. | 
| `Task<IReadOnlyList<Issue>>` | GetAllForRepository(`String` owner, `String` name, `ApiOptions` options) | Gets all open issues assigned to the authenticated user for the repository. | 
| `Task<IReadOnlyList<Issue>>` | GetAllForRepository(`Int64` repositoryId, `ApiOptions` options) | Gets all open issues assigned to the authenticated user for the repository. | 
| `Task<IReadOnlyList<Issue>>` | GetAllForRepository(`String` owner, `String` name, `RepositoryIssueRequest` request) | Gets all open issues assigned to the authenticated user for the repository. | 
| `Task<IReadOnlyList<Issue>>` | GetAllForRepository(`Int64` repositoryId, `RepositoryIssueRequest` request) | Gets all open issues assigned to the authenticated user for the repository. | 
| `Task<IReadOnlyList<Issue>>` | GetAllForRepository(`String` owner, `String` name, `RepositoryIssueRequest` request, `ApiOptions` options) | Gets all open issues assigned to the authenticated user for the repository. | 
| `Task<IReadOnlyList<Issue>>` | GetAllForRepository(`Int64` repositoryId, `RepositoryIssueRequest` request, `ApiOptions` options) | Gets all open issues assigned to the authenticated user for the repository. | 
| `Task` | Lock(`String` owner, `String` name, `Int32` number) | Locks an issue for the specified repository. Issue owners and users with push access can lock an issue. | 
| `Task` | Lock(`Int64` repositoryId, `Int32` number) | Locks an issue for the specified repository. Issue owners and users with push access can lock an issue. | 
| `Task` | Unlock(`String` owner, `String` name, `Int32` number) | Unlocks an issue for the specified repository. Issue owners and users with push access can unlock an issue. | 
| `Task` | Unlock(`Int64` repositoryId, `Int32` number) | Unlocks an issue for the specified repository. Issue owners and users with push access can unlock an issue. | 
| `Task<Issue>` | Update(`String` owner, `String` name, `Int32` number, `IssueUpdate` issueUpdate) | Updates an issue for the specified repository. Issue owners and users with push access can edit an issue. | 
| `Task<Issue>` | Update(`Int64` repositoryId, `Int32` number, `IssueUpdate` issueUpdate) | Updates an issue for the specified repository. Issue owners and users with push access can edit an issue. | 


## `IssueSearchSort`

```csharp
public enum Octokit.IssueSearchSort
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Comments | search by number of comments | 
| `1` | Created | search by created | 
| `2` | Updated | search by last updated | 
| `3` | Merged | search by last merged | 


## `IssuesEventsClient`

A client for GitHub's Issue Events API.
```csharp
public class Octokit.IssuesEventsClient
    : ApiClient, IIssuesEventsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<IssueEvent>` | Get(`String` owner, `String` name, `Int64` eventId) | Gets a single event | 
| `Task<IssueEvent>` | Get(`Int64` repositoryId, `Int64` eventId) | Gets a single event | 
| `Task<IReadOnlyList<IssueEvent>>` | GetAllForIssue(`String` owner, `String` name, `Int32` number) | Gets all events for the issue. | 
| `Task<IReadOnlyList<IssueEvent>>` | GetAllForIssue(`Int64` repositoryId, `Int32` number) | Gets all events for the issue. | 
| `Task<IReadOnlyList<IssueEvent>>` | GetAllForIssue(`String` owner, `String` name, `Int32` number, `ApiOptions` options) | Gets all events for the issue. | 
| `Task<IReadOnlyList<IssueEvent>>` | GetAllForIssue(`Int64` repositoryId, `Int32` number, `ApiOptions` options) | Gets all events for the issue. | 
| `Task<IReadOnlyList<IssueEvent>>` | GetAllForRepository(`String` owner, `String` name) | Gets all events for the repository. | 
| `Task<IReadOnlyList<IssueEvent>>` | GetAllForRepository(`Int64` repositoryId) | Gets all events for the repository. | 
| `Task<IReadOnlyList<IssueEvent>>` | GetAllForRepository(`String` owner, `String` name, `ApiOptions` options) | Gets all events for the repository. | 
| `Task<IReadOnlyList<IssueEvent>>` | GetAllForRepository(`Int64` repositoryId, `ApiOptions` options) | Gets all events for the repository. | 


## `IssuesLabelsClient`

A client for GitHub's Issue Labels API.
```csharp
public class Octokit.IssuesLabelsClient
    : ApiClient, IIssuesLabelsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<IReadOnlyList<Label>>` | AddToIssue(`String` owner, `String` name, `Int32` number, `String[]` labels) | Adds a label to an issue | 
| `Task<IReadOnlyList<Label>>` | AddToIssue(`Int64` repositoryId, `Int32` number, `String[]` labels) | Adds a label to an issue | 
| `Task<Label>` | Create(`String` owner, `String` name, `NewLabel` newLabel) | Creates a label. | 
| `Task<Label>` | Create(`Int64` repositoryId, `NewLabel` newLabel) | Creates a label. | 
| `Task` | Delete(`String` owner, `String` name, `String` labelName) | Deletes a label. | 
| `Task` | Delete(`Int64` repositoryId, `String` labelName) | Deletes a label. | 
| `Task<Label>` | Get(`String` owner, `String` name, `String` labelName) | Gets a single Label by name. | 
| `Task<Label>` | Get(`Int64` repositoryId, `String` labelName) | Gets a single Label by name. | 
| `Task<IReadOnlyList<Label>>` | GetAllForIssue(`String` owner, `String` name, `Int32` number) | Gets all  labels for the issue. | 
| `Task<IReadOnlyList<Label>>` | GetAllForIssue(`Int64` repositoryId, `Int32` number) | Gets all  labels for the issue. | 
| `Task<IReadOnlyList<Label>>` | GetAllForIssue(`String` owner, `String` name, `Int32` number, `ApiOptions` options) | Gets all  labels for the issue. | 
| `Task<IReadOnlyList<Label>>` | GetAllForIssue(`Int64` repositoryId, `Int32` number, `ApiOptions` options) | Gets all  labels for the issue. | 
| `Task<IReadOnlyList<Label>>` | GetAllForMilestone(`String` owner, `String` name, `Int32` number) | Gets labels for every issue in a milestone | 
| `Task<IReadOnlyList<Label>>` | GetAllForMilestone(`Int64` repositoryId, `Int32` number) | Gets labels for every issue in a milestone | 
| `Task<IReadOnlyList<Label>>` | GetAllForMilestone(`String` owner, `String` name, `Int32` number, `ApiOptions` options) | Gets labels for every issue in a milestone | 
| `Task<IReadOnlyList<Label>>` | GetAllForMilestone(`Int64` repositoryId, `Int32` number, `ApiOptions` options) | Gets labels for every issue in a milestone | 
| `Task<IReadOnlyList<Label>>` | GetAllForRepository(`String` owner, `String` name) | Gets all  labels for the repository. | 
| `Task<IReadOnlyList<Label>>` | GetAllForRepository(`Int64` repositoryId) | Gets all  labels for the repository. | 
| `Task<IReadOnlyList<Label>>` | GetAllForRepository(`String` owner, `String` name, `ApiOptions` options) | Gets all  labels for the repository. | 
| `Task<IReadOnlyList<Label>>` | GetAllForRepository(`Int64` repositoryId, `ApiOptions` options) | Gets all  labels for the repository. | 
| `Task` | RemoveAllFromIssue(`String` owner, `String` name, `Int32` number) | Removes all labels from an issue | 
| `Task` | RemoveAllFromIssue(`Int64` repositoryId, `Int32` number) | Removes all labels from an issue | 
| `Task<IReadOnlyList<Label>>` | RemoveFromIssue(`String` owner, `String` name, `Int32` number, `String` labelName) | Removes a label from an issue | 
| `Task<IReadOnlyList<Label>>` | RemoveFromIssue(`Int64` repositoryId, `Int32` number, `String` labelName) | Removes a label from an issue | 
| `Task<IReadOnlyList<Label>>` | ReplaceAllForIssue(`String` owner, `String` name, `Int32` number, `String[]` labels) | Replaces all labels on the specified issues with the provided labels | 
| `Task<IReadOnlyList<Label>>` | ReplaceAllForIssue(`Int64` repositoryId, `Int32` number, `String[]` labels) | Replaces all labels on the specified issues with the provided labels | 
| `Task<Label>` | Update(`String` owner, `String` name, `String` labelName, `LabelUpdate` labelUpdate) | Updates a label. | 
| `Task<Label>` | Update(`Int64` repositoryId, `String` labelName, `LabelUpdate` labelUpdate) | Updates a label. | 


## `IssueSort`

The available properties to sort issues by.
```csharp
public enum Octokit.IssueSort
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Created | Sort by create date (default) | 
| `1` | Updated | Sort by the date of the last update | 
| `2` | Comments | Sort by the number of comments | 


## `IssueTimelineClient`

A client for GitHub's Issue Timeline API.
```csharp
public class Octokit.IssueTimelineClient
    : ApiClient, IIssueTimelineClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<IReadOnlyList<TimelineEventInfo>>` | GetAllForIssue(`String` owner, `String` repo, `Int32` number) | Gets all the various events that have occurred around an issue or pull request. | 
| `Task<IReadOnlyList<TimelineEventInfo>>` | GetAllForIssue(`String` owner, `String` repo, `Int32` number, `ApiOptions` options) | Gets all the various events that have occurred around an issue or pull request. | 
| `Task<IReadOnlyList<TimelineEventInfo>>` | GetAllForIssue(`Int64` repositoryId, `Int32` number) | Gets all the various events that have occurred around an issue or pull request. | 
| `Task<IReadOnlyList<TimelineEventInfo>>` | GetAllForIssue(`Int64` repositoryId, `Int32` number, `ApiOptions` options) | Gets all the various events that have occurred around an issue or pull request. | 


## `IssueTypeQualifier`

```csharp
public enum Octokit.IssueTypeQualifier
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | PullRequest |  | 
| `1` | Issue |  | 


## `IssueUpdate`

Specifies the values used to update an issue.
```csharp
public class Octokit.IssueUpdate

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `ICollection<String>` | Assignees | List of logins for the multiple users that this issue should be assigned to | 
| `String` | Body | Details about the issue. | 
| `String` | DebuggerDisplay |  | 
| `ICollection<String>` | Labels | Labels to associate with this issue. | 
| `Nullable<Int32>` | Milestone | Milestone to associate this issue with. | 
| `Nullable<ItemState>` | State | Whether the issue is open or closed. | 
| `String` | Title | Title of the issue (required) | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | AddAssignee(`String` name) | Adds the specified assignees to the issue. | 
| `void` | AddLabel(`String` name) | Adds the specified label to the issue. | 
| `void` | ClearAssignees() | Clears all the assignees. | 
| `void` | ClearLabels() | Clears all the labels. | 
| `void` | RemoveAssignee(`String` name) | Removes the specified assignee from the issue | 
| `void` | RemoveLabel(`String` name) | Removes the specified label from the issue | 


## `IStarredClient`

A client for GitHub's Activity Starring API.
```csharp
public interface Octokit.IStarredClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Boolean>` | CheckStarred(`String` owner, `String` name) | Check if a repository is starred by the current authenticated user. | 
| `Task<IReadOnlyList<Repository>>` | GetAllForCurrent() | Retrieves all of the starred [Octokit.Repository](Octokit#repository)(ies) for the current user. | 
| `Task<IReadOnlyList<Repository>>` | GetAllForCurrent(`ApiOptions` options) | Retrieves all of the starred [Octokit.Repository](Octokit#repository)(ies) for the current user. | 
| `Task<IReadOnlyList<Repository>>` | GetAllForCurrent(`StarredRequest` request) | Retrieves all of the starred [Octokit.Repository](Octokit#repository)(ies) for the current user. | 
| `Task<IReadOnlyList<Repository>>` | GetAllForCurrent(`StarredRequest` request, `ApiOptions` options) | Retrieves all of the starred [Octokit.Repository](Octokit#repository)(ies) for the current user. | 
| `Task<IReadOnlyList<RepositoryStar>>` | GetAllForCurrentWithTimestamps() | Retrieves all of the starred [Octokit.Repository](Octokit#repository)(ies) for the current user with star creation timestamps. | 
| `Task<IReadOnlyList<RepositoryStar>>` | GetAllForCurrentWithTimestamps(`ApiOptions` options) | Retrieves all of the starred [Octokit.Repository](Octokit#repository)(ies) for the current user with star creation timestamps. | 
| `Task<IReadOnlyList<RepositoryStar>>` | GetAllForCurrentWithTimestamps(`StarredRequest` request) | Retrieves all of the starred [Octokit.Repository](Octokit#repository)(ies) for the current user with star creation timestamps. | 
| `Task<IReadOnlyList<RepositoryStar>>` | GetAllForCurrentWithTimestamps(`StarredRequest` request, `ApiOptions` options) | Retrieves all of the starred [Octokit.Repository](Octokit#repository)(ies) for the current user with star creation timestamps. | 
| `Task<IReadOnlyList<Repository>>` | GetAllForUser(`String` user) | Retrieves all of the [Octokit.Repository](Octokit#repository)(ies) starred by the specified user. | 
| `Task<IReadOnlyList<Repository>>` | GetAllForUser(`String` user, `ApiOptions` options) | Retrieves all of the [Octokit.Repository](Octokit#repository)(ies) starred by the specified user. | 
| `Task<IReadOnlyList<Repository>>` | GetAllForUser(`String` user, `StarredRequest` request) | Retrieves all of the [Octokit.Repository](Octokit#repository)(ies) starred by the specified user. | 
| `Task<IReadOnlyList<Repository>>` | GetAllForUser(`String` user, `StarredRequest` request, `ApiOptions` options) | Retrieves all of the [Octokit.Repository](Octokit#repository)(ies) starred by the specified user. | 
| `Task<IReadOnlyList<RepositoryStar>>` | GetAllForUserWithTimestamps(`String` user) | Retrieves all of the [Octokit.Repository](Octokit#repository)(ies) starred by the specified user with star creation timestamps. | 
| `Task<IReadOnlyList<RepositoryStar>>` | GetAllForUserWithTimestamps(`String` user, `ApiOptions` options) | Retrieves all of the [Octokit.Repository](Octokit#repository)(ies) starred by the specified user with star creation timestamps. | 
| `Task<IReadOnlyList<RepositoryStar>>` | GetAllForUserWithTimestamps(`String` user, `StarredRequest` request) | Retrieves all of the [Octokit.Repository](Octokit#repository)(ies) starred by the specified user with star creation timestamps. | 
| `Task<IReadOnlyList<RepositoryStar>>` | GetAllForUserWithTimestamps(`String` user, `StarredRequest` request, `ApiOptions` options) | Retrieves all of the [Octokit.Repository](Octokit#repository)(ies) starred by the specified user with star creation timestamps. | 
| `Task<IReadOnlyList<User>>` | GetAllStargazers(`String` owner, `String` name) | Retrieves all of the stargazers for the passed repository. | 
| `Task<IReadOnlyList<User>>` | GetAllStargazers(`Int64` repositoryId) | Retrieves all of the stargazers for the passed repository. | 
| `Task<IReadOnlyList<User>>` | GetAllStargazers(`String` owner, `String` name, `ApiOptions` options) | Retrieves all of the stargazers for the passed repository. | 
| `Task<IReadOnlyList<User>>` | GetAllStargazers(`Int64` repositoryId, `ApiOptions` options) | Retrieves all of the stargazers for the passed repository. | 
| `Task<IReadOnlyList<UserStar>>` | GetAllStargazersWithTimestamps(`String` owner, `String` name) | Retrieves all of the stargazers for the passed repository with star creation timestamps. | 
| `Task<IReadOnlyList<UserStar>>` | GetAllStargazersWithTimestamps(`Int64` repositoryId) | Retrieves all of the stargazers for the passed repository with star creation timestamps. | 
| `Task<IReadOnlyList<UserStar>>` | GetAllStargazersWithTimestamps(`String` owner, `String` name, `ApiOptions` options) | Retrieves all of the stargazers for the passed repository with star creation timestamps. | 
| `Task<IReadOnlyList<UserStar>>` | GetAllStargazersWithTimestamps(`Int64` repositoryId, `ApiOptions` options) | Retrieves all of the stargazers for the passed repository with star creation timestamps. | 
| `Task<Boolean>` | RemoveStarFromRepo(`String` owner, `String` name) | Unstars a repository for the authenticated user. | 
| `Task<Boolean>` | StarRepo(`String` owner, `String` name) | Stars a repository for the authenticated user. | 


## `IStatisticsClient`

A client for GitHub's Repository Statistics API.  Note that the GitHub API uses caching on these endpoints,  see <a href="https://developer.github.com/v3/repos/statistics/#a-word-about-caching">a word about caching</a> for more details.
```csharp
public interface Octokit.IStatisticsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<CodeFrequency>` | GetCodeFrequency(`String` owner, `String` name) | Returns a weekly aggregate of the number of additions and deletions pushed to a repository. | 
| `Task<CodeFrequency>` | GetCodeFrequency(`Int64` repositoryId) | Returns a weekly aggregate of the number of additions and deletions pushed to a repository. | 
| `Task<CodeFrequency>` | GetCodeFrequency(`String` owner, `String` name, `CancellationToken` cancellationToken) | Returns a weekly aggregate of the number of additions and deletions pushed to a repository. | 
| `Task<CodeFrequency>` | GetCodeFrequency(`Int64` repositoryId, `CancellationToken` cancellationToken) | Returns a weekly aggregate of the number of additions and deletions pushed to a repository. | 
| `Task<CommitActivity>` | GetCommitActivity(`String` owner, `String` name) | Returns the last year of commit activity grouped by week. | 
| `Task<CommitActivity>` | GetCommitActivity(`Int64` repositoryId) | Returns the last year of commit activity grouped by week. | 
| `Task<CommitActivity>` | GetCommitActivity(`String` owner, `String` name, `CancellationToken` cancellationToken) | Returns the last year of commit activity grouped by week. | 
| `Task<CommitActivity>` | GetCommitActivity(`Int64` repositoryId, `CancellationToken` cancellationToken) | Returns the last year of commit activity grouped by week. | 
| `Task<IReadOnlyList<Contributor>>` | GetContributors(`String` owner, `String` name) | Returns a list of [Octokit.Contributor](Octokit#contributor) for the given repository | 
| `Task<IReadOnlyList<Contributor>>` | GetContributors(`Int64` repositoryId) | Returns a list of [Octokit.Contributor](Octokit#contributor) for the given repository | 
| `Task<IReadOnlyList<Contributor>>` | GetContributors(`String` owner, `String` name, `CancellationToken` cancellationToken) | Returns a list of [Octokit.Contributor](Octokit#contributor) for the given repository | 
| `Task<IReadOnlyList<Contributor>>` | GetContributors(`Int64` repositoryId, `CancellationToken` cancellationToken) | Returns a list of [Octokit.Contributor](Octokit#contributor) for the given repository | 
| `Task<Participation>` | GetParticipation(`String` owner, `String` name) | Returns the total commit counts for the owner and total commit counts in total. | 
| `Task<Participation>` | GetParticipation(`Int64` repositoryId) | Returns the total commit counts for the owner and total commit counts in total. | 
| `Task<Participation>` | GetParticipation(`String` owner, `String` name, `CancellationToken` cancellationToken) | Returns the total commit counts for the owner and total commit counts in total. | 
| `Task<Participation>` | GetParticipation(`Int64` repositoryId, `CancellationToken` cancellationToken) | Returns the total commit counts for the owner and total commit counts in total. | 
| `Task<PunchCard>` | GetPunchCard(`String` owner, `String` name) | Returns a list of the number of commits per hour in each day | 
| `Task<PunchCard>` | GetPunchCard(`Int64` repositoryId) | Returns a list of the number of commits per hour in each day | 
| `Task<PunchCard>` | GetPunchCard(`String` owner, `String` name, `CancellationToken` cancellationToken) | Returns a list of the number of commits per hour in each day | 
| `Task<PunchCard>` | GetPunchCard(`Int64` repositoryId, `CancellationToken` cancellationToken) | Returns a list of the number of commits per hour in each day | 


## `ITagsClient`

A client for GitHub's Git Tags API.
```csharp
public interface Octokit.ITagsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<GitTag>` | Create(`String` owner, `String` name, `NewTag` tag) | Create a tag for a given repository | 
| `Task<GitTag>` | Create(`Int64` repositoryId, `NewTag` tag) | Create a tag for a given repository | 
| `Task<GitTag>` | Get(`String` owner, `String` name, `String` reference) | Gets a tag for a given repository by sha reference | 
| `Task<GitTag>` | Get(`Int64` repositoryId, `String` reference) | Gets a tag for a given repository by sha reference | 


## `ITeamsClient`

A client for GitHub's Organization Teams API.
```csharp
public interface Octokit.ITeamsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<TeamMembershipDetails>` | AddOrEditMembership(`Int32` id, `String` login, `UpdateTeamMembership` request) | Adds a [Octokit.User](Octokit#user) to a [Octokit.Team](Octokit#team). | 
| `Task<Boolean>` | AddRepository(`Int32` id, `String` organization, `String` repoName) | Add a repository to the team | 
| `Task<Boolean>` | AddRepository(`Int32` id, `String` organization, `String` repoName, `RepositoryPermissionRequest` permission) | Add a repository to the team | 
| `Task<Team>` | Create(`String` org, `NewTeam` team) | Returns newly created [Octokit.Team](Octokit#team) for the current org. | 
| `Task` | Delete(`Int32` id) | Delte a team - must have owner permissions to this | 
| `Task<Team>` | Get(`Int32` id) | Gets a single [Octokit.Team](Octokit#team) by identifier. | 
| `Task<IReadOnlyList<Team>>` | GetAll(`String` org) | Returns all [Octokit.Team](Octokit#team)s for the current org. | 
| `Task<IReadOnlyList<Team>>` | GetAll(`String` org, `ApiOptions` options) | Returns all [Octokit.Team](Octokit#team)s for the current org. | 
| `Task<IReadOnlyList<Team>>` | GetAllChildTeams(`Int32` id) | Returns all child teams of the given team. | 
| `Task<IReadOnlyList<Team>>` | GetAllChildTeams(`Int32` id, `ApiOptions` options) | Returns all child teams of the given team. | 
| `Task<IReadOnlyList<Team>>` | GetAllForCurrent() | Returns all [Octokit.Team](Octokit#team)s for the current user. | 
| `Task<IReadOnlyList<Team>>` | GetAllForCurrent(`ApiOptions` options) | Returns all [Octokit.Team](Octokit#team)s for the current user. | 
| `Task<IReadOnlyList<User>>` | GetAllMembers(`Int32` id) | Returns all members of the given team. | 
| `Task<IReadOnlyList<User>>` | GetAllMembers(`Int32` id, `ApiOptions` options) | Returns all members of the given team. | 
| `Task<IReadOnlyList<User>>` | GetAllMembers(`Int32` id, `TeamMembersRequest` request) | Returns all members of the given team. | 
| `Task<IReadOnlyList<User>>` | GetAllMembers(`Int32` id, `TeamMembersRequest` request, `ApiOptions` options) | Returns all members of the given team. | 
| `Task<IReadOnlyList<OrganizationMembershipInvitation>>` | GetAllPendingInvitations(`Int32` id) | List all pending invitations for the given team. | 
| `Task<IReadOnlyList<OrganizationMembershipInvitation>>` | GetAllPendingInvitations(`Int32` id, `ApiOptions` options) | List all pending invitations for the given team. | 
| `Task<IReadOnlyList<Repository>>` | GetAllRepositories(`Int32` id) | Returns all team's repositories. | 
| `Task<IReadOnlyList<Repository>>` | GetAllRepositories(`Int32` id, `ApiOptions` options) | Returns all team's repositories. | 
| `Task<TeamMembershipDetails>` | GetMembershipDetails(`Int32` id, `String` login) | Gets whether the user with the given ``  is a member of the team with the given ``.  A [Octokit.NotFoundException](Octokit#notfoundexception) is thrown if the user is not a member. | 
| `Task<Boolean>` | IsRepositoryManagedByTeam(`Int32` id, `String` owner, `String` repo) | Gets whether or not the given repository is managed by the given team. | 
| `Task<Boolean>` | RemoveMembership(`Int32` id, `String` login) | Removes a [Octokit.User](Octokit#user) from a [Octokit.Team](Octokit#team). | 
| `Task<Boolean>` | RemoveRepository(`Int32` id, `String` organization, `String` repoName) | Remove a repository from the team | 
| `Task<Team>` | Update(`Int32` id, `UpdateTeam` team) | Returns updated [Octokit.Team](Octokit#team) for the current org. | 


## `ItemState`

Items that are open OR closed
```csharp
public enum Octokit.ItemState
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Open | Items that are open | 
| `1` | Closed | Items that are closed | 


## `ItemStateFilter`

Range of states for Issues, Milestones and PullRequest API.
```csharp
public enum Octokit.ItemStateFilter
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Open | Items that are open. | 
| `1` | Closed | Items that are closed. | 
| `2` | All | All the items. | 


## `ITreesClient`

A client for GitHub's Git Trees API.
```csharp
public interface Octokit.ITreesClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<TreeResponse>` | Create(`String` owner, `String` name, `NewTree` newTree) | Creates a new Tree in the specified repo | 
| `Task<TreeResponse>` | Create(`Int64` repositoryId, `NewTree` newTree) | Creates a new Tree in the specified repo | 
| `Task<TreeResponse>` | Get(`String` owner, `String` name, `String` reference) | Gets a Tree Response for a given SHA. | 
| `Task<TreeResponse>` | Get(`Int64` repositoryId, `String` reference) | Gets a Tree Response for a given SHA. | 
| `Task<TreeResponse>` | GetRecursive(`String` owner, `String` name, `String` reference) | Gets a Tree Response for a given SHA. | 
| `Task<TreeResponse>` | GetRecursive(`Int64` repositoryId, `String` reference) | Gets a Tree Response for a given SHA. | 


## `IUserAdministrationClient`

A client for GitHub's User Administration API (GitHub Enterprise)
```csharp
public interface Octokit.IUserAdministrationClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<User>` | Create(`NewUser` newUser) | Create a new user (must be Site Admin user). | 
| `Task<Authorization>` | CreateImpersonationToken(`String` login, `NewImpersonationToken` newImpersonationToken) | Create an impersonation OAuth token (must be Site Admin user). | 
| `Task` | Delete(`String` login) | Delete a user (must be Site Admin user). | 
| `Task` | DeleteImpersonationToken(`String` login) | Deletes an impersonation OAuth token (must be Site Admin user). | 
| `Task` | DeletePublicKey(`Int32` keyId) | Delete a public key (must be Site Admin user). | 
| `Task` | Demote(`String` login) | Demotes a site administrator to an ordinary user (must be Site Admin user). | 
| `Task<IReadOnlyList<PublicKey>>` | ListAllPublicKeys() | List all public keys (must be Site Admin user). | 
| `Task` | Promote(`String` login) | Promotes ordinary user to a site administrator (must be Site Admin user). | 
| `Task<UserRenameResponse>` | Rename(`String` login, `UserRename` userRename) | Rename an existing user (must be Site Admin user). | 
| `Task` | Suspend(`String` login) | Suspends a user (must be Site Admin user). | 
| `Task` | Unsuspend(`String` login) | Unsuspends a user (must be Site Admin user). | 


## `IUserEmailsClient`

A client for GitHub's User Emails API.
```csharp
public interface Octokit.IUserEmailsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<IReadOnlyList<EmailAddress>>` | Add(`String[]` emailAddresses) | Adds email addresses for the authenticated user. | 
| `Task` | Delete(`String[]` emailAddresses) | Deletes email addresses for the authenticated user. | 
| `Task<IReadOnlyList<EmailAddress>>` | GetAll() | Gets all email addresses for the authenticated user. | 
| `Task<IReadOnlyList<EmailAddress>>` | GetAll(`ApiOptions` options) | Gets all email addresses for the authenticated user. | 


## `IUserGpgKeysClient`

A client for GitHub's UserUser GPG Keys API.
```csharp
public interface Octokit.IUserGpgKeysClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<GpgKey>` | Create(`NewGpgKey` newGpgKey) | Creates a new [Octokit.GpgKey](Octokit#gpgkey) for the authenticated user. | 
| `Task` | Delete(`Int32` id) | Deletes the GPG key for the specified Id. | 
| `Task<GpgKey>` | Get(`Int32` id) | View extended details of the [Octokit.GpgKey](Octokit#gpgkey) for the specified id. | 
| `Task<IReadOnlyList<GpgKey>>` | GetAllForCurrent() | Gets all GPG keys for the authenticated user. | 
| `Task<IReadOnlyList<GpgKey>>` | GetAllForCurrent(`ApiOptions` options) | Gets all GPG keys for the authenticated user. | 


## `IUserKeysClient`

A client for GitHub's User Keys API.
```csharp
public interface Octokit.IUserKeysClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<PublicKey>` | Create(`NewPublicKey` newKey) | Create a public key [Octokit.NewPublicKey](Octokit#newpublickey). | 
| `Task` | Delete(`Int32` id) | Delete a public key. | 
| `Task<PublicKey>` | Get(`Int32` id) | Retrieves the [Octokit.PublicKey](Octokit#publickey) for the specified id. | 
| `Task<IReadOnlyList<PublicKey>>` | GetAll(`String` userName) | Gets all verified public keys for a user. | 
| `Task<IReadOnlyList<PublicKey>>` | GetAll(`String` userName, `ApiOptions` options) | Gets all verified public keys for a user. | 
| `Task<IReadOnlyList<PublicKey>>` | GetAllForCurrent() | Gets all public keys for the authenticated user. | 
| `Task<IReadOnlyList<PublicKey>>` | GetAllForCurrent(`ApiOptions` options) | Gets all public keys for the authenticated user. | 


## `IUsersClient`

A client for GitHub's Users API.
```csharp
public interface Octokit.IUsersClient

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IUserAdministrationClient` | Administration | A client for GitHub's User Administration API | 
| `IUserEmailsClient` | Email | A client for GitHub's User Emails API | 
| `IFollowersClient` | Followers | A client for GitHub's User Followers API | 
| `IUserKeysClient` | GitSshKey | A client for GitHub's User Keys API | 
| `IUserGpgKeysClient` | GpgKey |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<User>` | Current() | Returns a [Octokit.User](Octokit#user) for the current authenticated user. | 
| `Task<User>` | Get(`String` login) | Returns the user specified by the login. | 
| `Task<User>` | Update(`UserUpdate` user) | Update the specified [Octokit.UserUpdate](Octokit#userupdate). | 


## `IWatchedClient`

A client for GitHub's Watching API.
```csharp
public interface Octokit.IWatchedClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Boolean>` | CheckWatched(`String` owner, `String` name) | Check if a repository is watched by the current authenticated user. | 
| `Task<Boolean>` | CheckWatched(`Int64` repositoryId) | Check if a repository is watched by the current authenticated user. | 
| `Task<IReadOnlyList<Repository>>` | GetAllForCurrent() | Retrieves all of the watched [Octokit.Repository](Octokit#repository)(ies) for the current user. | 
| `Task<IReadOnlyList<Repository>>` | GetAllForCurrent(`ApiOptions` options) | Retrieves all of the watched [Octokit.Repository](Octokit#repository)(ies) for the current user. | 
| `Task<IReadOnlyList<Repository>>` | GetAllForUser(`String` user) | Retrieves all of the [Octokit.Repository](Octokit#repository)(ies) watched by the specified user. | 
| `Task<IReadOnlyList<Repository>>` | GetAllForUser(`String` user, `ApiOptions` options) | Retrieves all of the [Octokit.Repository](Octokit#repository)(ies) watched by the specified user. | 
| `Task<IReadOnlyList<User>>` | GetAllWatchers(`String` owner, `String` name) | Retrieves all of the watchers for the passed repository. | 
| `Task<IReadOnlyList<User>>` | GetAllWatchers(`Int64` repositoryId) | Retrieves all of the watchers for the passed repository. | 
| `Task<IReadOnlyList<User>>` | GetAllWatchers(`String` owner, `String` name, `ApiOptions` options) | Retrieves all of the watchers for the passed repository. | 
| `Task<IReadOnlyList<User>>` | GetAllWatchers(`Int64` repositoryId, `ApiOptions` options) | Retrieves all of the watchers for the passed repository. | 
| `Task<Boolean>` | UnwatchRepo(`String` owner, `String` name) | Unwatches a repository for the authenticated user. | 
| `Task<Boolean>` | UnwatchRepo(`Int64` repositoryId) | Unwatches a repository for the authenticated user. | 
| `Task<Subscription>` | WatchRepo(`String` owner, `String` name, `NewSubscription` newSubscription) | Watches a repository for the authenticated user. | 
| `Task<Subscription>` | WatchRepo(`Int64` repositoryId, `NewSubscription` newSubscription) | Watches a repository for the authenticated user. | 


## `Label`

```csharp
public class Octokit.Label

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Color | Color of the label | 
| `String` | DebuggerDisplay |  | 
| `Boolean` | Default | Is default label | 
| `String` | Description | Description of the label | 
| `Int64` | Id | Id of the label | 
| `String` | Name | Name of the label | 
| `String` | NodeId | GraphQL Node Id | 
| `String` | Url | Url of the label | 


## `LabelSearchSort`

```csharp
public enum Octokit.LabelSearchSort
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Created | search by created | 
| `1` | Updated | search by last updated | 


## `LabelUpdate`

Used to update an existing label.
```csharp
public class Octokit.LabelUpdate

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Color | Color of the label (required). | 
| `String` | DebuggerDisplay |  | 
| `String` | Description | A short description of the label (optional). | 
| `String` | Name | Name of the label (required). | 


## `Language`

Languages that can be searched on in GitHub  https://help.github.com/articles/searching-repositories#languages
```csharp
public enum Octokit.Language
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Abap |  | 
| `1` | ActionScript |  | 
| `2` | Ada |  | 
| `3` | Apex |  | 
| `4` | AppleScript |  | 
| `5` | Arc |  | 
| `6` | Arduino |  | 
| `7` | ApacheConf |  | 
| `8` | Asp |  | 
| `9` | Assembly |  | 
| `10` | Augeas |  | 
| `11` | AutoHotKey |  | 
| `12` | Awk |  | 
| `13` | Batchfile |  | 
| `14` | Befunge |  | 
| `15` | BlitzMax |  | 
| `16` | Boo |  | 
| `17` | Bro |  | 
| `18` | C |  | 
| `19` | C2hsHaskell |  | 
| `20` | Ceylon |  | 
| `21` | Chuck |  | 
| `22` | Clips |  | 
| `23` | Clojure |  | 
| `24` | Cobol |  | 
| `25` | Cmake |  | 
| `26` | CObjDump |  | 
| `27` | CoffeeScript |  | 
| `28` | ColdFusion |  | 
| `29` | CommonLisp |  | 
| `30` | Coq |  | 
| `31` | CPlusPlus |  | 
| `32` | CSharp |  | 
| `33` | Css |  | 
| `34` | CppObjDump |  | 
| `35` | Cucumber |  | 
| `36` | Cython |  | 
| `37` | D |  | 
| `38` | DObjDump |  | 
| `39` | DarcsPatch |  | 
| `40` | Dart |  | 
| `41` | Dcpu16Asm |  | 
| `42` | Dot |  | 
| `43` | Dylan |  | 
| `44` | Ec |  | 
| `45` | EcereProjects |  | 
| `46` | Ecl |  | 
| `47` | Edn |  | 
| `48` | Eiffel |  | 
| `49` | Elixir |  | 
| `50` | Elm |  | 
| `51` | EmacsLisp |  | 
| `52` | Erlang |  | 
| `53` | FSharp |  | 
| `54` | Factor |  | 
| `55` | Fancy |  | 
| `56` | Fantom |  | 
| `57` | Fish |  | 
| `58` | Forth |  | 
| `59` | Fortran |  | 
| `60` | Gas |  | 
| `61` | Genshi |  | 
| `62` | GentooBuild |  | 
| `63` | GentooEclass |  | 
| `64` | GettextCatalog |  | 
| `65` | Glsl |  | 
| `66` | Go |  | 
| `67` | Gosu |  | 
| `68` | Groff |  | 
| `69` | Groovy |  | 
| `70` | GroovyServerPages |  | 
| `71` | Haml |  | 
| `72` | HandleBars |  | 
| `73` | Haskell |  | 
| `74` | Haxe |  | 
| `75` | Http |  | 
| `76` | Ini |  | 
| `77` | Io |  | 
| `78` | Ioke |  | 
| `79` | IrcLog |  | 
| `80` | J |  | 
| `81` | Java |  | 
| `82` | JavaServerPages |  | 
| `83` | JavaScript |  | 
| `84` | Json |  | 
| `85` | Julia |  | 
| `86` | JupyterNotebook |  | 
| `87` | Kotlin |  | 
| `88` | Lasso |  | 
| `89` | Less |  | 
| `90` | Lfe |  | 
| `91` | LillyPond |  | 
| `92` | LiterateCoffeeScript |  | 
| `93` | LiterateHaskell |  | 
| `94` | LiveScript |  | 
| `95` | Llvm |  | 
| `96` | Logos |  | 
| `97` | Logtalk |  | 
| `98` | Lua |  | 
| `99` | M |  | 
| `100` | Makefile |  | 
| `101` | Mako |  | 
| `102` | Markdown |  | 
| `103` | Matlab |  | 
| `104` | Max |  | 
| `105` | MiniD |  | 
| `106` | Mirah |  | 
| `107` | Monkey |  | 
| `108` | Moocode |  | 
| `109` | Moonscript |  | 
| `110` | Mupad |  | 
| `111` | Myghty |  | 
| `112` | Nemerle |  | 
| `113` | Nginx |  | 
| `114` | Nimrod |  | 
| `115` | Nsis |  | 
| `116` | Nu |  | 
| `117` | NumPY |  | 
| `118` | ObjDump |  | 
| `119` | ObjectiveC |  | 
| `120` | ObjectiveJ |  | 
| `121` | OCaml |  | 
| `122` | Omgrofl |  | 
| `123` | Ooc |  | 
| `124` | Opa |  | 
| `125` | OpenCL |  | 
| `126` | OpenEdgeAbl |  | 
| `127` | Parrot |  | 
| `128` | ParrotAssembly |  | 
| `129` | ParrotInternalRepresentation |  | 
| `130` | Pascal |  | 
| `131` | Perl |  | 
| `132` | Php |  | 
| `133` | Pike |  | 
| `134` | PogoScript |  | 
| `135` | PowerShell |  | 
| `136` | Processing |  | 
| `137` | Prolog |  | 
| `138` | Puppet |  | 
| `139` | PureData |  | 
| `140` | Python |  | 
| `141` | PythonTraceback |  | 
| `142` | R |  | 
| `143` | Racket |  | 
| `144` | RagelInRubyHost |  | 
| `145` | RawTokenData |  | 
| `146` | Rebol |  | 
| `147` | Redcode |  | 
| `148` | ReStructuredText |  | 
| `149` | Rhtml |  | 
| `150` | Rouge |  | 
| `151` | Ruby |  | 
| `152` | Rust |  | 
| `153` | Scala |  | 
| `154` | Scheme |  | 
| `155` | Sage |  | 
| `156` | Sass |  | 
| `157` | Scilab |  | 
| `158` | Scss |  | 
| `159` | Self |  | 
| `160` | Shell |  | 
| `161` | Slash |  | 
| `162` | Smalltalk |  | 
| `163` | Smarty |  | 
| `164` | Squirrel |  | 
| `165` | StandardML |  | 
| `166` | SuperCollider |  | 
| `167` | Tcl |  | 
| `168` | Tcsh |  | 
| `169` | Tea |  | 
| `170` | TeX |  | 
| `171` | Textile |  | 
| `172` | Toml |  | 
| `173` | Turing |  | 
| `174` | Twig |  | 
| `175` | Txl |  | 
| `176` | TypeScript |  | 
| `177` | UnifiedParallelC |  | 
| `178` | Unknown |  | 
| `179` | Vala |  | 
| `180` | Verilog |  | 
| `181` | Vhdl |  | 
| `182` | VimL |  | 
| `183` | VisualBasic |  | 
| `184` | Volt |  | 
| `185` | Wisp |  | 
| `186` | Xc |  | 
| `187` | Xml |  | 
| `188` | XProc |  | 
| `189` | XQuery |  | 
| `190` | Xs |  | 
| `191` | Xslt |  | 
| `192` | Xtend |  | 
| `193` | Yaml |  | 


## `LdapSyncResponse`

```csharp
public class Octokit.LdapSyncResponse

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | Status |  | 


## `LegalRestrictionException`

Represents a HTTP 451 - Unavailable For Legal Reasons response returned from the API.  This will returned if GitHub has been asked to takedown the requested resource due to  a DMCA takedown.
```csharp
public class Octokit.LegalRestrictionException
    : ApiException, ISerializable, _Exception

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Message |  | 


## `License`

```csharp
public class Octokit.License
    : LicenseMetadata

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Body | The text of the license | 
| `String` | Category | A group or family that the license belongs to such as the GPL family of licenses. | 
| `String` | DebuggerDisplay |  | 
| `String` | Description | A description of the license. | 
| `IReadOnlyList<String>` | Forbidden | Set of codes for what is forbidden under the terms of the license. For example, "no-liability" | 
| `String` | HtmlUrl | Url to the license on https://choosealicense.com | 
| `String` | Implementation | Notes on how to properly apply the license. | 
| `IReadOnlyList<String>` | Permitted | Set of codes for what is permitted under the terms of the license. For example, "commercial-use" | 
| `IReadOnlyList<String>` | Required | Set of codes for what is required under the terms of the license. For example, "include-copyright" | 


## `LicenseInfo`

```csharp
public class Octokit.LicenseInfo

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | DaysUntilExpiration |  | 
| `String` | DebuggerDisplay |  | 
| `DateTimeOffset` | ExpireAt |  | 
| `String` | Kind |  | 
| `Int32` | Seats |  | 
| `Int32` | SeatsAvailable |  | 
| `Int32` | SeatsUsed |  | 


## `LicenseMetadata`

```csharp
public class Octokit.LicenseMetadata

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `Boolean` | Featured | Whether the license is one of the licenses featured on https://choosealicense.com | 
| `String` | Key | The | 
| `String` | Name | Friendly name of the license. | 
| `String` | NodeId | GraphQL Node Id | 
| `String` | SpdxId | SPDX license identifier. | 
| `String` | Url | URL to retrieve details about a license. | 


## `LoginAttemptsExceededException`

Represents a "Login Attempts Exceeded" response returned from the API.
```csharp
public class Octokit.LoginAttemptsExceededException
    : ForbiddenException, ISerializable, _Exception

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Message |  | 


## `MaintenanceModeActiveProcesses`

```csharp
public class Octokit.MaintenanceModeActiveProcesses

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | Name |  | 
| `Int32` | Number |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ToString() |  | 


## `MaintenanceModeResponse`

```csharp
public class Octokit.MaintenanceModeResponse

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IReadOnlyList<MaintenanceModeActiveProcesses>` | ActiveProcesses |  | 
| `String` | DebuggerDisplay |  | 
| `String` | ScheduledTime |  | 
| `StringEnum<MaintenanceModeStatus>` | Status |  | 


## `MaintenanceModeStatus`

```csharp
public enum Octokit.MaintenanceModeStatus
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Off |  | 
| `1` | On |  | 
| `2` | Scheduled |  | 


## `ManualRouteAttribute`

```csharp
public class Octokit.ManualRouteAttribute
    : Attribute, _Attribute

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Path |  | 
| `String` | Verb |  | 


## `MarkAsReadRequest`

Used to mark a notification as "read" which removes it from the default view on GitHub.com.
```csharp
public class Octokit.MarkAsReadRequest
    : RequestParameters

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `Nullable<DateTimeOffset>` | LastReadAt | Describes the last point that notifications were checked. Anything updated since this time will not be  updated. | 


## `MembershipRole`

```csharp
public enum Octokit.MembershipRole
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Admin |  | 
| `1` | Member |  | 


## `MembershipState`

States of a Team/Organization Membership
```csharp
public enum Octokit.MembershipState
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Pending | The membership is pending | 
| `1` | Active | The membership is active | 


## `Merge`

```csharp
public class Octokit.Merge
    : GitReference

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Author` | Author |  | 
| `Int32` | CommentCount |  | 
| `String` | CommentsUrl |  | 
| `Commit` | Commit |  | 
| `Author` | Committer |  | 
| `String` | HtmlUrl |  | 
| `IReadOnlyList<GitReference>` | Parents |  | 


## `MergeableState`

Provides extra information regarding the mergeability of a pull request
```csharp
public enum Octokit.MergeableState
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Dirty | Merge conflict. Merging is blocked. | 
| `1` | Unknown | Mergeability was not checked yet. Merging is blocked. | 
| `2` | Blocked | Failing/missing required status check.  Merging is blocked. | 
| `3` | Behind | Head branch is behind the base branch. Only if required status checks is enabled but loose policy is not. Merging is blocked. | 
| `4` | Unstable | Failing/pending commit status that is not part of the required status checks. Merging is still allowed. | 
| `5` | HasHooks | GitHub Enterprise only, if a repo has custom pre-receive hooks. Merging is allowed. | 
| `6` | Clean | No conflicts, everything good. Merging is allowed. | 


## `MergePullRequest`

Used to merge a pull request (Merge Button).
```csharp
public class Octokit.MergePullRequest

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | CommitMessage | The message that will be used for the merge commit (optional) | 
| `String` | CommitTitle | The Title for the automatic commit message (optional) | 
| `String` | DebuggerDisplay |  | 
| `Nullable<PullRequestMergeMethod>` | MergeMethod | Specify the Merge method to use (optional - default is Merge) | 
| `String` | Sha | The SHA that pull request head must match to allow merge (optional) | 


## `MergingClient`

A client for GitHub's Git Merging API.
```csharp
public class Octokit.MergingClient
    : ApiClient, IMergingClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Merge>` | Create(`String` owner, `String` name, `NewMerge` merge) | Create a merge for a given repository | 
| `Task<Merge>` | Create(`Int64` repositoryId, `NewMerge` merge) | Create a merge for a given repository | 


## `Meta`

Response from the /meta endpoint that provides information about GitHub.com or a GitHub Enterprise instance.
```csharp
public class Octokit.Meta

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `IReadOnlyList<String>` | Git | An Array of IP addresses in CIDR format specifying the Git servers for GitHub.com. | 
| `String` | GitHubServicesSha | The currently-deployed SHA of github-services. | 
| `IReadOnlyList<String>` | Hooks | An Array of IP addresses in CIDR format specifying the addresses that incoming service hooks will  originate from on GitHub.com. Subscribe to the API Changes blog or follow @GitHubAPI on Twitter to get  updated when this list changes. | 
| `IReadOnlyList<String>` | Importer | An Array of IP addresses specifying the addresses that source imports will originate from on GitHub.com. | 
| `IReadOnlyList<String>` | Pages | An Array of IP addresses in CIDR format specifying the A records for GitHub Pages. | 
| `Boolean` | VerifiablePasswordAuthentication | Whether authentication with username and password is supported. (GitHub Enterprise instances using CAS or  OAuth for authentication will return false. Features like Basic Authentication with a username and  password, sudo mode, and two-factor authentication are not supported on these servers.) | 


## `Migration`

Represents a migration.
```csharp
public class Octokit.Migration

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | CreatedAt | Time of migration creation. | 
| `String` | DebuggerDisplay |  | 
| `Boolean` | ExcludeAttachments | Whether attachments are excluded or not. | 
| `String` | Guid | Guid of migration. | 
| `Int32` | Id | Id of migration. | 
| `Boolean` | LockRepositories | Whether to lock repositories. | 
| `String` | NodeId | GraphQL Node Id | 
| `IReadOnlyList<Repository>` | Repositories | List of locked repositories. | 
| `StringEnum<MigrationState>` | State | The state of migration. Can be one of pending, exporting, exported and failed. | 
| `String` | UpdatedAt | Time of migration updation. | 
| `String` | Url | URL of migration. | 


## `MigrationClient`

A client for GitHub's Migration API. These APIs help you move projects to or from GitHub.
```csharp
public class Octokit.MigrationClient
    : ApiClient, IMigrationClient

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IMigrationsClient` | Migrations | The Enterprise Migrations API lets you move a repository from GitHub to GitHub Enterprise. | 


## `MigrationsClient`

A client for GitHub's Migrations API.
```csharp
public class Octokit.MigrationsClient
    : ApiClient, IMigrationsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task` | DeleteArchive(`String` org, `Int32` id) | Deletes a previous migration archive. | 
| `Task<Migration>` | Get(`String` org, `Int32` id) | Get the status of a migration | 
| `Task<IReadOnlyList<Migration>>` | GetAll(`String` org) | Gets the list of the most recent migrations of the organization. | 
| `Task<IReadOnlyList<Migration>>` | GetAll(`String` org, `ApiOptions` options) | Gets the list of the most recent migrations of the organization. | 
| `Task<Byte[]>` | GetArchive(`String` org, `Int32` id) | Get the migration archive. | 
| `Task<Migration>` | Start(`String` org, `StartMigrationRequest` migration) | Starts a new migration specified for the given organization. | 
| `Task` | UnlockRepository(`String` org, `Int32` id, `String` repo) | Unlocks a repository that was locked for migration. | 


## `Milestone`

```csharp
public class Octokit.Milestone

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Nullable<DateTimeOffset>` | ClosedAt | The date, if any, when this milestone was closed. | 
| `Int32` | ClosedIssues | The number of closed issues in this milestone. | 
| `DateTimeOffset` | CreatedAt | The date this milestone was created. | 
| `User` | Creator | The user that created this milestone. | 
| `String` | DebuggerDisplay |  | 
| `String` | Description | Optional description for the milestone. | 
| `Nullable<DateTimeOffset>` | DueOn | The date, if any, when this milestone is due. | 
| `String` | HtmlUrl | The Html page for this milestone. | 
| `Int64` | Id | The ID for this milestone. | 
| `String` | NodeId | GraphQL Node Id | 
| `Int32` | Number | The milestone number. | 
| `Int32` | OpenIssues | The number of open issues in this milestone. | 
| `StringEnum<ItemState>` | State | Whether the milestone is open or closed. | 
| `String` | Title | Title of the milestone. | 
| `Nullable<DateTimeOffset>` | UpdatedAt | The date, if any, when this milestone was updated. | 
| `String` | Url | The URL for this milestone. | 


## `MilestoneRequest`

Used to filter requests for lists of milestones
```csharp
public class Octokit.MilestoneRequest
    : RequestParameters

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `SortDirection` | SortDirection |  | 
| `MilestoneSort` | SortProperty |  | 
| `ItemStateFilter` | State | Which Milestones to get. The default is [Octokit.ItemStateFilter.Open](Octokit.ItemStateFilter#open). | 


## `MilestonesClient`

A client for GitHub's Issue Milestones API.
```csharp
public class Octokit.MilestonesClient
    : ApiClient, IMilestonesClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Milestone>` | Create(`String` owner, `String` name, `NewMilestone` newMilestone) | Creates a milestone for the specified repository. Any user with pull access to a repository can create an  Milestone. | 
| `Task<Milestone>` | Create(`Int64` repositoryId, `NewMilestone` newMilestone) | Creates a milestone for the specified repository. Any user with pull access to a repository can create an  Milestone. | 
| `Task` | Delete(`String` owner, `String` name, `Int32` number) | Deletes a milestone for the specified repository. Any user with pull access to a repository can create an  Milestone. | 
| `Task` | Delete(`Int64` repositoryId, `Int32` number) | Deletes a milestone for the specified repository. Any user with pull access to a repository can create an  Milestone. | 
| `Task<Milestone>` | Get(`String` owner, `String` name, `Int32` number) | Gets a single Milestone by number. | 
| `Task<Milestone>` | Get(`Int64` repositoryId, `Int32` number) | Gets a single Milestone by number. | 
| `Task<IReadOnlyList<Milestone>>` | GetAllForRepository(`String` owner, `String` name) | Gets all open milestones for the repository. | 
| `Task<IReadOnlyList<Milestone>>` | GetAllForRepository(`Int64` repositoryId) | Gets all open milestones for the repository. | 
| `Task<IReadOnlyList<Milestone>>` | GetAllForRepository(`String` owner, `String` name, `ApiOptions` options) | Gets all open milestones for the repository. | 
| `Task<IReadOnlyList<Milestone>>` | GetAllForRepository(`Int64` repositoryId, `ApiOptions` options) | Gets all open milestones for the repository. | 
| `Task<IReadOnlyList<Milestone>>` | GetAllForRepository(`String` owner, `String` name, `MilestoneRequest` request) | Gets all open milestones for the repository. | 
| `Task<IReadOnlyList<Milestone>>` | GetAllForRepository(`Int64` repositoryId, `MilestoneRequest` request) | Gets all open milestones for the repository. | 
| `Task<IReadOnlyList<Milestone>>` | GetAllForRepository(`String` owner, `String` name, `MilestoneRequest` request, `ApiOptions` options) | Gets all open milestones for the repository. | 
| `Task<IReadOnlyList<Milestone>>` | GetAllForRepository(`Int64` repositoryId, `MilestoneRequest` request, `ApiOptions` options) | Gets all open milestones for the repository. | 
| `Task<Milestone>` | Update(`String` owner, `String` name, `Int32` number, `MilestoneUpdate` milestoneUpdate) | Creates a milestone for the specified repository. Any user with pull access to a repository can create an  Milestone. | 
| `Task<Milestone>` | Update(`Int64` repositoryId, `Int32` number, `MilestoneUpdate` milestoneUpdate) | Creates a milestone for the specified repository. Any user with pull access to a repository can create an  Milestone. | 


## `MilestoneSort`

```csharp
public enum Octokit.MilestoneSort
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | DueDate |  | 
| `1` | Completeness |  | 


## `MilestoneUpdate`

Used to update a milestone
```csharp
public class Octokit.MilestoneUpdate

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | Description | Optional description for the milestone. | 
| `Nullable<DateTimeOffset>` | DueOn | An optional date when the milestone is due. | 
| `Nullable<ItemState>` | State | Whether the milestone is open or closed. The default is [Octokit.ItemState.Open](Octokit.ItemState#open). | 
| `String` | Title | Title of the milestone (required) | 


## `MiscellaneousClient`

A client for GitHub's miscellaneous APIs.
```csharp
public class Octokit.MiscellaneousClient
    : ApiClient, IMiscellaneousClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<IReadOnlyList<Emoji>>` | GetAllEmojis() | Gets all the emojis available to use on GitHub. | 
| `Task<IReadOnlyList<String>>` | GetAllGitIgnoreTemplates() | List all templates available to pass as an option when creating a repository. | 
| `Task<IReadOnlyList<LicenseMetadata>>` | GetAllLicenses() | Returns a list of the licenses shown in the license picker on GitHub.com. This is not a comprehensive  list of all possible OSS licenses. | 
| `Task<IReadOnlyList<LicenseMetadata>>` | GetAllLicenses(`ApiOptions` options) | Returns a list of the licenses shown in the license picker on GitHub.com. This is not a comprehensive  list of all possible OSS licenses. | 
| `Task<GitIgnoreTemplate>` | GetGitIgnoreTemplate(`String` templateName) | Retrieves the source for a single GitIgnore template | 
| `Task<License>` | GetLicense(`String` key) | Retrieves a license based on the license key such as "mit" | 
| `Task<Meta>` | GetMetadata() | Retrieves information about GitHub.com, the service or a GitHub Enterprise installation. | 
| `Task<MiscellaneousRateLimit>` | GetRateLimits() | Gets API Rate Limits (API service rather than header info). | 
| `Task<String>` | RenderArbitraryMarkdown(`NewArbitraryMarkdown` markdown) | Gets the rendered Markdown for an arbitrary markdown document. | 
| `Task<String>` | RenderRawMarkdown(`String` markdown) | Gets the rendered Markdown for the specified plain-text Markdown document. | 


## `MiscellaneousRateLimit`

```csharp
public class Octokit.MiscellaneousRateLimit

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `RateLimit` | Rate | Legacy rate limit - to be depreciated - https://developer.github.com/v3/rate_limit/#deprecation-notice | 
| `ResourceRateLimit` | Resources | Object of resources rate limits | 


## `NewArbitraryMarkdown`

Used to create an arbitrary markdown
```csharp
public class Octokit.NewArbitraryMarkdown

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Context | Gets the context of the markdown | 
| `String` | DebuggerDisplay |  | 
| `String` | Mode | Gets the mode of the text | 
| `String` | Text | Gets the markdown text | 


## `NewAuthorization`

Used to create a new authorization.
```csharp
public class Octokit.NewAuthorization

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | Fingerprint | Optional parameter that allows an OAuth application to create multiple authorizations for a single user | 
| `String` | Note | An optional note to remind you what the OAuth token is for. | 
| `String` | NoteUrl | An optional URL to remind you what app the OAuth token is for. | 
| `IEnumerable<String>` | Scopes | Replaces the authorization scopes with this list. | 


## `NewBlob`

Used to create a Blob.
```csharp
public class Octokit.NewBlob

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Content | The content of the blob. | 
| `String` | DebuggerDisplay |  | 
| `EncodingType` | Encoding | The encoding of the blob. | 


## `NewCheckRun`

```csharp
public class Octokit.NewCheckRun

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IReadOnlyList<NewCheckRunAction>` | Actions | Possible further actions the integrator can perform, which a user may trigger. Each action includes a label, identifier and description. A maximum of three actions are accepted | 
| `Nullable<DateTimeOffset>` | CompletedAt | Required if you provide conclusion. The time the check completed | 
| `Nullable<StringEnum<CheckConclusion>>` | Conclusion | Required if you provide completed_at or a status of completed. The final conclusion of the check. Can be one of success, failure, neutral, cancelled, timed_out, or action_required. When the conclusion is action_required, additional details should be provided on the site specified by details_url.  Note: Providing conclusion will automatically set the status parameter to completed | 
| `String` | DebuggerDisplay |  | 
| `String` | DetailsUrl | The URL of the integrator's site that has the full details of the check | 
| `String` | ExternalId | A reference for the run on the integrator's system | 
| `String` | HeadSha | Required. The SHA of the commit | 
| `String` | Name | Required. The name of the check. For example, "code-coverage" | 
| `NewCheckRunOutput` | Output | Check runs can accept a variety of data in the output object, including a title and summary and can optionally provide descriptive details about the run | 
| `Nullable<DateTimeOffset>` | StartedAt | The time that the check run began | 
| `Nullable<StringEnum<CheckStatus>>` | Status | The current status. Can be one of queued, in_progress, or completed. Default: queued | 


## `NewCheckRunAction`

```csharp
public class Octokit.NewCheckRunAction

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | Description | Required. A short explanation of what this action would do. The maximum size is 40 characters | 
| `String` | Identifier | Required. A reference for the action on the integrator's system. The maximum size is 20 characters | 
| `String` | Label | Required. The text to be displayed on a button in the web UI. The maximum size is 20 characters | 


## `NewCheckRunAnnotation`

```csharp
public class Octokit.NewCheckRunAnnotation

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Nullable<StringEnum<CheckAnnotationLevel>>` | AnnotationLevel | Required. The level of the annotation. Can be one of notice, warning, or failure | 
| `String` | DebuggerDisplay |  | 
| `Nullable<Int32>` | EndColumn | Required. The end line of the annotation | 
| `Int32` | EndLine | Required. The end line of the annotation | 
| `String` | Message | Required. A short description of the feedback for these lines of code. The maximum size is 64 KB | 
| `String` | Path | Required. The path of the file to add an annotation to. For example, assets/css/main.css | 
| `String` | RawDetails | Details about this annotation. The maximum size is 64 KB | 
| `Nullable<Int32>` | StartColumn | Required. The start line of the annotation | 
| `Int32` | StartLine | Required. The start line of the annotation | 
| `String` | Title | The title that represents the annotation. The maximum size is 255 characters | 


## `NewCheckRunImage`

```csharp
public class Octokit.NewCheckRunImage

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Alt | Required. The alternative text for the image | 
| `String` | Caption | A short image description | 
| `String` | DebuggerDisplay |  | 
| `String` | ImageUrl | Required. The full URL of the image | 


## `NewCheckRunOutput`

```csharp
public class Octokit.NewCheckRunOutput

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IReadOnlyList<NewCheckRunAnnotation>` | Annotations | Adds information from your analysis to specific lines of code. Annotations are visible in GitHub's pull request UI. For details about annotations in the UI, see "About status checks" | 
| `String` | DebuggerDisplay |  | 
| `IReadOnlyList<NewCheckRunImage>` | Images | Adds images to the output displayed in the GitHub pull request UI | 
| `String` | Summary | Required. The summary of the check run. This parameter supports Markdown | 
| `String` | Text | The details of the check run. This parameter supports Markdown | 
| `String` | Title | Required. The title of the check run | 


## `NewCheckSuite`

```csharp
public class Octokit.NewCheckSuite

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | HeadSha | Required. The sha of the head commit | 


## `NewCommit`

Used to create a commit.
```csharp
public class Octokit.NewCommit

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Committer` | Author | Gets or sets the author of the commit. If omitted, it will be filled in with the authenticated user’s  information and the current date. | 
| `Committer` | Committer | Gets or sets the person who applied the commit. If omitted, this will be filled in with the  [Octokit.NewCommit.Author](Octokit.NewCommit#author). | 
| `String` | DebuggerDisplay |  | 
| `String` | Message | Gets the commit message. | 
| `IEnumerable<String>` | Parents | Gets the SHAs of the commits that were the parents of this commit. If empty, the commit will be written as  a root commit. For a single parent, an array of one SHA should be provided; for a merge commit, an array of  more than one should be provided. | 
| `String` | Tree | Gets the tree associated with the commit. | 


## `NewCommitComment`

Describes a new commit comment to create via the [Octokit.IRepositoryCommentsClient.Create(System.String,System.String,System.String,Octokit.NewCommitComment)](Octokit.IRepositoryCommentsClient.Create(System.String,System.String,System.String,Octokit#newcommitcomment)) method.
```csharp
public class Octokit.NewCommitComment

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Body | The contents of the comment (required) | 
| `String` | DebuggerDisplay |  | 
| `String` | Path | Relative path of the file to comment on | 
| `Nullable<Int32>` | Position | Line index in the diff to comment on | 


## `NewCommitStatus`

Used to create a new commit status.
```csharp
public class Octokit.NewCommitStatus

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Context | A string label to differentiate this status from the status of other systems. | 
| `String` | DebuggerDisplay |  | 
| `String` | Description | Short description of the status. | 
| `CommitState` | State | The state of the commit. | 
| `String` | TargetUrl | URL associated with this status. GitHub.com displays this URL as a link to allow users to easily see the  ‘source’ of the Status. For example, if your Continuous Integration system is posting build status,  you would want to provide the deep link for the build output for this specific sha. | 


## `NewDeployKey`

Describes a new deployment key to create.
```csharp
public class Octokit.NewDeployKey

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | Key | Gets or sets the contents of the deployment key. | 
| `Boolean` | ReadOnly | Gets or sets a value indicating whether the key will only be able to read repository contents. Otherwise,  the key will be able to read and write. | 
| `String` | Title | Gets or sets a name for the deployment key. | 


## `NewDeployment`

Describes a new deployment status to create. Deployments are a request for a specific ref(branch,sha,tag) to  be deployed.
```csharp
public class Octokit.NewDeployment

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Nullable<Boolean>` | AutoMerge | Merges the default branch into the requested deployment branch if true;  Does nothing if false. (DEFAULT if not specified: True) | 
| `String` | DebuggerDisplay |  | 
| `String` | Description | A short description of the deployment. | 
| `String` | Environment | Optional name for the target deployment environment (e.g., production, staging, qa). Default: "production" | 
| `Dictionary<String, String>` | Payload | JSON payload with extra information about the deployment. | 
| `Nullable<Boolean>` | ProductionEnvironment | Indicates if the environment is one with which end users directly interact.  (DEFAULT if not specified: True when environment is "production" and False otherwise) | 
| `String` | Ref | The ref to deploy. This can be a branch, tag, or sha. (REQUIRED) | 
| `Collection<String>` | RequiredContexts | Optional array of status contexts verified against commit status checks. If this property is null then  all unique contexts will be verified before a deployment is created. To bypass checking entirely, set this  to an empty collection. Defaults to all unique contexts (aka null). | 
| `DeployTask` | Task | Gets or sets the optional task used to specify a task to execute, e.g. deploy or deploy:migrations.  Default: deploy | 
| `Nullable<Boolean>` | TransientEnvironment | Indicates if the environment is specific to a deployment and will no longer exist at some point in the future.  (DEFAULT if not specified: False) | 


## `NewDeploymentStatus`

Describes a new deployment status to create.
```csharp
public class Octokit.NewDeploymentStatus

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Nullable<Boolean>` | AutoInactive | Indicates if a new inactive status should be added to all non-transient,  non-production environment deployments with the same repository and environment  name as the created status's deployment.  (DEFAULT if not specified: True) | 
| `String` | DebuggerDisplay |  | 
| `String` | Description | A short description of the status. | 
| `String` | Environment | Name for the target deployment environment. | 
| `String` | EnvironmentUrl | The URL for accessing your environment. | 
| `String` | LogUrl | The target URL to associate with this status. This URL should contain  output to keep the user updated while the task is running or serve as  historical information for what happened in the deployment | 
| `DeploymentState` | State | The state of the status. | 


## `NewGist`

Used to create a new Gist.
```csharp
public class Octokit.NewGist

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | Description | The description of the gist. | 
| `IDictionary<String, String>` | Files | Files that make up this gist using the key as Filename  and value as Content | 
| `Boolean` | Public | Indicates whether the gist is public | 


## `NewGpgKey`

```csharp
public class Octokit.NewGpgKey

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ArmoredPublicKey |  | 
| `String` | DebuggerDisplay |  | 


## `NewImpersonationToken`

Describes a new Impersonation Token to create via the [Octokit.IUserAdministrationClient.CreateImpersonationToken(System.String,Octokit.NewImpersonationToken)](Octokit.IUserAdministrationClient.CreateImpersonationToken(System.String,Octokit#newimpersonationtoken)) method.
```csharp
public class Octokit.NewImpersonationToken

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `IEnumerable<String>` | Scopes | The scopes for the token | 


## `NewIssue`

Describes a new issue to create via the [Octokit.IIssuesClient.Create(System.String,System.String,Octokit.NewIssue)](Octokit.IIssuesClient.Create(System.String,System.String,Octokit#newissue)) method.
```csharp
public class Octokit.NewIssue

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Collection<String>` | Assignees | List of logins for the multiple users that this issue should be assigned to | 
| `String` | Body | Details about the issue. | 
| `String` | DebuggerDisplay |  | 
| `Collection<String>` | Labels | Labels to associate with this issue. | 
| `Nullable<Int32>` | Milestone | Milestone to associate this issue with. | 
| `String` | Title | Title of the milestone (required) | 


## `NewLabel`

Describes a new label to create via the [Octokit.IIssuesLabelsClient.Create(System.String,System.String,Octokit.NewLabel)](Octokit.IIssuesLabelsClient.Create(System.String,System.String,Octokit#newlabel)) method.
```csharp
public class Octokit.NewLabel

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Color | Color of the label (required). | 
| `String` | DebuggerDisplay |  | 
| `String` | Description | A short description of the label (optional). | 
| `String` | Name | Name of the label (required). | 


## `NewLdapMapping`

Describes a new organization to create via the [Octokit.IEnterpriseOrganizationClient.Create(Octokit.NewOrganization)](Octokit.IEnterpriseOrganizationClient.Create(Octokit#neworganization)) method.
```csharp
public class Octokit.NewLdapMapping

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | LdapDistinguishedName | The LDAP Distinguished Name (required) | 


## `NewMerge`

Used to merge branches in a repository.
```csharp
public class Octokit.NewMerge

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Base | The name of the base branch that the head will be merged into (REQUIRED). | 
| `String` | CommitMessage | Gets or sets the commit message. | 
| `String` | DebuggerDisplay |  | 
| `String` | Head | The head to merge. This can be a branch name or a commit SHA1 (REQUIRED). | 


## `NewMilestone`

Describes a new milestone to create via the [Octokit.IMilestonesClient.Create(System.String,System.String,Octokit.NewMilestone)](Octokit.IMilestonesClient.Create(System.String,System.String,Octokit#newmilestone)) method.
```csharp
public class Octokit.NewMilestone

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | Description | Optional description for the milestone. | 
| `Nullable<DateTimeOffset>` | DueOn | An optional date when the milestone is due. | 
| `ItemState` | State | Whether the milestone is open or closed. The default is [Octokit.ItemState.Open](Octokit.ItemState#open). | 
| `String` | Title | Title of the milestone (required) | 


## `NewOrganization`

Describes a new organization to create via the [Octokit.IEnterpriseOrganizationClient.Create(Octokit.NewOrganization)](Octokit.IEnterpriseOrganizationClient.Create(Octokit#neworganization)) method.
```csharp
public class Octokit.NewOrganization

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Admin | The login of the user who will manage this organization (required) | 
| `String` | DebuggerDisplay |  | 
| `String` | Login | The organization's username (required) | 
| `String` | ProfileName | The organization's display name | 


## `NewOrganizationHook`

Creates a Webhook for the organization.
```csharp
public class Octokit.NewOrganizationHook

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Active | Determines whether the hook is actually triggered on pushes. | 
| `IReadOnlyDictionary<String, String>` | Config | Key/value pairs to provide settings for this hook. These settings vary between the services and are  defined in the github-services repository. Booleans are stored internally as “1” for true, and “0” for  false. Any JSON true/false values will be converted automatically. | 
| `String` | DebuggerDisplay |  | 
| `IEnumerable<String>` | Events | Determines what events the hook is triggered for. Default: ["push"] | 
| `String` | Name | Gets the name of the hook to create. Use "web" for a webhook or use the name of a valid service. (See  <see href="https://api.github.com/hooks">https://api.github.com/hooks</see> for the list of valid service  names.) | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `NewOrganizationHook` | ToRequest() |  | 


## `NewOrganizationWebHook`

Creates a Webhook for the repository.
```csharp
public class Octokit.NewOrganizationWebHook
    : NewOrganizationHook

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `OrgWebHookContentType` | ContentType | Gets the content type used to serialize the payload. The default is `form`. | 
| `Boolean` | InsecureSsl | Gets whether the SSL certificate of the host will be verified when  delivering payloads. The default is `false`. | 
| `String` | Secret | Gets the secret used as the key for the HMAC hex digest  of the body passed with the HTTP requests as an X-Hub-Signature header. | 
| `String` | Url | Gets the URL of the hook to create. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `NewOrganizationHook` | ToRequest() |  | 


## `NewPreReceiveEnvironment`

Describes a new pre-receive environment.
```csharp
public class Octokit.NewPreReceiveEnvironment

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | ImageUrl | URL to the tarball that will be downloaded and extracted. | 
| `String` | Name | The name of the environment as displayed in the UI. | 


## `NewProject`

```csharp
public class Octokit.NewProject

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Body | Optional. Gets or sets the body of the project. | 
| `String` | DebuggerDisplay |  | 
| `String` | Name | Required. Gets or sets the name of the project. | 


## `NewProjectCard`

```csharp
public class Octokit.NewProjectCard

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Nullable<Int64>` | ContentId | The id of the Issue or Pull Request to associate with this card. | 
| `Nullable<ProjectCardContentType>` | ContentType | The type of content to associate with this card. | 
| `String` | DebuggerDisplay |  | 
| `String` | Note | The note of the card. | 


## `NewProjectColumn`

```csharp
public class Octokit.NewProjectColumn

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | Name | Required. Gets or sets the name of the column. | 


## `NewPublicKey`

Used to create a public SSH key
```csharp
public class Octokit.NewPublicKey

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | Key | The Key data | 
| `String` | Title | The title of the key | 


## `NewPullRequest`

Describes a new pull request to create via the [Octokit.IPullRequestsClient.Create(System.String,System.String,Octokit.NewPullRequest)](Octokit.IPullRequestsClient.Create(System.String,System.String,Octokit#newpullrequest)) method.
```csharp
public class Octokit.NewPullRequest

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Base | The branch (or git ref) you want your changes pulled into (required). | 
| `String` | Body | Body of the pull request (optional) | 
| `String` | DebuggerDisplay |  | 
| `Nullable<Boolean>` | Draft | Whether the pull request is in a draft state or not (optional) | 
| `String` | Head | The branch (or git ref) where your changes are implemented (required). | 
| `Nullable<Boolean>` | MaintainerCanModify | Whether maintainers of the base repository can push to the HEAD branch (optional). | 
| `String` | Title | Title of the pull request (required) | 


## `NewReaction`

```csharp
public class Octokit.NewReaction

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `ReactionType` | Content | The reaction type (required) | 
| `String` | DebuggerDisplay |  | 


## `NewReference`

Used to create a new Git reference.
```csharp
public class Octokit.NewReference

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | Ref | The name of the fully qualified reference (ie: refs/heads/master). If it doesn’t start with ‘refs’ and  have at least two slashes, it will be rejected. | 
| `String` | Sha | The SHA1 value to set this reference to | 


## `NewRelease`

Used to create a new release.
```csharp
public class Octokit.NewRelease

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Body | Gets or sets the text describing the contents of the tag. | 
| `String` | DebuggerDisplay |  | 
| `Boolean` | Draft | Gets or sets a value indicating whether this [Octokit.NewRelease](Octokit#newrelease) is a draft (unpublished).  Default: false | 
| `String` | Name | Gets or sets the name of the release. | 
| `Boolean` | Prerelease | Gets or sets a value indicating whether this [Octokit.NewRelease](Octokit#newrelease) is prerelease. | 
| `String` | TagName | Gets the name of the tag. | 
| `String` | TargetCommitish | Specifies the commitish value that determines where the Git tag is created from. Can be any branch or  commit SHA. Unused if the Git tag already exists. Default: the repository s default branch  (usually master). | 


## `NewRepository`

Describes a new repository to create via the [Octokit.IRepositoriesClient.Create(Octokit.NewRepository)](Octokit.IRepositoriesClient.Create(Octokit#newrepository)) method.
```csharp
public class Octokit.NewRepository

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Nullable<Boolean>` | AutoInit | Optional. Gets or sets whether to create an initial commit with empty README. The default is false. | 
| `String` | DebuggerDisplay |  | 
| `Nullable<Boolean>` | DeleteBranchOnMerge |  | 
| `String` | Description | Required. Gets or sets the new repository's description | 
| `String` | GitignoreTemplate | Optional. Gets or sets the desired language's or platform's .gitignore template to apply. Use the name of the template without the extension; "Haskell", for example. Ignored if [Octokit.NewRepository.AutoInit](Octokit.NewRepository#autoinit) is null or false. | 
| `Nullable<Boolean>` | HasDownloads | Optional. Gets or sets whether to enable downloads for the new repository. The default is true. | 
| `Nullable<Boolean>` | HasIssues | Optional. Gets or sets whether to enable issues for the new repository. The default is true. | 
| `Nullable<Boolean>` | HasWiki | Optional. Gets or sets whether to enable the wiki for the new repository. The default is true. | 
| `String` | Homepage | Optional. Gets or sets the new repository's optional website. | 
| `String` | LicenseTemplate | Optional. Gets or sets the desired LICENSE template to apply. Use the name of the template without  the extension. For example, “mit” or “mozilla”. | 
| `String` | Name | Required. Gets or sets the new repository's name. | 
| `Nullable<Boolean>` | Private | Optional. Gets or sets whether the new repository is private; the default is false. | 
| `Nullable<Int32>` | TeamId | Optional. Gets or sets the Id of the team to grant access to this repository. This is only valid when creating a repository for an organization. | 
| `Nullable<RepositoryVisibility>` | Visibility | Optional. Gets or sets whether the new repository is public, private, or internal. A value provided here overrides any value set in the existing private field. | 


## `NewRepositoryFork`

Used to fork a repository.
```csharp
public class Octokit.NewRepositoryFork

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | Organization | Gets or sets the organization name to fork into (Optional). If not specified, creates a fork for the  authenticated user. | 


## `NewRepositoryHook`

Creates a Webhook for the repository.
```csharp
public class Octokit.NewRepositoryHook

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Active | Determines whether the hook is actually triggered on pushes. | 
| `IReadOnlyDictionary<String, String>` | Config | Key/value pairs to provide settings for this hook. These settings vary between the services and are  defined in the github-services repository. Booleans are stored internally as “1” for true, and “0” for  false. Any JSON true/false values will be converted automatically. | 
| `String` | DebuggerDisplay |  | 
| `IEnumerable<String>` | Events | Determines what events the hook is triggered for. Default: ["push"] | 
| `String` | Name | Gets the name of the hook to create. Use "web" for a webhook or use the name of a valid service. (See  <see href="https://api.github.com/hooks">https://api.github.com/hooks</see> for the list of valid service  names.) | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `NewRepositoryHook` | ToRequest() |  | 


## `NewRepositoryWebHook`

Creates a Webhook for the repository.
```csharp
public class Octokit.NewRepositoryWebHook
    : NewRepositoryHook

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `WebHookContentType` | ContentType | Gets the content type used to serialize the payload. The default is `form`. | 
| `Boolean` | InsecureSsl | Gets whether the SSL certificate of the host will be verified when  delivering payloads. The default is `false`. | 
| `String` | Secret | Gets the secret used as the key for the HMAC hex digest  of the body passed with the HTTP requests as an X-Hub-Signature header. | 
| `String` | Url | Gets the URL of the hook to create. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `NewRepositoryHook` | ToRequest() |  | 


## `NewSubscription`

Used to watch a repository (subscribe to repository's notifications). Called by the  [Octokit.IWatchedClient.WatchRepo(System.String,System.String,Octokit.NewSubscription)](Octokit.IWatchedClient.WatchRepo(System.String,System.String,Octokit#newsubscription)) method.
```csharp
public class Octokit.NewSubscription

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `Boolean` | Ignored | Determines if all notifications should be blocked from this repository. | 
| `Boolean` | Subscribed | Determines if notifications should be received from this repository. | 


## `NewTag`

Used to create a new tag
```csharp
public class Octokit.NewTag

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | Message | Gets or sets the tag message. | 
| `String` | Object | The SHA of the git object this is tagging | 
| `String` | Tag | Gets or sets the tag. | 
| `Committer` | Tagger | An object with information about the individual creating the tag. | 
| `TaggedType` | Type | The type of the object we’re tagging. Normally this is a commit but it can also be a tree or a blob. | 


## `NewTeam`

Used to create a team.
```csharp
public class Octokit.NewTeam

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | Description | The description of the team. | 
| `Collection<String>` | Maintainers | The logins of organization members to add as maintainers of the team | 
| `String` | Name | The name of the team (required). | 
| `Nullable<Int32>` | ParentTeamId | Id of a team to set as the parent team | 
| `Nullable<Permission>` | Permission | The permission that new repositories will be added to the team with when none is specified (default: Pull) | 
| `Nullable<TeamPrivacy>` | Privacy | The level of privacy this team should have (default: Secret) | 
| `Collection<String>` | RepoNames | The full name (e.g., "organization-name/repository-name") of repositories to add the team to | 


## `NewThreadSubscription`

Represents updatable fields for a users subscription to a given thread
```csharp
public class Octokit.NewThreadSubscription

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `Boolean` | Ignored | Determines if all notifications should be blocked from this thread | 
| `Boolean` | Subscribed | Determines if notifications should be received from this thread | 


## `NewTree`

Used to create a new Tree.
```csharp
public class Octokit.NewTree

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | BaseTree | The SHA1 of the tree you want to update with new data. | 
| `String` | DebuggerDisplay |  | 
| `ICollection<NewTreeItem>` | Tree | The list of Tree Items for this new Tree item. | 


## `NewTreeItem`

A tree item that would be included as part of a [Octokit.NewTree](Octokit#newtree) when creating a tree.
```csharp
public class Octokit.NewTreeItem

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Content | Gets or sets the content you want this file to have. GitHub will write this blob out and use that SHA  for this entry. Use either this, or tree.sha. | 
| `String` | DebuggerDisplay |  | 
| `String` | Mode | String of the file mode - one of 100644 for file (blob),  100755 for executable (blob), 040000 for subdirectory (tree),  160000 for submodule (commit) or  120000 for a blob that specifies the path of a symlink | 
| `String` | Path | The file referenced in the tree. | 
| `String` | Sha | The SHA for this Tree item. | 
| `TreeType` | Type | The type of tree item this is. | 


## `NewUser`

Describes a new user to create via the [Octokit.IUserAdministrationClient.Create(Octokit.NewUser)](Octokit.IUserAdministrationClient.Create(Octokit#newuser)) method.
```csharp
public class Octokit.NewUser

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | Email | Email address of the user | 
| `String` | Login | Login of the user | 


## `NotFoundException`

Represents a HTTP 404 - Not Found response returned from the API.
```csharp
public class Octokit.NotFoundException
    : ApiException, ISerializable, _Exception

```

## `Notification`

```csharp
public class Octokit.Notification

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | Id |  | 
| `String` | LastReadAt |  | 
| `String` | Reason |  | 
| `Repository` | Repository |  | 
| `NotificationInfo` | Subject |  | 
| `Boolean` | Unread |  | 
| `String` | UpdatedAt |  | 
| `String` | Url |  | 


## `NotificationInfo`

```csharp
public class Octokit.NotificationInfo

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | LatestCommentUrl |  | 
| `String` | Title |  | 
| `String` | Type |  | 
| `String` | Url |  | 


## `NotificationsClient`

A client for GitHub's Activity Notifications API.
```csharp
public class Octokit.NotificationsClient
    : ApiClient, INotificationsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task` | DeleteThreadSubscription(`Int32` id) | Deletes the authenticated user's subscription to a given thread. | 
| `Task<Notification>` | Get(`Int32` id) | Retrives a single [Octokit.Notification](Octokit#notification) by Id. | 
| `Task<IReadOnlyList<Notification>>` | GetAllForCurrent() | Retrieves all of the [Octokit.Notification](Octokit#notification)s for the current user. | 
| `Task<IReadOnlyList<Notification>>` | GetAllForCurrent(`ApiOptions` options) | Retrieves all of the [Octokit.Notification](Octokit#notification)s for the current user. | 
| `Task<IReadOnlyList<Notification>>` | GetAllForCurrent(`NotificationsRequest` request) | Retrieves all of the [Octokit.Notification](Octokit#notification)s for the current user. | 
| `Task<IReadOnlyList<Notification>>` | GetAllForCurrent(`NotificationsRequest` request, `ApiOptions` options) | Retrieves all of the [Octokit.Notification](Octokit#notification)s for the current user. | 
| `Task<IReadOnlyList<Notification>>` | GetAllForRepository(`String` owner, `String` name) | Retrieves all of the [Octokit.Notification](Octokit#notification)s for the current user specific to the specified repository. | 
| `Task<IReadOnlyList<Notification>>` | GetAllForRepository(`Int64` repositoryId) | Retrieves all of the [Octokit.Notification](Octokit#notification)s for the current user specific to the specified repository. | 
| `Task<IReadOnlyList<Notification>>` | GetAllForRepository(`String` owner, `String` name, `ApiOptions` options) | Retrieves all of the [Octokit.Notification](Octokit#notification)s for the current user specific to the specified repository. | 
| `Task<IReadOnlyList<Notification>>` | GetAllForRepository(`Int64` repositoryId, `ApiOptions` options) | Retrieves all of the [Octokit.Notification](Octokit#notification)s for the current user specific to the specified repository. | 
| `Task<IReadOnlyList<Notification>>` | GetAllForRepository(`String` owner, `String` name, `NotificationsRequest` request) | Retrieves all of the [Octokit.Notification](Octokit#notification)s for the current user specific to the specified repository. | 
| `Task<IReadOnlyList<Notification>>` | GetAllForRepository(`Int64` repositoryId, `NotificationsRequest` request) | Retrieves all of the [Octokit.Notification](Octokit#notification)s for the current user specific to the specified repository. | 
| `Task<IReadOnlyList<Notification>>` | GetAllForRepository(`String` owner, `String` name, `NotificationsRequest` request, `ApiOptions` options) | Retrieves all of the [Octokit.Notification](Octokit#notification)s for the current user specific to the specified repository. | 
| `Task<IReadOnlyList<Notification>>` | GetAllForRepository(`Int64` repositoryId, `NotificationsRequest` request, `ApiOptions` options) | Retrieves all of the [Octokit.Notification](Octokit#notification)s for the current user specific to the specified repository. | 
| `Task<ThreadSubscription>` | GetThreadSubscription(`Int32` id) | Retrives a [Octokit.ThreadSubscription](Octokit#threadsubscription) for the provided thread id. | 
| `Task` | MarkAsRead() | Marks all notifications as read. | 
| `Task` | MarkAsRead(`MarkAsReadRequest` markAsReadRequest) | Marks all notifications as read. | 
| `Task` | MarkAsRead(`Int32` id) | Marks all notifications as read. | 
| `Task` | MarkAsReadForRepository(`String` owner, `String` name) | Marks the notifications for a given repository as read. | 
| `Task` | MarkAsReadForRepository(`Int64` repositoryId) | Marks the notifications for a given repository as read. | 
| `Task` | MarkAsReadForRepository(`String` owner, `String` name, `MarkAsReadRequest` markAsReadRequest) | Marks the notifications for a given repository as read. | 
| `Task` | MarkAsReadForRepository(`Int64` repositoryId, `MarkAsReadRequest` markAsReadRequest) | Marks the notifications for a given repository as read. | 
| `Task<ThreadSubscription>` | SetThreadSubscription(`Int32` id, `NewThreadSubscription` threadSubscription) | Sets the authenticated user's subscription settings for a given thread. | 


## `NotificationsRequest`

Specifies the parameters to filter notifications by
```csharp
public class Octokit.NotificationsRequest
    : RequestParameters

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | All | If true, show notifications marked as read. Default: false | 
| `Nullable<DateTimeOffset>` | Before | Only show notifications updated before the given time. | 
| `String` | DebuggerDisplay |  | 
| `Boolean` | Participating | If true, only shows notifications in which the user is directly participating or mentioned. Default: false | 
| `Nullable<DateTimeOffset>` | Since | Only show notifications updated after the given time. Defaults to the everything if unspecified. | 


## `OauthClient`

Provides methods used in the OAuth web flow.
```csharp
public class Octokit.OauthClient
    : IOauthClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<OauthToken>` | CreateAccessToken(`OauthTokenRequest` request) | Makes a request to get an access token using the code returned when GitHub.com redirects back from the URL  <see cref="M:Octokit.OauthClient.GetGitHubLoginUrl(Octokit.OauthLoginRequest)">GitHub login url</see> to the application. | 
| `Uri` | GetGitHubLoginUrl(`OauthLoginRequest` request) | Gets the URL used in the first step of the web flow. The Web application should redirect to this URL. | 


## `OauthLoginRequest`

Used to initiate an OAuth2 authentication flow from 3rd party web sites.
```csharp
public class Octokit.OauthLoginRequest
    : RequestParameters

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Nullable<Boolean>` | AllowSignup | Whether or not unauthenticated users will be offered an option to sign up for GitHub during the OAuth flow.  The default is <c>true</c>. Use <c>false</c> in the case that a policy prohibits signups. | 
| `String` | ClientId | The client Id you received from GitHub when you registered the application. | 
| `String` | DebuggerDisplay |  | 
| `String` | Login | Suggests a specific account to use for signing in and authorizing the app. | 
| `Uri` | RedirectUri | The URL in your app where users will be sent after authorization. | 
| `Collection<String>` | Scopes | A set of scopes to request. If not provided, scope defaults to an empty list of scopes for users that don’t  have a valid token for the app. For users who do already have a valid token for the app, the user won’t be  shown the OAuth authorization page with the list of scopes. Instead, this step of the flow will  automatically complete with the same scopes that were used last time the user completed the flow. | 
| `String` | State | An unguessable random string. It is used to protect against cross-site request forgery attacks. In ASP.NET  MVC this would correspond to an anti-forgery token. | 


## `OauthToken`

```csharp
public class Octokit.OauthToken

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | AccessToken | The secret OAuth access token. Use this to authenticate Octokit.net's client. | 
| `String` | DebuggerDisplay |  | 
| `IReadOnlyList<String>` | Scope | The list of scopes the token includes. | 
| `String` | TokenType | The type of OAuth token | 


## `OauthTokenRequest`

Used to create an Oauth login request.
```csharp
public class Octokit.OauthTokenRequest
    : RequestParameters

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ClientId | The client Id you received from GitHub when you registered the application. | 
| `String` | ClientSecret | The client secret you received from GitHub when you registered. | 
| `String` | Code | The code you received as a response to making the <see cref="M:Octokit.IOauthClient.CreateAccessToken(Octokit.OauthTokenRequest)">OAuth login  request</see>. | 
| `String` | DebuggerDisplay |  | 
| `Uri` | RedirectUri | The URL in your app where users will be sent after authorization. | 


## `Organization`

```csharp
public class Octokit.Organization
    : Account

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | BillingAddress | The billing address for an organization. This is only returned when updating  an organization. | 
| `String` | DebuggerDisplay |  | 
| `String` | Description |  | 
| `String` | EventsUrl |  | 
| `Boolean` | HasOrganizationProjects |  | 
| `Boolean` | HasRepositoryProjects |  | 
| `String` | HooksUrl |  | 
| `String` | IssuesUrl |  | 
| `Boolean` | IsVerified |  | 
| `String` | MembersUrl |  | 
| `String` | PublicMembersUrl |  | 
| `String` | ReposUrl |  | 
| `DateTimeOffset` | UpdatedAt |  | 


## `OrganizationHook`

```csharp
public class Octokit.OrganizationHook

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Active |  | 
| `IReadOnlyDictionary<String, String>` | Config |  | 
| `DateTimeOffset` | CreatedAt |  | 
| `String` | DebuggerDisplay |  | 
| `IReadOnlyList<String>` | Events |  | 
| `Int32` | Id |  | 
| `String` | Name |  | 
| `String` | PingUrl |  | 
| `String` | TestUrl |  | 
| `DateTimeOffset` | UpdatedAt |  | 
| `String` | Url |  | 


## `OrganizationHooksClient`

```csharp
public class Octokit.OrganizationHooksClient
    : ApiClient, IOrganizationHooksClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<OrganizationHook>` | Create(`String` org, `NewOrganizationHook` hook) | Creates a hook for a organization | 
| `Task` | Delete(`String` org, `Int32` hookId) | Deletes a hook for a organization | 
| `Task<OrganizationHook>` | Edit(`String` org, `Int32` hookId, `EditOrganizationHook` hook) | Edits a hook for a organization | 
| `Task<OrganizationHook>` | Get(`String` org, `Int32` hookId) | Gets a single hook by Id | 
| `Task<IReadOnlyList<OrganizationHook>>` | GetAll(`String` org) | Gets the list of hooks defined for a organization | 
| `Task<IReadOnlyList<OrganizationHook>>` | GetAll(`String` org, `ApiOptions` options) | Gets the list of hooks defined for a organization | 
| `Task` | Ping(`String` org, `Int32` hookId) | This will trigger a ping event to be sent to the hook. | 


## `OrganizationMembersClient`

A client for GitHub's Organization Members API.
```csharp
public class Octokit.OrganizationMembersClient
    : ApiClient, IOrganizationMembersClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<OrganizationMembership>` | AddOrUpdateOrganizationMembership(`String` org, `String` user, `OrganizationMembershipUpdate` addOrUpdateRequest) | Add a user to the organization or update the user's role withing the organization. | 
| `Task<Boolean>` | CheckMember(`String` org, `String` user) | Check if a user is, publicly or privately, a member of the organization. | 
| `Task<Boolean>` | CheckMemberPublic(`String` org, `String` user) | Check is a user is publicly a member of the organization. | 
| `Task` | Conceal(`String` org, `String` user) | Make the authenticated user's organization membership private. | 
| `Task` | Delete(`String` org, `String` user) | Removes a user from the organization, this will also remove them from all teams  within the organization and they will no longer have any access to the organization's  repositories. | 
| `Task<IReadOnlyList<User>>` | GetAll(`String` org) | <para>  List all users who are members of an organization. A member is a user that  belongs to at least 1 team in the organization.  </para>  <para>  If the authenticated user is also an owner of this organization then both  concealed and public member will be returned.  </para>  <para>  If the requester is not an owner of the organization the query will be redirected  to the public members list.  </para> | 
| `Task<IReadOnlyList<User>>` | GetAll(`String` org, `ApiOptions` options) | <para>  List all users who are members of an organization. A member is a user that  belongs to at least 1 team in the organization.  </para>  <para>  If the authenticated user is also an owner of this organization then both  concealed and public member will be returned.  </para>  <para>  If the requester is not an owner of the organization the query will be redirected  to the public members list.  </para> | 
| `Task<IReadOnlyList<User>>` | GetAll(`String` org, `OrganizationMembersFilter` filter) | <para>  List all users who are members of an organization. A member is a user that  belongs to at least 1 team in the organization.  </para>  <para>  If the authenticated user is also an owner of this organization then both  concealed and public member will be returned.  </para>  <para>  If the requester is not an owner of the organization the query will be redirected  to the public members list.  </para> | 
| `Task<IReadOnlyList<User>>` | GetAll(`String` org, `OrganizationMembersFilter` filter, `ApiOptions` options) | <para>  List all users who are members of an organization. A member is a user that  belongs to at least 1 team in the organization.  </para>  <para>  If the authenticated user is also an owner of this organization then both  concealed and public member will be returned.  </para>  <para>  If the requester is not an owner of the organization the query will be redirected  to the public members list.  </para> | 
| `Task<IReadOnlyList<User>>` | GetAll(`String` org, `OrganizationMembersRole` role) | <para>  List all users who are members of an organization. A member is a user that  belongs to at least 1 team in the organization.  </para>  <para>  If the authenticated user is also an owner of this organization then both  concealed and public member will be returned.  </para>  <para>  If the requester is not an owner of the organization the query will be redirected  to the public members list.  </para> | 
| `Task<IReadOnlyList<User>>` | GetAll(`String` org, `OrganizationMembersRole` role, `ApiOptions` options) | <para>  List all users who are members of an organization. A member is a user that  belongs to at least 1 team in the organization.  </para>  <para>  If the authenticated user is also an owner of this organization then both  concealed and public member will be returned.  </para>  <para>  If the requester is not an owner of the organization the query will be redirected  to the public members list.  </para> | 
| `Task<IReadOnlyList<User>>` | GetAll(`String` org, `OrganizationMembersFilter` filter, `OrganizationMembersRole` role) | <para>  List all users who are members of an organization. A member is a user that  belongs to at least 1 team in the organization.  </para>  <para>  If the authenticated user is also an owner of this organization then both  concealed and public member will be returned.  </para>  <para>  If the requester is not an owner of the organization the query will be redirected  to the public members list.  </para> | 
| `Task<IReadOnlyList<User>>` | GetAll(`String` org, `OrganizationMembersFilter` filter, `OrganizationMembersRole` role, `ApiOptions` options) | <para>  List all users who are members of an organization. A member is a user that  belongs to at least 1 team in the organization.  </para>  <para>  If the authenticated user is also an owner of this organization then both  concealed and public member will be returned.  </para>  <para>  If the requester is not an owner of the organization the query will be redirected  to the public members list.  </para> | 
| `Task<IReadOnlyList<OrganizationMembershipInvitation>>` | GetAllPendingInvitations(`String` org) | List all pending invitations for the organization. | 
| `Task<IReadOnlyList<OrganizationMembershipInvitation>>` | GetAllPendingInvitations(`String` org, `ApiOptions` options) | List all pending invitations for the organization. | 
| `Task<IReadOnlyList<User>>` | GetAllPublic(`String` org) | List all users who have publicized their membership of the organization. | 
| `Task<IReadOnlyList<User>>` | GetAllPublic(`String` org, `ApiOptions` options) | List all users who have publicized their membership of the organization. | 
| `Task<OrganizationMembership>` | GetOrganizationMembership(`String` org, `String` user) | Get a user's membership with an organization. | 
| `Task<Boolean>` | Publicize(`String` org, `String` user) | Make the authenticated user's organization membership public. | 
| `Task` | RemoveOrganizationMembership(`String` org, `String` user) | Remove a user's membership with an organization. | 


## `OrganizationMembersFilter`

Filter members in the list
```csharp
public enum Octokit.OrganizationMembersFilter
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | All | All members the authenticated user can see. | 
| `1` | TwoFactorAuthenticationDisabled | Members without two-factor authentication enabled | 


## `OrganizationMembership`

```csharp
public class Octokit.OrganizationMembership

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `Organization` | Organization |  | 
| `String` | OrganizationUrl |  | 
| `StringEnum<MembershipRole>` | Role |  | 
| `StringEnum<MembershipState>` | State |  | 
| `String` | Url |  | 
| `User` | User |  | 


## `OrganizationMembershipInvitation`

```csharp
public class Octokit.OrganizationMembershipInvitation

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `DateTimeOffset` | CreatedAt |  | 
| `String` | DebuggerDisplay |  | 
| `String` | Email |  | 
| `Int32` | Id |  | 
| `User` | Inviter |  | 
| `String` | Login |  | 
| `String` | NodeId | GraphQL Node Id | 
| `StringEnum<OrganizationMembershipRole>` | Role |  | 


## `OrganizationMembershipRole`

```csharp
public enum Octokit.OrganizationMembershipRole
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | DirectMember |  | 
| `1` | Admin |  | 
| `2` | BillingManager |  | 
| `3` | HiringManager |  | 
| `4` | Reinstate |  | 


## `OrganizationMembershipUpdate`

```csharp
public class Octokit.OrganizationMembershipUpdate

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `MembershipRole` | Role | The role to give the user in the organization. The default is [Octokit.MembershipRole.Member](Octokit.MembershipRole#member). | 


## `OrganizationMembersRole`

```csharp
public enum Octokit.OrganizationMembersRole
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | All |  | 
| `1` | Admin |  | 
| `2` | Member |  | 


## `OrganizationOutsideCollaboratorsClient`

A client for GitHub's Organization Outside Collaborators API.
```csharp
public class Octokit.OrganizationOutsideCollaboratorsClient
    : ApiClient, IOrganizationOutsideCollaboratorsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Boolean>` | ConvertFromMember(`String` org, `String` user) | Converts an organization member to an outside collaborator,  when an organization member is converted to an outside collaborator,  they'll only have access to the repositories that their current team membership allows.  The user will no longer be a member of the organization. | 
| `Task<Boolean>` | Delete(`String` org, `String` user) | Removes a user as an outside collaborator from the organization, this will remove them from all repositories  within the organization. | 
| `Task<IReadOnlyList<User>>` | GetAll(`String` org) | List all users who are outside collaborators of an organization. An outside collaborator is a user that  is not a member of the organization. | 
| `Task<IReadOnlyList<User>>` | GetAll(`String` org, `ApiOptions` options) | List all users who are outside collaborators of an organization. An outside collaborator is a user that  is not a member of the organization. | 
| `Task<IReadOnlyList<User>>` | GetAll(`String` org, `OrganizationMembersFilter` filter) | List all users who are outside collaborators of an organization. An outside collaborator is a user that  is not a member of the organization. | 
| `Task<IReadOnlyList<User>>` | GetAll(`String` org, `OrganizationMembersFilter` filter, `ApiOptions` options) | List all users who are outside collaborators of an organization. An outside collaborator is a user that  is not a member of the organization. | 


## `OrganizationRequest`

Used as part of the request to retrieve all organizations.
```csharp
public class Octokit.OrganizationRequest
    : RequestParameters

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `Int64` | Since | Gets or sets the integer Id of the last Organization that you've seen. | 


## `OrganizationsClient`

A client for GitHub's Orgs API.
```csharp
public class Octokit.OrganizationsClient
    : ApiClient, IOrganizationsClient

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IOrganizationHooksClient` | Hook | A client for GitHub's Organization Hooks API. | 
| `IOrganizationMembersClient` | Member | Returns a client to manage members of an organization. | 
| `IOrganizationOutsideCollaboratorsClient` | OutsideCollaborator | Returns a client to manage outside collaborators of an organization. | 
| `ITeamsClient` | Team | Returns a client to manage teams of an organization. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Organization>` | Get(`String` org) | Returns the specified [Octokit.Organization](Octokit#organization). | 
| `Task<IReadOnlyList<Organization>>` | GetAll() | Returns all [Octokit.Organization](Octokit#organization)s. | 
| `Task<IReadOnlyList<Organization>>` | GetAll(`OrganizationRequest` request) | Returns all [Octokit.Organization](Octokit#organization)s. | 
| `Task<IReadOnlyList<Organization>>` | GetAllForCurrent() | Returns all [Octokit.Organization](Octokit#organization)s for the current user. | 
| `Task<IReadOnlyList<Organization>>` | GetAllForCurrent(`ApiOptions` options) | Returns all [Octokit.Organization](Octokit#organization)s for the current user. | 
| `Task<IReadOnlyList<Organization>>` | GetAllForUser(`String` user) | Returns all [Octokit.Organization](Octokit#organization)s for the specified user. | 
| `Task<IReadOnlyList<Organization>>` | GetAllForUser(`String` user, `ApiOptions` options) | Returns all [Octokit.Organization](Octokit#organization)s for the specified user. | 
| `Task<Organization>` | Update(`String` org, `OrganizationUpdate` updateRequest) | Update the specified organization with data from [Octokit.OrganizationUpdate](Octokit#organizationupdate). | 


## `OrganizationUpdate`

Represents updateable fields on an organization. Values that are null will not be sent in the request.  Use string.empty to clear a value.
```csharp
public class Octokit.OrganizationUpdate

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | BillingEmail | Billing email address. This address is not publicized. | 
| `String` | Company | The company name. | 
| `String` | DebuggerDisplay |  | 
| `String` | Description | Gets or sets the description of the organization. | 
| `String` | Email | The publicly visible email address. | 
| `String` | Location | The location. | 
| `String` | Name | The shorthand name of the company. | 


## `OrgWebHookContentType`

The supported content types for payload serialization.
```csharp
public enum Octokit.OrgWebHookContentType
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Form |  | 
| `1` | Json |  | 


## `Page`

Information about your GitHub Pages configuration
```csharp
public class Octokit.Page

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | CName | CName of the pages site. Will be null if no CName was provided by the user. | 
| `Boolean` | Custom404 | Is a custom 404 page provided. | 
| `String` | DebuggerDisplay |  | 
| `String` | HtmlUrl | Absolute URL to the rendered site. | 
| `StringEnum<PagesBuildStatus>` | Status | Build status of the pages site. | 
| `String` | Url | The pages's API URL. | 


## `PagesBuild`

Metadata of a Github Pages build.
```csharp
public class Octokit.PagesBuild

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Commit` | Commit | Commit SHA. | 
| `DateTime` | CreatedAt |  | 
| `String` | DebuggerDisplay |  | 
| `TimeSpan` | Duration | Duration of the build | 
| `ApiError` | Error | Error details - if there was one. | 
| `User` | Pusher | The user whose commit initiated the build. | 
| `StringEnum<PagesBuildStatus>` | Status | The status of the build. | 
| `DateTime` | UpdatedAt |  | 
| `String` | Url | The pages's API URL. | 


## `PagesBuildStatus`

```csharp
public enum Octokit.PagesBuildStatus
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Null | The site has yet to be built | 
| `1` | Queued | The build has been requested but not yet begun | 
| `2` | Building | The build is in progress | 
| `3` | Built | The site has been built | 
| `4` | Errored | An error occurred during the build | 


## `Participation`

Returns the total commit counts for the owner and total commit counts in total in the last 52 weeks
```csharp
public class Octokit.Participation

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IReadOnlyList<Int32>` | All | Returns the commit counts made each week, for the last 52 weeks | 
| `String` | DebuggerDisplay |  | 
| `IReadOnlyList<Int32>` | Owner | Returns the commit counts made by the owner each week, for the last 52 weeks | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | TotalCommits() | The total number of commits made in the last 52 weeks. | 
| `Int32` | TotalCommitsByContributors() | The total number of commits made by contributors in the last 52 weeks. | 
| `Int32` | TotalCommitsByOwner() | The total number of commits made by the owner in the last 52 weeks. | 


## `Permission`

Used to describe a permission level.
```csharp
public enum Octokit.Permission
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Admin | team members can pull, push and administer these repositories. | 
| `1` | Push | team members can pull and push, but not administer these repositories | 
| `2` | Pull | team members can pull, but not push to or administer these repositories | 


## `PermissionLevel`

```csharp
public enum Octokit.PermissionLevel
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Admin |  | 
| `1` | Write |  | 
| `2` | Read |  | 
| `3` | None |  | 


## `Plan`

A plan (either paid or free) for a particular user
```csharp
public class Octokit.Plan

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | BillingEmail | The billing email for the organization. Only has a value in response to editing an organization. | 
| `Int64` | Collaborators | The number of collaborators allowed with this plan. | 
| `String` | DebuggerDisplay |  | 
| `String` | Name | The name of the plan. | 
| `Int64` | PrivateRepos | The number of private repositories allowed with this plan. | 
| `Int64` | Space | The amount of disk space allowed with this plan. | 


## `PreReceiveEnvironment`

Describes a pre-receive environment.
```csharp
public class Octokit.PreReceiveEnvironment

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Nullable<DateTimeOffset>` | CreatedAt | The time when the pre-receive environment was created. | 
| `String` | DebuggerDisplay |  | 
| `Boolean` | DefaultEnvironment | Whether this is the default environment that ships with GitHub Enterprise. | 
| `PreReceiveEnvironmentDownload` | Download | This environment's download status. | 
| `Int32` | HooksCount | The number of pre-receive hooks that use this environment. | 
| `String` | HtmlUrl | UI URL to the pre-receive environment. | 
| `Int64` | Id | Identifier for the pre-receive environment. | 
| `String` | ImageUrl | URL to the tarball that will be downloaded and extracted. | 
| `String` | Name | The name of the environment as displayed in the UI. | 
| `String` | Url | URL to the pre-receive environment. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `UpdatePreReceiveEnvironment` | ToUpdate() | Prepares an [Octokit.UpdatePreReceiveEnvironment](Octokit#updateprereceiveenvironment) for use when updating a pre-receive environment. | 


## `PreReceiveEnvironmentDownload`

Describes the current download state of a pre-receive environment image.
```csharp
public class Octokit.PreReceiveEnvironmentDownload

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `Nullable<DateTimeOffset>` | DownloadedAt | The time when the most recent download started. | 
| `String` | Message | On failure, this will have any error messages produced. | 
| `StringEnum<PreReceiveEnvironmentDownloadState>` | State | The state of the most recent download. | 
| `String` | Url | URL to the download status for a pre-receive environment. | 


## `PreReceiveEnvironmentDownloadState`

The state of the most recent download.
```csharp
public enum Octokit.PreReceiveEnvironmentDownloadState
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | NotStarted |  | 
| `1` | InProgress |  | 
| `2` | Success |  | 
| `3` | Failed |  | 


## `PreviewAttribute`

Metadata for tracking which endpoints rely on preview API behaviour
```csharp
public class Octokit.PreviewAttribute
    : Attribute, _Attribute

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Name |  | 


## `PrivateRepositoryQuotaExceededException`

Exception thrown when creating a private repository, but the user's private quota is or would be exceeded  by creating it.
```csharp
public class Octokit.PrivateRepositoryQuotaExceededException
    : ApiValidationException, ISerializable, _Exception

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Message |  | 


## `ProductHeaderValue`

Represents a product header value. This is used to generate the User Agent string sent with each request. The  name used should represent the product, the GitHub Organization, or the GitHub username that's using Octokit.net (in that order of preference).
```csharp
public class Octokit.ProductHeaderValue

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Name | The name of the product, the GitHub Organization, or the GitHub Username that's using Octokit (in that order of preference) | 
| `String` | Version | The version of the product. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Equals(`Object` obj) |  | 
| `Int32` | GetHashCode() |  | 
| `String` | ToString() |  | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `ProductHeaderValue` | Parse(`String` input) | Parses a string in the format "foo" or "foo/1.0" and returns the corresponding  [Octokit.ProductHeaderValue](Octokit#productheadervalue) instance. | 
| `Boolean` | TryParse(`String` input, `ProductHeaderValue&` parsedValue) | Parses a string in the format "foo" or "foo/1.0" and returns the corresponding  [Octokit.ProductHeaderValue](Octokit#productheadervalue) instance via an out parameter. | 


## `Project`

```csharp
public class Octokit.Project

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Body | The body for this project. | 
| `DateTimeOffset` | CreatedAt | When this project was created. | 
| `User` | Creator | The user associated with this project. | 
| `String` | DebuggerDisplay |  | 
| `String` | HtmlUrl | The HTML URL for this project. | 
| `Int32` | Id | The Id for this project. | 
| `String` | Name | The name for this project. | 
| `String` | NodeId | GraphQL Node Id | 
| `Int32` | Number | The number for this project. | 
| `String` | OwnerUrl | The URL for this projects repository. | 
| `StringEnum<ItemState>` | State | The current state of this project. | 
| `DateTimeOffset` | UpdatedAt | When this project was last updated. | 
| `String` | Url | The URL for this project. | 


## `ProjectCard`

```csharp
public class Octokit.ProjectCard

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Archived | Whether this card is archived. | 
| `String` | ColumnUrl | The URL for this cards column. | 
| `String` | ContentUrl | The URL for this cards content. | 
| `DateTimeOffset` | CreatedAt | When this card was created. | 
| `User` | Creator | The user associated with this card. | 
| `String` | DebuggerDisplay |  | 
| `Int32` | Id | The Id for this card. | 
| `String` | NodeId | GraphQL Node Id | 
| `String` | Note | The note for this card. | 
| `DateTimeOffset` | UpdatedAt | When this card was last updated. | 


## `ProjectCardArchivedStateFilter`

```csharp
public enum Octokit.ProjectCardArchivedStateFilter
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | NotArchived | Items that are open. | 
| `1` | Archived | Items that are closed. | 
| `2` | All | All the items. | 


## `ProjectCardContentType`

```csharp
public enum Octokit.ProjectCardContentType
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Issue |  | 
| `1` | PullRequest |  | 


## `ProjectCardMove`

```csharp
public class Octokit.ProjectCardMove

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | ColumnId |  | 
| `String` | DebuggerDisplay |  | 
| `String` | Position |  | 


## `ProjectCardPosition`

```csharp
public enum Octokit.ProjectCardPosition
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Top |  | 
| `1` | Bottom |  | 
| `2` | After |  | 


## `ProjectCardRequest`

Used to filter requests for lists of projects
```csharp
public class Octokit.ProjectCardRequest
    : RequestParameters

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Nullable<ProjectCardArchivedStateFilter>` | ArchivedState | Which project cards to include./&gt;. | 
| `String` | DebuggerDisplay |  | 


## `ProjectCardsClient`

A client for GitHub's Project Cards API.
```csharp
public class Octokit.ProjectCardsClient
    : ApiClient, IProjectCardsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<ProjectCard>` | Create(`Int32` columnId, `NewProjectCard` newProjectCard) | Creates a card. | 
| `Task<Boolean>` | Delete(`Int32` id) | Deletes a card. | 
| `Task<ProjectCard>` | Get(`Int32` id) | Gets a single card. | 
| `Task<IReadOnlyList<ProjectCard>>` | GetAll(`Int32` columnId) | Gets all cards. | 
| `Task<IReadOnlyList<ProjectCard>>` | GetAll(`Int32` columnId, `ApiOptions` options) | Gets all cards. | 
| `Task<IReadOnlyList<ProjectCard>>` | GetAll(`Int32` columnId, `ProjectCardRequest` request) | Gets all cards. | 
| `Task<IReadOnlyList<ProjectCard>>` | GetAll(`Int32` columnId, `ProjectCardRequest` request, `ApiOptions` options) | Gets all cards. | 
| `Task<Boolean>` | Move(`Int32` id, `ProjectCardMove` position) | Moves a card. | 
| `Task<ProjectCard>` | Update(`Int32` id, `ProjectCardUpdate` projectCardUpdate) | Updates a card. | 


## `ProjectCardUpdate`

```csharp
public class Octokit.ProjectCardUpdate

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Nullable<Boolean>` | Archived | Archive/Unarchive the card. | 
| `String` | DebuggerDisplay |  | 
| `String` | Note | The new note of the card. | 


## `ProjectColumn`

```csharp
public class Octokit.ProjectColumn

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `DateTimeOffset` | CreatedAt | When this column was created. | 
| `String` | DebuggerDisplay |  | 
| `Int32` | Id | The Id for this column. | 
| `String` | Name | The name for this column. | 
| `String` | NodeId | GraphQL Node Id | 
| `String` | ProjectUrl | The URL for this columns project. | 
| `DateTimeOffset` | UpdatedAt | When this column was last updated. | 


## `ProjectColumnMove`

```csharp
public class Octokit.ProjectColumnMove

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | Position |  | 


## `ProjectColumnPosition`

```csharp
public enum Octokit.ProjectColumnPosition
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | First |  | 
| `1` | Last |  | 
| `2` | After |  | 


## `ProjectColumnsClient`

A client for GitHub's Project Columns API.
```csharp
public class Octokit.ProjectColumnsClient
    : ApiClient, IProjectColumnsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<ProjectColumn>` | Create(`Int32` projectId, `NewProjectColumn` newProjectColumn) | Creates a column for this project. | 
| `Task<Boolean>` | Delete(`Int32` id) | Deletes a column. | 
| `Task<ProjectColumn>` | Get(`Int32` id) | Gets a single column for this project. | 
| `Task<IReadOnlyList<ProjectColumn>>` | GetAll(`Int32` projectId) | Gets all columns for this project. | 
| `Task<IReadOnlyList<ProjectColumn>>` | GetAll(`Int32` projectId, `ApiOptions` options) | Gets all columns for this project. | 
| `Task<Boolean>` | Move(`Int32` id, `ProjectColumnMove` position) | Moves a column. | 
| `Task<ProjectColumn>` | Update(`Int32` id, `ProjectColumnUpdate` projectColumnUpdate) | Updates a column for this project. | 


## `ProjectColumnUpdate`

```csharp
public class Octokit.ProjectColumnUpdate

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | Name | Required. Gets or sets the name of the column. | 


## `ProjectRequest`

Used to filter requests for lists of projects
```csharp
public class Octokit.ProjectRequest
    : RequestParameters

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `ItemStateFilter` | State | Which projects to get. The default is [Octokit.ItemStateFilter.Open](Octokit.ItemStateFilter#open). | 


## `ProjectsClient`

A client for GitHub's Repository Projects API.
```csharp
public class Octokit.ProjectsClient
    : ApiClient, IProjectsClient

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IProjectCardsClient` | Card | A client for GitHub's Project Cards API. | 
| `IProjectColumnsClient` | Column | A client for GitHub's Project Columns API. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Project>` | CreateForOrganization(`String` organization, `NewProject` newProject) | Creates a project for the specified organization. | 
| `Task<Project>` | CreateForRepository(`Int64` repositoryId, `NewProject` newProject) | Creates a project for this repository. | 
| `Task<Boolean>` | Delete(`Int32` id) | Deletes a project. | 
| `Task<Project>` | Get(`Int32` id) | Gets a single project for this repository. | 
| `Task<IReadOnlyList<Project>>` | GetAllForOrganization(`String` organization) | Get all projects for the specified organization. | 
| `Task<IReadOnlyList<Project>>` | GetAllForOrganization(`String` organization, `ApiOptions` options) | Get all projects for the specified organization. | 
| `Task<IReadOnlyList<Project>>` | GetAllForOrganization(`String` organization, `ProjectRequest` request) | Get all projects for the specified organization. | 
| `Task<IReadOnlyList<Project>>` | GetAllForOrganization(`String` organization, `ProjectRequest` request, `ApiOptions` options) | Get all projects for the specified organization. | 
| `Task<IReadOnlyList<Project>>` | GetAllForRepository(`String` owner, `String` name) | Get all projects for this repository. | 
| `Task<IReadOnlyList<Project>>` | GetAllForRepository(`String` owner, `String` name, `ApiOptions` options) | Get all projects for this repository. | 
| `Task<IReadOnlyList<Project>>` | GetAllForRepository(`String` owner, `String` name, `ProjectRequest` request) | Get all projects for this repository. | 
| `Task<IReadOnlyList<Project>>` | GetAllForRepository(`String` owner, `String` name, `ProjectRequest` request, `ApiOptions` options) | Get all projects for this repository. | 
| `Task<IReadOnlyList<Project>>` | GetAllForRepository(`Int64` repositoryId) | Get all projects for this repository. | 
| `Task<IReadOnlyList<Project>>` | GetAllForRepository(`Int64` repositoryId, `ApiOptions` options) | Get all projects for this repository. | 
| `Task<IReadOnlyList<Project>>` | GetAllForRepository(`Int64` repositoryId, `ProjectRequest` request) | Get all projects for this repository. | 
| `Task<IReadOnlyList<Project>>` | GetAllForRepository(`Int64` repositoryId, `ProjectRequest` request, `ApiOptions` options) | Get all projects for this repository. | 
| `Task<Project>` | Update(`Int32` id, `ProjectUpdate` projectUpdate) | Updates a project for this repository. | 


## `ProjectUpdate`

```csharp
public class Octokit.ProjectUpdate

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Body | The new body of the project. | 
| `String` | DebuggerDisplay |  | 
| `String` | Name | The new name of the project. | 
| `Nullable<ItemState>` | State | The new state of the project. | 


## `PublicKey`

```csharp
public class Octokit.PublicKey

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `Int32` | Id |  | 
| `String` | Key |  | 
| `String` | Title |  | 
| `String` | Url |  | 


## `PublicRepositoryRequest`

Used as part of the request to retrieve all public repositories.
```csharp
public class Octokit.PublicRepositoryRequest
    : RequestParameters

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `Int64` | Since | Gets or sets the integer Id of the last Repository that you’ve seen. | 


## `PullRequest`

```csharp
public class Octokit.PullRequest

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Additions | Total number of additions contained in the pull request. | 
| `User` | Assignee | The user who is assigned the pull request. | 
| `IReadOnlyList<User>` | Assignees | The multiple users this pull request is assigned to. | 
| `GitReference` | Base | The BASE reference for the pull request. | 
| `String` | Body | The body (content) contained within the pull request. | 
| `Int32` | ChangedFiles | Total number of files changed in the pull request. | 
| `Nullable<DateTimeOffset>` | ClosedAt | When the pull request was closed. | 
| `Int32` | Comments | Total number of comments contained in the pull request. | 
| `Int32` | Commits | Total number of commits contained in the pull request. | 
| `DateTimeOffset` | CreatedAt | When the pull request was created. | 
| `String` | DebuggerDisplay |  | 
| `Int32` | Deletions | Total number of deletions contained in the pull request. | 
| `String` | DiffUrl | The URL for the pull request's diff (.diff) file. | 
| `Boolean` | Draft | Whether or not the pull request is in a draft state, and cannot be merged. | 
| `GitReference` | Head | The HEAD reference for the pull request. | 
| `String` | HtmlUrl | The URL for the pull request page. | 
| `Int64` | Id | The internal Id for this pull request (not the pull request number) | 
| `String` | IssueUrl | The URL for the specific pull request issue. | 
| `IReadOnlyList<Label>` | Labels |  | 
| `Boolean` | Locked | If the issue is locked or not | 
| `Nullable<Boolean>` | MaintainerCanModify | Whether maintainers of the base repository can push to the HEAD branch | 
| `Nullable<Boolean>` | Mergeable | Whether or not the pull request can be merged. | 
| `Nullable<StringEnum<MergeableState>>` | MergeableState | Provides extra information regarding the mergeability of the pull request. | 
| `String` | MergeCommitSha | The value of this field changes depending on the state of the pull request.  Not Merged - the hash of the test commit used to determine mergeability.  Merged with merge commit - the hash of said merge commit.  Merged via squashing - the hash of the squashed commit added to the base branch.  Merged via rebase - the hash of the commit that the base branch was updated to. | 
| `Boolean` | Merged | Whether or not the pull request has been merged. | 
| `Nullable<DateTimeOffset>` | MergedAt | When the pull request was merged. | 
| `User` | MergedBy | The user who merged the pull request. | 
| `Milestone` | Milestone | The milestone, if any, that this pull request is assigned to. | 
| `String` | NodeId | GraphQL Node Id | 
| `Int32` | Number | The pull request number. | 
| `String` | PatchUrl | The URL for the pull request's patch (.patch) file. | 
| `IReadOnlyList<User>` | RequestedReviewers | Users requested for review | 
| `IReadOnlyList<Team>` | RequestedTeams | Teams requested for review | 
| `StringEnum<ItemState>` | State | Whether the pull request is open or closed. The default is [Octokit.ItemState.Open](Octokit.ItemState#open). | 
| `String` | StatusesUrl | The URL for the pull request statuses. | 
| `String` | Title | Title of the pull request. | 
| `DateTimeOffset` | UpdatedAt | When the pull request was last updated. | 
| `String` | Url | The URL for this pull request. | 
| `User` | User | The user who created the pull request. | 


## `PullRequestCommentPayload`

```csharp
public class Octokit.PullRequestCommentPayload
    : ActivityPayload

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Action |  | 
| `PullRequestReviewComment` | Comment |  | 
| `PullRequest` | PullRequest |  | 


## `PullRequestCommit`

```csharp
public class Octokit.PullRequestCommit

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `User` | Author |  | 
| `String` | CommentsUrl |  | 
| `Commit` | Commit |  | 
| `User` | Committer |  | 
| `String` | DebuggerDisplay |  | 
| `String` | HtmlUrl |  | 
| `String` | NodeId | GraphQL Node Id | 
| `IReadOnlyList<GitReference>` | Parents |  | 
| `String` | Sha |  | 
| `String` | Url |  | 


## `PullRequestEventPayload`

```csharp
public class Octokit.PullRequestEventPayload
    : ActivityPayload

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Action |  | 
| `Int32` | Number |  | 
| `PullRequest` | PullRequest |  | 


## `PullRequestFile`

```csharp
public class Octokit.PullRequestFile

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Additions |  | 
| `String` | BlobUrl |  | 
| `Int32` | Changes |  | 
| `String` | ContentsUrl |  | 
| `String` | DebuggerDisplay |  | 
| `Int32` | Deletions |  | 
| `String` | FileName |  | 
| `String` | Patch |  | 
| `String` | PreviousFileName |  | 
| `String` | RawUrl |  | 
| `String` | Sha |  | 
| `String` | Status |  | 


## `PullRequestMerge`

Represents the response from an attempt to merge a pull request.
```csharp
public class Octokit.PullRequestMerge

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `Boolean` | Merged | True if merged successfully, otherwise false. | 
| `String` | Message | The message that will be used for the merge commit. | 
| `String` | Sha | The sha reference of the commit. | 


## `PullRequestMergeMethod`

Method to use when merging a PR
```csharp
public enum Octokit.PullRequestMergeMethod
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Merge | Create a merge commit | 
| `1` | Squash | Squash and merge | 
| `2` | Rebase | Rebase and merge | 


## `PullRequestMismatchException`

Represents an error that occurs when the specified SHA  doesn't match the current pull request's HEAD
```csharp
public class Octokit.PullRequestMismatchException
    : ApiException, ISerializable, _Exception

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Message |  | 


## `PullRequestNotMergeableException`

Represents an error that occurs when the pull request is in an  unmergeable state
```csharp
public class Octokit.PullRequestNotMergeableException
    : ApiException, ISerializable, _Exception

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Message |  | 


## `PullRequestRequest`

Used to filter requests for lists of pull requests.
```csharp
public class Octokit.PullRequestRequest
    : RequestParameters

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Base | Filter pulls by base branch name. | 
| `String` | DebuggerDisplay |  | 
| `String` | Head | Filter pulls by head user and branch name in the format of "user:ref-name". | 
| `SortDirection` | SortDirection | What direction to sort the pull requests. | 
| `PullRequestSort` | SortProperty | What property to sort pull requests by. | 
| `ItemStateFilter` | State | Which PullRequests to get. The default is [Octokit.ItemStateFilter.Open](Octokit.ItemStateFilter#open) | 


## `PullRequestReview`

```csharp
public class Octokit.PullRequestReview

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `StringEnum<AuthorAssociation>` | AuthorAssociation | The comment author association with repository. | 
| `String` | Body | The text of the review. | 
| `String` | CommitId | The commit Id the review is associated with. | 
| `String` | DebuggerDisplay |  | 
| `String` | HtmlUrl | The URL for this review on Github.com | 
| `Int64` | Id | The review Id. | 
| `String` | NodeId | GraphQL Node Id | 
| `String` | PullRequestUrl | The URL for the pull request via the API. | 
| `StringEnum<PullRequestReviewState>` | State | The state of the review | 
| `DateTimeOffset` | SubmittedAt | The time the review was submitted | 
| `User` | User | The user that created the review. | 


## `PullRequestReviewComment`

```csharp
public class Octokit.PullRequestReviewComment

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `StringEnum<AuthorAssociation>` | AuthorAssociation | The comment author association with repository. | 
| `String` | Body | The text of the comment. | 
| `String` | CommitId | The commit Id the comment is associated with. | 
| `DateTimeOffset` | CreatedAt | The date the comment was created. | 
| `String` | DebuggerDisplay |  | 
| `String` | DiffHunk | The diff hunk the comment is about. | 
| `String` | HtmlUrl | The URL for this comment on Github.com | 
| `Int32` | Id | The comment Id. | 
| `Nullable<Int32>` | InReplyToId | The Id of the comment this comment replys to. | 
| `String` | NodeId | GraphQL Node Id | 
| `String` | OriginalCommitId | The original commit Id the comment is associated with. | 
| `Nullable<Int32>` | OriginalPosition | The comment original position. | 
| `String` | Path | The relative path of the file the comment is about. | 
| `Nullable<Int32>` | Position | The line index in the diff. | 
| `Nullable<Int32>` | PullRequestReviewId | The Id of the pull request this comment belongs to. | 
| `String` | PullRequestUrl | The URL for the pull request via the API. | 
| `ReactionSummary` | Reactions | The reaction summary for this comment. | 
| `DateTimeOffset` | UpdatedAt | The date the comment was last updated. | 
| `String` | Url | URL of the comment via the API. | 
| `User` | User | The user that created the comment. | 


## `PullRequestReviewCommentCreate`

Used to create a pull request review comment.
```csharp
public class Octokit.PullRequestReviewCommentCreate
    : RequestParameters

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Body | The text of the comment. | 
| `String` | CommitId | The SHA of the commit to comment on. | 
| `String` | DebuggerDisplay |  | 
| `String` | Path | The relative path of the file to comment on. | 
| `Int32` | Position | The line index in the diff to comment on. | 


## `PullRequestReviewCommentEdit`

Used to edit a pull request review comment
```csharp
public class Octokit.PullRequestReviewCommentEdit
    : RequestParameters

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Body | The new text of the comment. | 
| `String` | DebuggerDisplay |  | 


## `PullRequestReviewCommentReactionsClient`

A client for GitHub's Reactions API.
```csharp
public class Octokit.PullRequestReviewCommentReactionsClient
    : ApiClient, IPullRequestReviewCommentReactionsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Reaction>` | Create(`String` owner, `String` name, `Int32` number, `NewReaction` reaction) | Creates a reaction for a specified Pull Request Review Comment. | 
| `Task<Reaction>` | Create(`Int64` repositoryId, `Int32` number, `NewReaction` reaction) | Creates a reaction for a specified Pull Request Review Comment. | 
| `Task<IReadOnlyList<Reaction>>` | GetAll(`String` owner, `String` name, `Int32` number) | Get all reactions for a specified Pull Request Review Comment. | 
| `Task<IReadOnlyList<Reaction>>` | GetAll(`String` owner, `String` name, `Int32` number, `ApiOptions` options) | Get all reactions for a specified Pull Request Review Comment. | 
| `Task<IReadOnlyList<Reaction>>` | GetAll(`Int64` repositoryId, `Int32` number) | Get all reactions for a specified Pull Request Review Comment. | 
| `Task<IReadOnlyList<Reaction>>` | GetAll(`Int64` repositoryId, `Int32` number, `ApiOptions` options) | Get all reactions for a specified Pull Request Review Comment. | 


## `PullRequestReviewCommentReplyCreate`

Used to create a reply to a pull request review comment.
```csharp
public class Octokit.PullRequestReviewCommentReplyCreate
    : RequestParameters

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Body | The text of the comment. | 
| `String` | DebuggerDisplay |  | 
| `Int32` | InReplyTo | The comment Id to reply to. | 


## `PullRequestReviewCommentRequest`

Used to filter pull request review comments.
```csharp
public class Octokit.PullRequestReviewCommentRequest
    : RequestParameters

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `SortDirection` | Direction | Can be either asc or desc. Default: asc. | 
| `Nullable<DateTimeOffset>` | Since | Only comments updated at or after this time are returned. This is a timestamp in ISO 8601 format: YYYY-MM-DDTHH:MM:SSZ. | 
| `PullRequestReviewCommentSort` | Sort | Can be either created or updated. Default: created. | 


## `PullRequestReviewCommentsClient`

A client for GitHub's Pull Request Review Comments API.
```csharp
public class Octokit.PullRequestReviewCommentsClient
    : ApiClient, IPullRequestReviewCommentsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<PullRequestReviewComment>` | Create(`String` owner, `String` name, `Int32` number, `PullRequestReviewCommentCreate` comment) | Creates a comment on a pull request review. | 
| `Task<PullRequestReviewComment>` | Create(`Int64` repositoryId, `Int32` number, `PullRequestReviewCommentCreate` comment) | Creates a comment on a pull request review. | 
| `Task<PullRequestReviewComment>` | CreateReply(`String` owner, `String` name, `Int32` number, `PullRequestReviewCommentReplyCreate` comment) | Creates a comment on a pull request review as a reply to another comment. | 
| `Task<PullRequestReviewComment>` | CreateReply(`Int64` repositoryId, `Int32` number, `PullRequestReviewCommentReplyCreate` comment) | Creates a comment on a pull request review as a reply to another comment. | 
| `Task` | Delete(`String` owner, `String` name, `Int32` number) | Deletes a comment on a pull request review. | 
| `Task` | Delete(`Int64` repositoryId, `Int32` number) | Deletes a comment on a pull request review. | 
| `Task<PullRequestReviewComment>` | Edit(`String` owner, `String` name, `Int32` number, `PullRequestReviewCommentEdit` comment) | Edits a comment on a pull request review. | 
| `Task<PullRequestReviewComment>` | Edit(`Int64` repositoryId, `Int32` number, `PullRequestReviewCommentEdit` comment) | Edits a comment on a pull request review. | 
| `Task<IReadOnlyList<PullRequestReviewComment>>` | GetAll(`String` owner, `String` name, `Int32` number) | Gets review comments for a specified pull request. | 
| `Task<IReadOnlyList<PullRequestReviewComment>>` | GetAll(`Int64` repositoryId, `Int32` number) | Gets review comments for a specified pull request. | 
| `Task<IReadOnlyList<PullRequestReviewComment>>` | GetAll(`String` owner, `String` name, `Int32` number, `ApiOptions` options) | Gets review comments for a specified pull request. | 
| `Task<IReadOnlyList<PullRequestReviewComment>>` | GetAll(`Int64` repositoryId, `Int32` number, `ApiOptions` options) | Gets review comments for a specified pull request. | 
| `Task<IReadOnlyList<PullRequestReviewComment>>` | GetAllForRepository(`String` owner, `String` name) | Gets a list of the pull request review comments in a specified repository. | 
| `Task<IReadOnlyList<PullRequestReviewComment>>` | GetAllForRepository(`Int64` repositoryId) | Gets a list of the pull request review comments in a specified repository. | 
| `Task<IReadOnlyList<PullRequestReviewComment>>` | GetAllForRepository(`String` owner, `String` name, `ApiOptions` options) | Gets a list of the pull request review comments in a specified repository. | 
| `Task<IReadOnlyList<PullRequestReviewComment>>` | GetAllForRepository(`Int64` repositoryId, `ApiOptions` options) | Gets a list of the pull request review comments in a specified repository. | 
| `Task<IReadOnlyList<PullRequestReviewComment>>` | GetAllForRepository(`String` owner, `String` name, `PullRequestReviewCommentRequest` request) | Gets a list of the pull request review comments in a specified repository. | 
| `Task<IReadOnlyList<PullRequestReviewComment>>` | GetAllForRepository(`Int64` repositoryId, `PullRequestReviewCommentRequest` request) | Gets a list of the pull request review comments in a specified repository. | 
| `Task<IReadOnlyList<PullRequestReviewComment>>` | GetAllForRepository(`String` owner, `String` name, `PullRequestReviewCommentRequest` request, `ApiOptions` options) | Gets a list of the pull request review comments in a specified repository. | 
| `Task<IReadOnlyList<PullRequestReviewComment>>` | GetAllForRepository(`Int64` repositoryId, `PullRequestReviewCommentRequest` request, `ApiOptions` options) | Gets a list of the pull request review comments in a specified repository. | 
| `Task<PullRequestReviewComment>` | GetComment(`String` owner, `String` name, `Int32` number) | Gets a single pull request review comment by number. | 
| `Task<PullRequestReviewComment>` | GetComment(`Int64` repositoryId, `Int32` number) | Gets a single pull request review comment by number. | 


## `PullRequestReviewCommentSort`

```csharp
public enum Octokit.PullRequestReviewCommentSort
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Created | Sort by create date (default) | 
| `1` | Updated | Sort by the date of the last update | 


## `PullRequestReviewCreate`

Used to create a pull request review
```csharp
public class Octokit.PullRequestReviewCreate
    : RequestParameters

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Body | The body of the review message | 
| `List<DraftPullRequestReviewComment>` | Comments | List of comments to include with this review | 
| `String` | CommitId | The Commit ID which the review is being created for. Default is the latest. | 
| `String` | DebuggerDisplay |  | 
| `Nullable<PullRequestReviewEvent>` | Event | The review event - Approve, Request Changes, Comment or leave blank (null) for Pending. | 


## `PullRequestReviewDismiss`

Used to dismiss a pull request review
```csharp
public class Octokit.PullRequestReviewDismiss
    : RequestParameters

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | Message | The message explaining why this review is being dismissed | 


## `PullRequestReviewEvent`

```csharp
public enum Octokit.PullRequestReviewEvent
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Approve | The review is approved | 
| `1` | RequestChanges | The review requests changes that must be addressed before merging | 
| `2` | Comment | The review provides comment without explicit approval | 


## `PullRequestReviewEventPayload`

```csharp
public class Octokit.PullRequestReviewEventPayload
    : ActivityPayload

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Action |  | 
| `PullRequest` | PullRequest |  | 
| `PullRequestReview` | Review |  | 


## `PullRequestReviewRequest`

Used to add and delete pull request review requests.
```csharp
public class Octokit.PullRequestReviewRequest

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `IReadOnlyList<String>` | Reviewers |  | 
| `IReadOnlyList<String>` | TeamReviewers |  | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `PullRequestReviewRequest` | ForReviewers(`IReadOnlyList<String>` reviewers) |  | 
| `PullRequestReviewRequest` | ForTeamReviewers(`IReadOnlyList<String>` teamReviewers) |  | 


## `PullRequestReviewRequestsClient`

A client for GitHub's Pull Request Review Requests API.
```csharp
public class Octokit.PullRequestReviewRequestsClient
    : ApiClient, IPullRequestReviewRequestsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<PullRequest>` | Create(`String` owner, `String` name, `Int32` number, `PullRequestReviewRequest` users) | Creates review requests on a pull request for specified users. | 
| `Task<PullRequest>` | Create(`Int64` repositoryId, `Int32` number, `PullRequestReviewRequest` users) | Creates review requests on a pull request for specified users. | 
| `Task` | Delete(`String` owner, `String` name, `Int32` number, `PullRequestReviewRequest` users) | Deletes review request for given users on a pull request. | 
| `Task` | Delete(`Int64` repositoryId, `Int32` number, `PullRequestReviewRequest` users) | Deletes review request for given users on a pull request. | 
| `Task<RequestedReviews>` | Get(`String` owner, `String` name, `Int32` number) | Gets review requests for a specified pull request. | 
| `Task<RequestedReviews>` | Get(`Int64` repositoryId, `Int32` number) | Gets review requests for a specified pull request. | 


## `PullRequestReviewsClient`

A client for GitHub's Pull Request Review API.
```csharp
public class Octokit.PullRequestReviewsClient
    : ApiClient, IPullRequestReviewsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<PullRequestReview>` | Create(`String` owner, `String` name, `Int32` number, `PullRequestReviewCreate` review) | Creates a review. | 
| `Task<PullRequestReview>` | Create(`Int64` repositoryId, `Int32` number, `PullRequestReviewCreate` review) | Creates a review. | 
| `Task` | Delete(`String` owner, `String` name, `Int32` number, `Int64` reviewId) | Deletes a pull request review. | 
| `Task` | Delete(`Int64` repositoryId, `Int32` number, `Int64` reviewId) | Deletes a pull request review. | 
| `Task<PullRequestReview>` | Dismiss(`String` owner, `String` name, `Int32` number, `Int64` reviewId, `PullRequestReviewDismiss` dismissMessage) | Dismisses a pull request review. | 
| `Task<PullRequestReview>` | Dismiss(`Int64` repositoryId, `Int32` number, `Int64` reviewId, `PullRequestReviewDismiss` dismissMessage) | Dismisses a pull request review. | 
| `Task<PullRequestReview>` | Get(`String` owner, `String` name, `Int32` number, `Int64` reviewId) | Gets a single pull request review by ID. | 
| `Task<PullRequestReview>` | Get(`Int64` repositoryId, `Int32` number, `Int64` reviewId) | Gets a single pull request review by ID. | 
| `Task<IReadOnlyList<PullRequestReview>>` | GetAll(`String` owner, `String` name, `Int32` number) | Gets reviews for a specified pull request. | 
| `Task<IReadOnlyList<PullRequestReview>>` | GetAll(`Int64` repositoryId, `Int32` number) | Gets reviews for a specified pull request. | 
| `Task<IReadOnlyList<PullRequestReview>>` | GetAll(`String` owner, `String` name, `Int32` number, `ApiOptions` options) | Gets reviews for a specified pull request. | 
| `Task<IReadOnlyList<PullRequestReview>>` | GetAll(`Int64` repositoryId, `Int32` number, `ApiOptions` options) | Gets reviews for a specified pull request. | 
| `Task<IReadOnlyList<PullRequestReviewComment>>` | GetAllComments(`String` owner, `String` name, `Int32` number, `Int64` reviewId) | Lists comments for a single review | 
| `Task<IReadOnlyList<PullRequestReviewComment>>` | GetAllComments(`Int64` repositoryId, `Int32` number, `Int64` reviewId) | Lists comments for a single review | 
| `Task<IReadOnlyList<PullRequestReviewComment>>` | GetAllComments(`String` owner, `String` name, `Int32` number, `Int64` reviewId, `ApiOptions` options) | Lists comments for a single review | 
| `Task<IReadOnlyList<PullRequestReviewComment>>` | GetAllComments(`Int64` repositoryId, `Int32` number, `Int64` reviewId, `ApiOptions` options) | Lists comments for a single review | 
| `Task<PullRequestReview>` | Submit(`String` owner, `String` name, `Int32` number, `Int64` reviewId, `PullRequestReviewSubmit` submitMessage) | Submits a pull request review. | 
| `Task<PullRequestReview>` | Submit(`Int64` repositoryId, `Int32` number, `Int64` reviewId, `PullRequestReviewSubmit` submitMessage) | Submits a pull request review. | 


## `PullRequestReviewState`

```csharp
public enum Octokit.PullRequestReviewState
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Approved |  | 
| `1` | ChangesRequested |  | 
| `2` | Commented |  | 
| `3` | Dismissed |  | 
| `4` | Pending |  | 


## `PullRequestReviewSubmit`

Used to submit a pending pull request review
```csharp
public class Octokit.PullRequestReviewSubmit
    : RequestParameters

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Body | The body of the review message | 
| `String` | DebuggerDisplay |  | 
| `PullRequestReviewEvent` | Event | The review event - Approve, Request Changes, Comment | 


## `PullRequestsClient`

A client for GitHub's Pull Requests API.
```csharp
public class Octokit.PullRequestsClient
    : ApiClient, IPullRequestsClient

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IPullRequestReviewsClient` | Review | Client for managing reviews. | 
| `IPullRequestReviewCommentsClient` | ReviewComment | Client for managing review comments. | 
| `IPullRequestReviewRequestsClient` | ReviewRequest | Client for managing review requests. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<IReadOnlyList<PullRequestCommit>>` | Commits(`String` owner, `String` name, `Int32` number) | Get the list of commits on a pull request. | 
| `Task<IReadOnlyList<PullRequestCommit>>` | Commits(`Int64` repositoryId, `Int32` number) | Get the list of commits on a pull request. | 
| `Task<PullRequest>` | Create(`String` owner, `String` name, `NewPullRequest` newPullRequest) | Create a pull request for the specified repository. | 
| `Task<PullRequest>` | Create(`Int64` repositoryId, `NewPullRequest` newPullRequest) | Create a pull request for the specified repository. | 
| `Task<IReadOnlyList<PullRequestFile>>` | Files(`String` owner, `String` name, `Int32` number) | Get the list of files on a pull request. | 
| `Task<IReadOnlyList<PullRequestFile>>` | Files(`Int64` repositoryId, `Int32` number) | Get the list of files on a pull request. | 
| `Task<PullRequest>` | Get(`String` owner, `String` name, `Int32` number) | Get a pull request by number. | 
| `Task<PullRequest>` | Get(`Int64` repositoryId, `Int32` number) | Get a pull request by number. | 
| `Task<IReadOnlyList<PullRequest>>` | GetAllForRepository(`String` owner, `String` name) | Get all open pull requests for the repository. | 
| `Task<IReadOnlyList<PullRequest>>` | GetAllForRepository(`Int64` repositoryId) | Get all open pull requests for the repository. | 
| `Task<IReadOnlyList<PullRequest>>` | GetAllForRepository(`String` owner, `String` name, `ApiOptions` options) | Get all open pull requests for the repository. | 
| `Task<IReadOnlyList<PullRequest>>` | GetAllForRepository(`Int64` repositoryId, `ApiOptions` options) | Get all open pull requests for the repository. | 
| `Task<IReadOnlyList<PullRequest>>` | GetAllForRepository(`String` owner, `String` name, `PullRequestRequest` request) | Get all open pull requests for the repository. | 
| `Task<IReadOnlyList<PullRequest>>` | GetAllForRepository(`Int64` repositoryId, `PullRequestRequest` request) | Get all open pull requests for the repository. | 
| `Task<IReadOnlyList<PullRequest>>` | GetAllForRepository(`String` owner, `String` name, `PullRequestRequest` request, `ApiOptions` options) | Get all open pull requests for the repository. | 
| `Task<IReadOnlyList<PullRequest>>` | GetAllForRepository(`Int64` repositoryId, `PullRequestRequest` request, `ApiOptions` options) | Get all open pull requests for the repository. | 
| `Task<PullRequestMerge>` | Merge(`String` owner, `String` name, `Int32` number, `MergePullRequest` mergePullRequest) | Merge a pull request. | 
| `Task<PullRequestMerge>` | Merge(`Int64` repositoryId, `Int32` number, `MergePullRequest` mergePullRequest) | Merge a pull request. | 
| `Task<Boolean>` | Merged(`String` owner, `String` name, `Int32` number) | Get the pull request merge status. | 
| `Task<Boolean>` | Merged(`Int64` repositoryId, `Int32` number) | Get the pull request merge status. | 
| `Task<PullRequest>` | Update(`String` owner, `String` name, `Int32` number, `PullRequestUpdate` pullRequestUpdate) | Create a pull request for the specified repository. | 
| `Task<PullRequest>` | Update(`Int64` repositoryId, `Int32` number, `PullRequestUpdate` pullRequestUpdate) | Create a pull request for the specified repository. | 


## `PullRequestSort`

```csharp
public enum Octokit.PullRequestSort
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Created | Sort by created date (default) | 
| `1` | Updated | Sort by last updated date | 
| `2` | Popularity | Sort by popularity (comment count) | 
| `3` | LongRunning | Sort by age (filtering by pulls updated in the last month) | 


## `PullRequestUpdate`

Used to update an existing pull request.
```csharp
public class Octokit.PullRequestUpdate

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Base | The base branch of the pull request. | 
| `String` | Body | The body for the pull request. Supports GFM. | 
| `String` | DebuggerDisplay |  | 
| `Nullable<Boolean>` | MaintainerCanModify | Whether maintainers of the base repository can push to the HEAD branch. | 
| `Nullable<ItemState>` | State | Whether the pull request is open or closed. The default is [Octokit.ItemState.Open](Octokit.ItemState#open). | 
| `String` | Title | Title of the pull request (required) | 


## `PunchCard`

```csharp
public class Octokit.PunchCard

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `IReadOnlyList<PunchCardPoint>` | PunchPoints | The raw punch card points | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | GetCommitCountFor(`DayOfWeek` dayOfWeek, `Int32` hourOfDay) | Gets the number of commits made on the specified day of the week  at the hour of the day, over the lifetime of this repository | 


## `PunchCardPoint`

```csharp
public class Octokit.PunchCardPoint

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | CommitCount |  | 
| `StringEnum<DayOfWeek>` | DayOfWeek |  | 
| `String` | DebuggerDisplay |  | 
| `Int32` | HourOfTheDay |  | 


## `PushEventPayload`

```csharp
public class Octokit.PushEventPayload
    : ActivityPayload

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IReadOnlyList<Commit>` | Commits |  | 
| `String` | Head |  | 
| `String` | Ref |  | 
| `Int32` | Size |  | 


## `PushWebhookCommit`

```csharp
public class Octokit.PushWebhookCommit

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IReadOnlyList<String>` | Added |  | 
| `Committer` | Author |  | 
| `Committer` | Committer |  | 
| `String` | DebuggerDisplay |  | 
| `Boolean` | Distinct |  | 
| `String` | Id |  | 
| `String` | Message |  | 
| `IReadOnlyList<String>` | Modified |  | 
| `IReadOnlyList<String>` | Removed |  | 
| `DateTimeOffset` | Timestamp |  | 
| `String` | TreeId |  | 
| `Uri` | Url |  | 


## `PushWebhookCommitter`

Represents the author or committer to a Git commit. This is the information stored in Git and should not be  confused with GitHub account information.
```csharp
public class Octokit.PushWebhookCommitter

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | Email | Gets the email of the author or committer. | 
| `String` | Name | Gets the name of the author or committer. | 
| `String` | Username | Gets the GitHub username associated with the commit | 


## `PushWebhookPayload`

```csharp
public class Octokit.PushWebhookPayload
    : ActivityPayload

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | After |  | 
| `String` | BaseRef |  | 
| `String` | Before |  | 
| `IReadOnlyList<PushWebhookCommit>` | Commits |  | 
| `String` | Compare |  | 
| `Boolean` | Created |  | 
| `Boolean` | Deleted |  | 
| `Boolean` | Forced |  | 
| `String` | Head |  | 
| `PushWebhookCommit` | HeadCommit |  | 
| `String` | Ref |  | 
| `Int32` | Size |  | 


## `Range`

Helper class in generating the range values for a qualifier e.g. In or Size qualifiers
```csharp
public class Octokit.Range

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ToString() |  | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Range` | GreaterThan(`Int32` size) | Helper class that build a [Octokit.Range](Octokit#range) with a GreaterThan comparator used for filtering results | 
| `Range` | GreaterThanOrEquals(`Int32` size) | Helper class that build a [Octokit.Range](Octokit#range) with a GreaterThanOrEqualTo comparator used for filtering results | 
| `Range` | LessThan(`Int32` size) | Helper class that build a [Octokit.Range](Octokit#range) with a LessThan comparator used for filtering results | 
| `Range` | LessThanOrEquals(`Int32` size) | Helper class that build a [Octokit.Range](Octokit#range) with a LessThanOrEqual comparator used for filtering results | 


## `RateLimit`

```csharp
public class Octokit.RateLimit
    : ISerializable

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `Int32` | Limit | The maximum number of requests that the consumer is permitted to make per hour. | 
| `Int32` | Remaining | The number of requests remaining in the current rate limit window. | 
| `DateTimeOffset` | Reset | The date and time at which the current rate limit window resets | 
| `Int64` | ResetAsUtcEpochSeconds | The date and time at which the current rate limit window resets - in UTC epoch seconds | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `RateLimit` | Clone() | Allows you to clone RateLimit | 
| `void` | GetObjectData(`SerializationInfo` info, `StreamingContext` context) |  | 


## `RateLimitExceededException`

Exception thrown when GitHub API Rate limits are exceeded.
```csharp
public class Octokit.RateLimitExceededException
    : ForbiddenException, ISerializable, _Exception

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Limit | The maximum number of requests that the consumer is permitted to make per hour. | 
| `String` | Message |  | 
| `Int32` | Remaining | The number of requests remaining in the current rate limit window. | 
| `DateTimeOffset` | Reset | The date and time at which the current rate limit window resets | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | GetObjectData(`SerializationInfo` info, `StreamingContext` context) |  | 
| `TimeSpan` | GetRetryAfterTimeSpan() | Calculates the time from now to wait until the next request can be  attempted. | 


## `Reaction`

```csharp
public class Octokit.Reaction

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `StringEnum<ReactionType>` | Content | The reaction type for this commit comment. | 
| `String` | DebuggerDisplay |  | 
| `Int32` | Id | The Id for this reaction. | 
| `String` | NodeId | GraphQL Node Id | 
| `User` | User | Information about the user. | 


## `ReactionsClient`

```csharp
public class Octokit.ReactionsClient
    : ApiClient, IReactionsClient

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `ICommitCommentReactionsClient` | CommitComment | Access GitHub's Reactions API for Commit Comments. | 
| `IIssueReactionsClient` | Issue | Access GitHub's Reactions API for Issues. | 
| `IIssueCommentReactionsClient` | IssueComment | Access GitHub's Reactions API for Issue Comments. | 
| `IPullRequestReviewCommentReactionsClient` | PullRequestReviewComment | Access GitHub's Reactions API for Pull Request Review Comments. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task` | Delete(`Int32` number) | Delete a reaction. | 


## `ReactionSummary`

```csharp
public class Octokit.ReactionSummary

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Confused |  | 
| `String` | DebuggerDisplay |  | 
| `Int32` | Heart |  | 
| `Int32` | Hooray |  | 
| `Int32` | Laugh |  | 
| `Int32` | Minus1 |  | 
| `Int32` | Plus1 |  | 
| `Int32` | TotalCount |  | 
| `String` | Url |  | 


## `ReactionType`

```csharp
public enum Octokit.ReactionType
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Plus1 |  | 
| `1` | Minus1 |  | 
| `2` | Laugh |  | 
| `3` | Confused |  | 
| `4` | Heart |  | 
| `5` | Hooray |  | 
| `6` | Rocket |  | 
| `7` | Eyes |  | 


## `Readme`

```csharp
public class Octokit.Readme

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Content |  | 
| `String` | DebuggerDisplay |  | 
| `String` | HtmlUrl |  | 
| `String` | Name |  | 
| `String` | Url |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<String>` | GetHtmlContent() |  | 


## `Reference`

```csharp
public class Octokit.Reference

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | NodeId | GraphQL Node Id | 
| `TagObject` | Object |  | 
| `String` | Ref |  | 
| `String` | Url |  | 


## `ReferencesClient`

A client for GitHub's References API.
```csharp
public class Octokit.ReferencesClient
    : ApiClient, IReferencesClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Reference>` | Create(`String` owner, `String` name, `NewReference` reference) | Creates a reference for a given repository | 
| `Task<Reference>` | Create(`Int64` repositoryId, `NewReference` reference) | Creates a reference for a given repository | 
| `Task` | Delete(`String` owner, `String` name, `String` reference) | Deletes a reference for a given repository by reference name | 
| `Task` | Delete(`Int64` repositoryId, `String` reference) | Deletes a reference for a given repository by reference name | 
| `Task<Reference>` | Get(`String` owner, `String` name, `String` reference) | Gets a reference for a given repository by reference name | 
| `Task<Reference>` | Get(`Int64` repositoryId, `String` reference) | Gets a reference for a given repository by reference name | 
| `Task<IReadOnlyList<Reference>>` | GetAll(`String` owner, `String` name) | Gets all references for a given repository | 
| `Task<IReadOnlyList<Reference>>` | GetAll(`String` owner, `String` name, `ApiOptions` options) | Gets all references for a given repository | 
| `Task<IReadOnlyList<Reference>>` | GetAll(`Int64` repositoryId) | Gets all references for a given repository | 
| `Task<IReadOnlyList<Reference>>` | GetAll(`Int64` repositoryId, `ApiOptions` options) | Gets all references for a given repository | 
| `Task<IReadOnlyList<Reference>>` | GetAllForSubNamespace(`String` owner, `String` name, `String` subNamespace) | Gets references for a given repository by sub-namespace, i.e. "tags" or "heads" | 
| `Task<IReadOnlyList<Reference>>` | GetAllForSubNamespace(`String` owner, `String` name, `String` subNamespace, `ApiOptions` options) | Gets references for a given repository by sub-namespace, i.e. "tags" or "heads" | 
| `Task<IReadOnlyList<Reference>>` | GetAllForSubNamespace(`Int64` repositoryId, `String` subNamespace) | Gets references for a given repository by sub-namespace, i.e. "tags" or "heads" | 
| `Task<IReadOnlyList<Reference>>` | GetAllForSubNamespace(`Int64` repositoryId, `String` subNamespace, `ApiOptions` options) | Gets references for a given repository by sub-namespace, i.e. "tags" or "heads" | 
| `Task<Reference>` | Update(`String` owner, `String` name, `String` reference, `ReferenceUpdate` referenceUpdate) | Updates a reference for a given repository by reference name | 
| `Task<Reference>` | Update(`Int64` repositoryId, `String` reference, `ReferenceUpdate` referenceUpdate) | Updates a reference for a given repository by reference name | 


## `ReferenceUpdate`

Upsed to update a Git reference.
```csharp
public class Octokit.ReferenceUpdate

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `Boolean` | Force | Indicates whether to force the update or to make sure the update is a fast-forward update. Leaving this  out or setting it to false will make sure you’re not overwriting work. | 
| `String` | Sha | The SHA1 value to set this reference to. | 


## `RefType`

Represents the type of object created or deleted
```csharp
public enum Octokit.RefType
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Repository | The object is of type repository | 
| `1` | Branch | The object is of type branch | 
| `2` | Tag | The object is of type tag | 


## `Release`

```csharp
public class Octokit.Release

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IReadOnlyList<ReleaseAsset>` | Assets |  | 
| `String` | AssetsUrl |  | 
| `Author` | Author |  | 
| `String` | Body |  | 
| `DateTimeOffset` | CreatedAt |  | 
| `String` | DebuggerDisplay |  | 
| `Boolean` | Draft |  | 
| `String` | HtmlUrl |  | 
| `Int32` | Id |  | 
| `String` | Name |  | 
| `String` | NodeId | GraphQL Node Id | 
| `Boolean` | Prerelease |  | 
| `Nullable<DateTimeOffset>` | PublishedAt |  | 
| `String` | TagName |  | 
| `String` | TarballUrl |  | 
| `String` | TargetCommitish |  | 
| `String` | UploadUrl |  | 
| `String` | Url |  | 
| `String` | ZipballUrl |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `ReleaseUpdate` | ToUpdate() |  | 


## `ReleaseAsset`

```csharp
public class Octokit.ReleaseAsset

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | BrowserDownloadUrl |  | 
| `String` | ContentType |  | 
| `DateTimeOffset` | CreatedAt |  | 
| `String` | DebuggerDisplay |  | 
| `Int32` | DownloadCount |  | 
| `Int32` | Id |  | 
| `String` | Label |  | 
| `String` | Name |  | 
| `String` | NodeId | GraphQL Node Id | 
| `Int32` | Size |  | 
| `String` | State |  | 
| `DateTimeOffset` | UpdatedAt |  | 
| `Author` | Uploader |  | 
| `String` | Url |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `ReleaseAssetUpdate` | ToUpdate() |  | 


## `ReleaseAssetUpdate`

Used to update a release asset.
```csharp
public class Octokit.ReleaseAssetUpdate

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | Label | An alternate description of the asset.  Used in place of the filename. | 
| `String` | Name | The file name of the asset.  This field is required. | 


## `ReleaseAssetUpload`

Used to upload a release asset.
```csharp
public class Octokit.ReleaseAssetUpload

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ContentType | Gets or sets the type of the content. | 
| `String` | DebuggerDisplay |  | 
| `String` | FileName | Gets or sets the name of the file. | 
| `Stream` | RawData | Gets or sets the raw data. | 
| `Nullable<TimeSpan>` | Timeout | Gets or sets the timeout. | 


## `ReleaseEventPayload`

```csharp
public class Octokit.ReleaseEventPayload
    : ActivityPayload

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Action |  | 
| `Release` | Release |  | 


## `ReleasesClient`

A client for GitHub's Releases API.
```csharp
public class Octokit.ReleasesClient
    : ApiClient, IReleasesClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Release>` | Create(`String` owner, `String` name, `NewRelease` data) | Creates a new [Octokit.Release](Octokit#release) for the specified repository. | 
| `Task<Release>` | Create(`Int64` repositoryId, `NewRelease` data) | Creates a new [Octokit.Release](Octokit#release) for the specified repository. | 
| `Task` | Delete(`String` owner, `String` name, `Int32` id) | Deletes an existing [Octokit.Release](Octokit#release) for the specified repository. | 
| `Task` | Delete(`Int64` repositoryId, `Int32` id) | Deletes an existing [Octokit.Release](Octokit#release) for the specified repository. | 
| `Task` | DeleteAsset(`String` owner, `String` name, `Int32` id) | Deletes the specified [Octokit.ReleaseAsset](Octokit#releaseasset) from the specified repository | 
| `Task` | DeleteAsset(`Int64` repositoryId, `Int32` id) | Deletes the specified [Octokit.ReleaseAsset](Octokit#releaseasset) from the specified repository | 
| `Task<Release>` | Edit(`String` owner, `String` name, `Int32` id, `ReleaseUpdate` data) | Edits an existing [Octokit.Release](Octokit#release) for the specified repository. | 
| `Task<Release>` | Edit(`Int64` repositoryId, `Int32` id, `ReleaseUpdate` data) | Edits an existing [Octokit.Release](Octokit#release) for the specified repository. | 
| `Task<ReleaseAsset>` | EditAsset(`String` owner, `String` name, `Int32` assetId, `ReleaseAssetUpdate` data) | Edits the [Octokit.ReleaseAsset](Octokit#releaseasset) for the specified release of the specified repository. | 
| `Task<ReleaseAsset>` | EditAsset(`Int64` repositoryId, `Int32` assetId, `ReleaseAssetUpdate` data) | Edits the [Octokit.ReleaseAsset](Octokit#releaseasset) for the specified release of the specified repository. | 
| `Task<Release>` | Get(`String` owner, `String` name, `Int32` id) | Gets a single [Octokit.Release](Octokit#release) for the specified repository. | 
| `Task<Release>` | Get(`String` owner, `String` name, `String` tag) | Gets a single [Octokit.Release](Octokit#release) for the specified repository. | 
| `Task<Release>` | Get(`Int64` repositoryId, `Int32` id) | Gets a single [Octokit.Release](Octokit#release) for the specified repository. | 
| `Task<Release>` | Get(`Int64` repositoryId, `String` tag) | Gets a single [Octokit.Release](Octokit#release) for the specified repository. | 
| `Task<IReadOnlyList<Release>>` | GetAll(`String` owner, `String` name) | Gets all [Octokit.Release](Octokit#release)s for the specified repository. | 
| `Task<IReadOnlyList<Release>>` | GetAll(`Int64` repositoryId) | Gets all [Octokit.Release](Octokit#release)s for the specified repository. | 
| `Task<IReadOnlyList<Release>>` | GetAll(`String` owner, `String` name, `ApiOptions` options) | Gets all [Octokit.Release](Octokit#release)s for the specified repository. | 
| `Task<IReadOnlyList<Release>>` | GetAll(`Int64` repositoryId, `ApiOptions` options) | Gets all [Octokit.Release](Octokit#release)s for the specified repository. | 
| `Task<IReadOnlyList<ReleaseAsset>>` | GetAllAssets(`String` owner, `String` name, `Int32` id) | Gets all [Octokit.ReleaseAsset](Octokit#releaseasset) for the specified release of the specified repository. | 
| `Task<IReadOnlyList<ReleaseAsset>>` | GetAllAssets(`Int64` repositoryId, `Int32` id) | Gets all [Octokit.ReleaseAsset](Octokit#releaseasset) for the specified release of the specified repository. | 
| `Task<IReadOnlyList<ReleaseAsset>>` | GetAllAssets(`String` owner, `String` name, `Int32` id, `ApiOptions` options) | Gets all [Octokit.ReleaseAsset](Octokit#releaseasset) for the specified release of the specified repository. | 
| `Task<IReadOnlyList<ReleaseAsset>>` | GetAllAssets(`Int64` repositoryId, `Int32` id, `ApiOptions` options) | Gets all [Octokit.ReleaseAsset](Octokit#releaseasset) for the specified release of the specified repository. | 
| `Task<ReleaseAsset>` | GetAsset(`String` owner, `String` name, `Int32` assetId) | Gets the specified [Octokit.ReleaseAsset](Octokit#releaseasset) for the specified release of the specified repository. | 
| `Task<ReleaseAsset>` | GetAsset(`Int64` repositoryId, `Int32` assetId) | Gets the specified [Octokit.ReleaseAsset](Octokit#releaseasset) for the specified release of the specified repository. | 
| `Task<Release>` | GetLatest(`String` owner, `String` name) | Gets the latest [Octokit.Release](Octokit#release) for the specified repository. | 
| `Task<Release>` | GetLatest(`Int64` repositoryId) | Gets the latest [Octokit.Release](Octokit#release) for the specified repository. | 
| `Task<ReleaseAsset>` | UploadAsset(`Release` release, `ReleaseAssetUpload` data, `CancellationToken` cancellationToken = null) | Uploads a [Octokit.ReleaseAsset](Octokit#releaseasset) for the specified release. | 


## `ReleaseUpdate`

Used to update a release.
```csharp
public class Octokit.ReleaseUpdate

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Body | Gets or sets the text describing the contents of the tag. | 
| `String` | DebuggerDisplay |  | 
| `Nullable<Boolean>` | Draft | Gets or sets a value indicating whether this [Octokit.NewRelease](Octokit#newrelease) is a draft (unpublished).  Default: false | 
| `String` | Name | Gets or sets the name of the release. | 
| `Nullable<Boolean>` | Prerelease | Gets or sets a value indicating whether this [Octokit.NewRelease](Octokit#newrelease) is prerelease. | 
| `String` | TagName | Gets the name of the tag. | 
| `String` | TargetCommitish | Specifies the commitish value that determines where the Git tag is created from. Can be any branch or  commit SHA. Unused if the Git tag already exists. Default: the repository s default branch  (usually master). | 


## `RenameInfo`

```csharp
public class Octokit.RenameInfo

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | From |  | 
| `String` | To |  | 


## `RepoCollaboratorsClient`

A client for GitHub's Collaborators on a Repository.
```csharp
public class Octokit.RepoCollaboratorsClient
    : ApiClient, IRepoCollaboratorsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task` | Add(`String` owner, `String` name, `String` user) | Adds a new collaborator to the repository. | 
| `Task<Boolean>` | Add(`String` owner, `String` name, `String` user, `CollaboratorRequest` permission) | Adds a new collaborator to the repository. | 
| `Task` | Add(`Int64` repositoryId, `String` user) | Adds a new collaborator to the repository. | 
| `Task<Boolean>` | Add(`Int64` repositoryId, `String` user, `CollaboratorRequest` permission) | Adds a new collaborator to the repository. | 
| `Task` | Delete(`String` owner, `String` name, `String` user) | Deletes a collaborator from the repository. | 
| `Task` | Delete(`Int64` repositoryId, `String` user) | Deletes a collaborator from the repository. | 
| `Task<IReadOnlyList<User>>` | GetAll(`String` owner, `String` name) | Gets all the collaborators on a repository. | 
| `Task<IReadOnlyList<User>>` | GetAll(`Int64` repositoryId) | Gets all the collaborators on a repository. | 
| `Task<IReadOnlyList<User>>` | GetAll(`String` owner, `String` name, `ApiOptions` options) | Gets all the collaborators on a repository. | 
| `Task<IReadOnlyList<User>>` | GetAll(`Int64` repositoryId, `ApiOptions` options) | Gets all the collaborators on a repository. | 
| `Task<IReadOnlyList<User>>` | GetAll(`String` owner, `String` name, `RepositoryCollaboratorListRequest` request) | Gets all the collaborators on a repository. | 
| `Task<IReadOnlyList<User>>` | GetAll(`Int64` repositoryId, `RepositoryCollaboratorListRequest` request) | Gets all the collaborators on a repository. | 
| `Task<IReadOnlyList<User>>` | GetAll(`String` owner, `String` name, `RepositoryCollaboratorListRequest` request, `ApiOptions` options) | Gets all the collaborators on a repository. | 
| `Task<IReadOnlyList<User>>` | GetAll(`Int64` repositoryId, `RepositoryCollaboratorListRequest` request, `ApiOptions` options) | Gets all the collaborators on a repository. | 
| `Task<RepositoryInvitation>` | Invite(`String` owner, `String` name, `String` user) | Invites a new collaborator to the repo | 
| `Task<RepositoryInvitation>` | Invite(`String` owner, `String` name, `String` user, `CollaboratorRequest` permission) | Invites a new collaborator to the repo | 
| `Task<RepositoryInvitation>` | Invite(`Int64` repositoryId, `String` user) | Invites a new collaborator to the repo | 
| `Task<RepositoryInvitation>` | Invite(`Int64` repositoryId, `String` user, `CollaboratorRequest` permission) | Invites a new collaborator to the repo | 
| `Task<Boolean>` | IsCollaborator(`String` owner, `String` name, `String` user) | Checks if a user is a collaborator on a repository. | 
| `Task<Boolean>` | IsCollaborator(`Int64` repositoryId, `String` user) | Checks if a user is a collaborator on a repository. | 
| `Task<CollaboratorPermission>` | ReviewPermission(`String` owner, `String` name, `String` user) | Review a user's permission level in a repository | 
| `Task<CollaboratorPermission>` | ReviewPermission(`Int64` repositoryId, `String` user) | Review a user's permission level in a repository | 


## `RepoSearchLicense`

Licenses than can be searched on GitHub  https://help.github.com/articles/searching-repositories#search-by-license
```csharp
public enum Octokit.RepoSearchLicense
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | AcademicFree_3_0 |  | 
| `1` | Apache_2_0 |  | 
| `2` | Artistic_2_0 |  | 
| `3` | BoostSoftware_1_0 |  | 
| `4` | BSD0Clause |  | 
| `5` | BSD2Clause |  | 
| `6` | BSD3Clause |  | 
| `7` | BSD3ClauseClear |  | 
| `8` | BSD4Clause |  | 
| `9` | CreativeCommons |  | 
| `10` | CreativeCommonsZero_1_0 |  | 
| `11` | CreativeCommonsAtrribution_4_0 |  | 
| `12` | CreativeCommonsAttributionShareAlike_4_0 |  | 
| `13` | CeCILL_2_1 |  | 
| `14` | DoWhatTheFYouWant |  | 
| `15` | EducationalCommunity_2_0 |  | 
| `16` | EclipsePublic_1_0 |  | 
| `17` | EclipsePublic_2_0 |  | 
| `18` | EuropeanUnionPublic_1_1 |  | 
| `19` | EuropeanUnionPublic_1_2 |  | 
| `20` | GNUAfferoGeneralPublic_3_0 |  | 
| `21` | GNUGeneralPublic |  | 
| `22` | GNUGeneralPublic_2_0 |  | 
| `23` | GNUGeneralPublic_3_0 |  | 
| `24` | GNULesserGeneralPublic |  | 
| `25` | GNULesserGeneralPublic_2_1 |  | 
| `26` | GNULesserGeneralPublic_3_0 |  | 
| `27` | ISC |  | 
| `28` | LatexProjectPublic |  | 
| `29` | MicrosoftPublic |  | 
| `30` | MicrosoftReciprocal |  | 
| `31` | MIT |  | 
| `32` | MozillaPublic_2_0 |  | 
| `33` | ODCOpenDatabase |  | 
| `34` | OpenSoftware_3_0 |  | 
| `35` | PostgreseSQL |  | 
| `36` | SILOpenFont |  | 
| `37` | UniversalPermissive |  | 
| `38` | NSCAOpenSource |  | 
| `39` | TheUnlicense |  | 
| `40` | Vim |  | 
| `41` | ZLib |  | 


## `RepoSearchSort`

sorting repositories by any of below  https://help.github.com/articles/searching-repositories#sorting
```csharp
public enum Octokit.RepoSearchSort
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Stars | search by number of stars | 
| `1` | Forks | search by number of forks | 
| `2` | Updated | search by last updated | 


## `RepositoriesClient`

A client for GitHub's Repositories API.
```csharp
public class Octokit.RepositoriesClient
    : ApiClient, IRepositoriesClient

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IRepositoryBranchesClient` | Branch | A client for GitHub's Repository Branches API. | 
| `IRepoCollaboratorsClient` | Collaborator | A client for GitHub's Repo Collaborators. | 
| `IRepositoryCommentsClient` | Comment | Client for managing commit comments in a repository. | 
| `IRepositoryCommitsClient` | Commit | Client for GitHub's Repository Commits API | 
| `IRepositoryContentsClient` | Content | Client for managing the contents of a repository. | 
| `IRepositoryDeployKeysClient` | DeployKeys | Client for managing deploy keys in a repository. | 
| `IDeploymentsClient` | Deployment | Client for GitHub's Repository Deployments API | 
| `IRepositoryForksClient` | Forks | A client for GitHub's Repository Forks API. | 
| `IRepositoryHooksClient` | Hooks | A client for GitHub's Repository Hooks API. | 
| `IRepositoryInvitationsClient` | Invitation | A client for GitHub's Repository Invitations API. | 
| `IMergingClient` | Merging | Client for GitHub's Repository Merging API | 
| `IRepositoryPagesClient` | Page | A client for GitHub's Repository Pages API. | 
| `IProjectsClient` | Project | Access GitHub's Repository Projects API | 
| `IPullRequestsClient` | PullRequest | Client for managing pull requests. | 
| `IReleasesClient` | Release | Access GitHub's Releases API. | 
| `IStatisticsClient` | Statistics | Client for GitHub's Repository Statistics API  Note that the GitHub API uses caching on these endpoints,  see <a href="https://developer.github.com/v3/repos/statistics/#a-word-about-caching">a word about caching</a> for more details. | 
| `ICommitStatusClient` | Status | A client for GitHub's Commit Status API. | 
| `IRepositoryTrafficClient` | Traffic | Access GitHub's Repository Traffic API | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Repository>` | Create(`NewRepository` newRepository) | Creates a new repository for the current user. | 
| `Task<Repository>` | Create(`String` organizationLogin, `NewRepository` newRepository) | Creates a new repository for the current user. | 
| `Task` | Delete(`String` owner, `String` name) | Deletes the specified repository. | 
| `Task` | Delete(`Int64` repositoryId) | Deletes the specified repository. | 
| `Task<Repository>` | Edit(`String` owner, `String` name, `RepositoryUpdate` update) | Updates the specified repository with the values given in `` | 
| `Task<Repository>` | Edit(`Int64` repositoryId, `RepositoryUpdate` update) | Updates the specified repository with the values given in `` | 
| `Task<Repository>` | Get(`String` owner, `String` name) | Gets the specified repository. | 
| `Task<Repository>` | Get(`Int64` repositoryId) | Gets the specified repository. | 
| `Task<IReadOnlyList<RepositoryContributor>>` | GetAllContributors(`String` owner, `String` name) | Gets all contributors for the specified repository. Does not include anonymous contributors. | 
| `Task<IReadOnlyList<RepositoryContributor>>` | GetAllContributors(`Int64` repositoryId) | Gets all contributors for the specified repository. Does not include anonymous contributors. | 
| `Task<IReadOnlyList<RepositoryContributor>>` | GetAllContributors(`String` owner, `String` name, `ApiOptions` options) | Gets all contributors for the specified repository. Does not include anonymous contributors. | 
| `Task<IReadOnlyList<RepositoryContributor>>` | GetAllContributors(`Int64` repositoryId, `ApiOptions` options) | Gets all contributors for the specified repository. Does not include anonymous contributors. | 
| `Task<IReadOnlyList<RepositoryContributor>>` | GetAllContributors(`String` owner, `String` name, `Boolean` includeAnonymous) | Gets all contributors for the specified repository. Does not include anonymous contributors. | 
| `Task<IReadOnlyList<RepositoryContributor>>` | GetAllContributors(`Int64` repositoryId, `Boolean` includeAnonymous) | Gets all contributors for the specified repository. Does not include anonymous contributors. | 
| `Task<IReadOnlyList<RepositoryContributor>>` | GetAllContributors(`String` owner, `String` name, `Boolean` includeAnonymous, `ApiOptions` options) | Gets all contributors for the specified repository. Does not include anonymous contributors. | 
| `Task<IReadOnlyList<RepositoryContributor>>` | GetAllContributors(`Int64` repositoryId, `Boolean` includeAnonymous, `ApiOptions` options) | Gets all contributors for the specified repository. Does not include anonymous contributors. | 
| `Task<IReadOnlyList<Repository>>` | GetAllForCurrent() | Gets all repositories owned by the current user. | 
| `Task<IReadOnlyList<Repository>>` | GetAllForCurrent(`ApiOptions` options) | Gets all repositories owned by the current user. | 
| `Task<IReadOnlyList<Repository>>` | GetAllForCurrent(`RepositoryRequest` request) | Gets all repositories owned by the current user. | 
| `Task<IReadOnlyList<Repository>>` | GetAllForCurrent(`RepositoryRequest` request, `ApiOptions` options) | Gets all repositories owned by the current user. | 
| `Task<IReadOnlyList<Repository>>` | GetAllForOrg(`String` organization) | Gets all repositories owned by the specified organization. | 
| `Task<IReadOnlyList<Repository>>` | GetAllForOrg(`String` organization, `ApiOptions` options) | Gets all repositories owned by the specified organization. | 
| `Task<IReadOnlyList<Repository>>` | GetAllForUser(`String` login) | Gets all repositories owned by the specified user. | 
| `Task<IReadOnlyList<Repository>>` | GetAllForUser(`String` login, `ApiOptions` options) | Gets all repositories owned by the specified user. | 
| `Task<IReadOnlyList<RepositoryLanguage>>` | GetAllLanguages(`String` owner, `String` name) | Gets all languages for the specified repository. | 
| `Task<IReadOnlyList<RepositoryLanguage>>` | GetAllLanguages(`Int64` repositoryId) | Gets all languages for the specified repository. | 
| `Task<IReadOnlyList<Repository>>` | GetAllPublic() | Gets all public repositories. | 
| `Task<IReadOnlyList<Repository>>` | GetAllPublic(`PublicRepositoryRequest` request) | Gets all public repositories. | 
| `Task<IReadOnlyList<RepositoryTag>>` | GetAllTags(`String` owner, `String` name) | Gets all tags for the specified repository. | 
| `Task<IReadOnlyList<RepositoryTag>>` | GetAllTags(`Int64` repositoryId) | Gets all tags for the specified repository. | 
| `Task<IReadOnlyList<RepositoryTag>>` | GetAllTags(`String` owner, `String` name, `ApiOptions` options) | Gets all tags for the specified repository. | 
| `Task<IReadOnlyList<RepositoryTag>>` | GetAllTags(`Int64` repositoryId, `ApiOptions` options) | Gets all tags for the specified repository. | 
| `Task<IReadOnlyList<Team>>` | GetAllTeams(`String` owner, `String` name) | Gets all teams for the specified repository. | 
| `Task<IReadOnlyList<Team>>` | GetAllTeams(`Int64` repositoryId) | Gets all teams for the specified repository. | 
| `Task<IReadOnlyList<Team>>` | GetAllTeams(`String` owner, `String` name, `ApiOptions` options) | Gets all teams for the specified repository. | 
| `Task<IReadOnlyList<Team>>` | GetAllTeams(`Int64` repositoryId, `ApiOptions` options) | Gets all teams for the specified repository. | 
| `Task<RepositoryContentLicense>` | GetLicenseContents(`String` owner, `String` name) | Get the contents of a repository's license | 
| `Task<RepositoryContentLicense>` | GetLicenseContents(`Int64` repositoryId) | Get the contents of a repository's license | 
| `Task<Repository>` | Transfer(`String` owner, `String` name, `RepositoryTransfer` repositoryTransfer) | Transfers the ownership of the specified repository. | 
| `Task<Repository>` | Transfer(`Int64` repositoryId, `RepositoryTransfer` repositoryTransfer) | Transfers the ownership of the specified repository. | 


## `RepositoriesResponse`

```csharp
public class Octokit.RepositoriesResponse

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `IReadOnlyList<Repository>` | Repositories | The retrieved check suites | 
| `Int32` | TotalCount | The total number of check suites that match the request filter | 


## `Repository`

```csharp
public class Octokit.Repository

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Nullable<Boolean>` | AllowMergeCommit |  | 
| `Nullable<Boolean>` | AllowRebaseMerge |  | 
| `Nullable<Boolean>` | AllowSquashMerge |  | 
| `Boolean` | Archived |  | 
| `String` | CloneUrl |  | 
| `DateTimeOffset` | CreatedAt |  | 
| `String` | DebuggerDisplay |  | 
| `String` | DefaultBranch |  | 
| `Nullable<Boolean>` | DeleteBranchOnMerge |  | 
| `String` | Description |  | 
| `Boolean` | Fork |  | 
| `Int32` | ForksCount |  | 
| `String` | FullName |  | 
| `String` | GitUrl |  | 
| `Boolean` | HasDownloads |  | 
| `Boolean` | HasIssues |  | 
| `Boolean` | HasPages |  | 
| `Boolean` | HasWiki |  | 
| `String` | Homepage |  | 
| `String` | HtmlUrl |  | 
| `Int64` | Id |  | 
| `Boolean` | IsTemplate |  | 
| `String` | Language |  | 
| `LicenseMetadata` | License |  | 
| `String` | MirrorUrl |  | 
| `String` | Name |  | 
| `String` | NodeId | GraphQL Node Id | 
| `Int32` | OpenIssuesCount |  | 
| `User` | Owner |  | 
| `Repository` | Parent |  | 
| `RepositoryPermissions` | Permissions |  | 
| `Boolean` | Private |  | 
| `Nullable<DateTimeOffset>` | PushedAt |  | 
| `Int64` | Size |  | 
| `Repository` | Source |  | 
| `String` | SshUrl |  | 
| `Int32` | StargazersCount |  | 
| `String` | SvnUrl |  | 
| `DateTimeOffset` | UpdatedAt |  | 
| `String` | Url |  | 
| `Nullable<RepositoryVisibility>` | Visibility |  | 
| `Int32` | WatchersCount |  | 


## `RepositoryAffiliation`

The properties that repositories can be affiliated by.
```csharp
public enum Octokit.RepositoryAffiliation
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Owner | Repositories that are owned by the authenticated user | 
| `1` | Collaborator | Repositories that the user has been added to as a collaborator. | 
| `2` | OrganizationMember | Repositories that the user has access to through being a member of an organization.  This includes every repository on every team that the user is on. | 
| `3` | OwnerAndCollaborator | Return repositories that are owned by authenticated user and added to as a collaborator. | 
| `4` | OwnerAndOrganizationMember | Return repositories that are owned by authenticated user or user is a organization member. | 
| `5` | CollaboratorAndOrganizationMember | Return repositories that user has been added as collaborator or user is a organization member. | 
| `6` | All | Returns all repositories where user is owner,collaborator or organization member. | 


## `RepositoryBranchesClient`

A client for GitHub's Repository Branches API.
```csharp
public class Octokit.RepositoryBranchesClient
    : ApiClient, IRepositoryBranchesClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<EnforceAdmins>` | AddAdminEnforcement(`String` owner, `String` name, `String` branch) | Add admin enforcement to protected branch | 
| `Task<EnforceAdmins>` | AddAdminEnforcement(`Int64` repositoryId, `String` branch) | Add admin enforcement to protected branch | 
| `Task<IReadOnlyList<Team>>` | AddProtectedBranchTeamRestrictions(`String` owner, `String` name, `String` branch, `BranchProtectionTeamCollection` teams) | Add team restrictions for the specified branch (applies only to Organization owned repositories) | 
| `Task<IReadOnlyList<Team>>` | AddProtectedBranchTeamRestrictions(`Int64` repositoryId, `String` branch, `BranchProtectionTeamCollection` teams) | Add team restrictions for the specified branch (applies only to Organization owned repositories) | 
| `Task<IReadOnlyList<User>>` | AddProtectedBranchUserRestrictions(`String` owner, `String` name, `String` branch, `BranchProtectionUserCollection` users) | Add user restrictions for the specified branch (applies only to Organization owned repositories) | 
| `Task<IReadOnlyList<User>>` | AddProtectedBranchUserRestrictions(`Int64` repositoryId, `String` branch, `BranchProtectionUserCollection` users) | Add user restrictions for the specified branch (applies only to Organization owned repositories) | 
| `Task<IReadOnlyList<String>>` | AddRequiredStatusChecksContexts(`String` owner, `String` name, `String` branch, `IReadOnlyList<String>` contexts) | Add the required status checks context for the specified branch | 
| `Task<IReadOnlyList<String>>` | AddRequiredStatusChecksContexts(`Int64` repositoryId, `String` branch, `IReadOnlyList<String>` contexts) | Add the required status checks context for the specified branch | 
| `Task<Boolean>` | DeleteBranchProtection(`String` owner, `String` name, `String` branch) | Remove the branch protection settings for the specified branch | 
| `Task<Boolean>` | DeleteBranchProtection(`Int64` repositoryId, `String` branch) | Remove the branch protection settings for the specified branch | 
| `Task<Boolean>` | DeleteProtectedBranchRestrictions(`String` owner, `String` name, `String` branch) | Remove restrictions for the specified branch (applies only to Organization owned repositories) | 
| `Task<Boolean>` | DeleteProtectedBranchRestrictions(`Int64` repositoryId, `String` branch) | Remove restrictions for the specified branch (applies only to Organization owned repositories) | 
| `Task<IReadOnlyList<Team>>` | DeleteProtectedBranchTeamRestrictions(`String` owner, `String` name, `String` branch, `BranchProtectionTeamCollection` teams) | Remove team restrictions for the specified branch (applies only to Organization owned repositories) | 
| `Task<IReadOnlyList<Team>>` | DeleteProtectedBranchTeamRestrictions(`Int64` repositoryId, `String` branch, `BranchProtectionTeamCollection` teams) | Remove team restrictions for the specified branch (applies only to Organization owned repositories) | 
| `Task<IReadOnlyList<User>>` | DeleteProtectedBranchUserRestrictions(`String` owner, `String` name, `String` branch, `BranchProtectionUserCollection` users) | Remove user restrictions for the specified branch (applies only to Organization owned repositories) | 
| `Task<IReadOnlyList<User>>` | DeleteProtectedBranchUserRestrictions(`Int64` repositoryId, `String` branch, `BranchProtectionUserCollection` users) | Remove user restrictions for the specified branch (applies only to Organization owned repositories) | 
| `Task<Boolean>` | DeleteRequiredStatusChecks(`String` owner, `String` name, `String` branch) | Remove required status checks for the specified branch | 
| `Task<Boolean>` | DeleteRequiredStatusChecks(`Int64` repositoryId, `String` branch) | Remove required status checks for the specified branch | 
| `Task<IReadOnlyList<String>>` | DeleteRequiredStatusChecksContexts(`String` owner, `String` name, `String` branch, `IReadOnlyList<String>` contexts) | Remove the required status checks context for the specified branch | 
| `Task<IReadOnlyList<String>>` | DeleteRequiredStatusChecksContexts(`Int64` repositoryId, `String` branch, `IReadOnlyList<String>` contexts) | Remove the required status checks context for the specified branch | 
| `Task<Branch>` | Get(`String` owner, `String` name, `String` branch) | Gets the specified branch. | 
| `Task<Branch>` | Get(`Int64` repositoryId, `String` branch) | Gets the specified branch. | 
| `Task<EnforceAdmins>` | GetAdminEnforcement(`String` owner, `String` name, `String` branch) | Get admin enforcement of protected branch | 
| `Task<EnforceAdmins>` | GetAdminEnforcement(`Int64` repositoryId, `String` branch) | Get admin enforcement of protected branch | 
| `Task<IReadOnlyList<Branch>>` | GetAll(`String` owner, `String` name) | Gets all the branches for the specified repository. | 
| `Task<IReadOnlyList<Branch>>` | GetAll(`Int64` repositoryId) | Gets all the branches for the specified repository. | 
| `Task<IReadOnlyList<Branch>>` | GetAll(`String` owner, `String` name, `ApiOptions` options) | Gets all the branches for the specified repository. | 
| `Task<IReadOnlyList<Branch>>` | GetAll(`Int64` repositoryId, `ApiOptions` options) | Gets all the branches for the specified repository. | 
| `Task<IReadOnlyList<Team>>` | GetAllProtectedBranchTeamRestrictions(`String` owner, `String` name, `String` branch) | Get team restrictions for the specified branch (applies only to Organization owned repositories) | 
| `Task<IReadOnlyList<Team>>` | GetAllProtectedBranchTeamRestrictions(`Int64` repositoryId, `String` branch) | Get team restrictions for the specified branch (applies only to Organization owned repositories) | 
| `Task<IReadOnlyList<User>>` | GetAllProtectedBranchUserRestrictions(`String` owner, `String` name, `String` branch) | Get user restrictions for the specified branch (applies only to Organization owned repositories) | 
| `Task<IReadOnlyList<User>>` | GetAllProtectedBranchUserRestrictions(`Int64` repositoryId, `String` branch) | Get user restrictions for the specified branch (applies only to Organization owned repositories) | 
| `Task<IReadOnlyList<String>>` | GetAllRequiredStatusChecksContexts(`String` owner, `String` name, `String` branch) | Get the required status checks contexts for the specified branch | 
| `Task<IReadOnlyList<String>>` | GetAllRequiredStatusChecksContexts(`Int64` repositoryId, `String` branch) | Get the required status checks contexts for the specified branch | 
| `Task<BranchProtectionSettings>` | GetBranchProtection(`String` owner, `String` name, `String` branch) | Get the branch protection settings for the specified branch | 
| `Task<BranchProtectionSettings>` | GetBranchProtection(`Int64` repositoryId, `String` branch) | Get the branch protection settings for the specified branch | 
| `Task<BranchProtectionPushRestrictions>` | GetProtectedBranchRestrictions(`String` owner, `String` name, `String` branch) | Get restrictions for the specified branch (applies only to Organization owned repositories) | 
| `Task<BranchProtectionPushRestrictions>` | GetProtectedBranchRestrictions(`Int64` repositoryId, `String` branch) | Get restrictions for the specified branch (applies only to Organization owned repositories) | 
| `Task<BranchProtectionRequiredStatusChecks>` | GetRequiredStatusChecks(`String` owner, `String` name, `String` branch) | Get the required status checks for the specified branch | 
| `Task<BranchProtectionRequiredStatusChecks>` | GetRequiredStatusChecks(`Int64` repositoryId, `String` branch) | Get the required status checks for the specified branch | 
| `Task<BranchProtectionRequiredReviews>` | GetReviewEnforcement(`String` owner, `String` name, `String` branch) | Get required pull request review enforcement of protected branch | 
| `Task<BranchProtectionRequiredReviews>` | GetReviewEnforcement(`Int64` repositoryId, `String` branch) | Get required pull request review enforcement of protected branch | 
| `Task<Boolean>` | RemoveAdminEnforcement(`String` owner, `String` name, `String` branch) | Remove admin enforcement on protected branch | 
| `Task<Boolean>` | RemoveAdminEnforcement(`Int64` repositoryId, `String` branch) | Remove admin enforcement on protected branch | 
| `Task<Boolean>` | RemoveReviewEnforcement(`String` owner, `String` name, `String` branch) | Remove required pull request review enforcement of protected branch | 
| `Task<Boolean>` | RemoveReviewEnforcement(`Int64` repositoryId, `String` branch) | Remove required pull request review enforcement of protected branch | 
| `Task<BranchProtectionSettings>` | UpdateBranchProtection(`String` owner, `String` name, `String` branch, `BranchProtectionSettingsUpdate` update) | Update the branch protection settings for the specified branch | 
| `Task<BranchProtectionSettings>` | UpdateBranchProtection(`Int64` repositoryId, `String` branch, `BranchProtectionSettingsUpdate` update) | Update the branch protection settings for the specified branch | 
| `Task<IReadOnlyList<Team>>` | UpdateProtectedBranchTeamRestrictions(`String` owner, `String` name, `String` branch, `BranchProtectionTeamCollection` teams) | Replace team restrictions for the specified branch (applies only to Organization owned repositories) | 
| `Task<IReadOnlyList<Team>>` | UpdateProtectedBranchTeamRestrictions(`Int64` repositoryId, `String` branch, `BranchProtectionTeamCollection` teams) | Replace team restrictions for the specified branch (applies only to Organization owned repositories) | 
| `Task<IReadOnlyList<User>>` | UpdateProtectedBranchUserRestrictions(`String` owner, `String` name, `String` branch, `BranchProtectionUserCollection` users) | Replace user restrictions for the specified branch (applies only to Organization owned repositories) | 
| `Task<IReadOnlyList<User>>` | UpdateProtectedBranchUserRestrictions(`Int64` repositoryId, `String` branch, `BranchProtectionUserCollection` users) | Replace user restrictions for the specified branch (applies only to Organization owned repositories) | 
| `Task<BranchProtectionRequiredStatusChecks>` | UpdateRequiredStatusChecks(`String` owner, `String` name, `String` branch, `BranchProtectionRequiredStatusChecksUpdate` update) | Replace required status checks for the specified branch | 
| `Task<BranchProtectionRequiredStatusChecks>` | UpdateRequiredStatusChecks(`Int64` repositoryId, `String` branch, `BranchProtectionRequiredStatusChecksUpdate` update) | Replace required status checks for the specified branch | 
| `Task<IReadOnlyList<String>>` | UpdateRequiredStatusChecksContexts(`String` owner, `String` name, `String` branch, `IReadOnlyList<String>` contexts) | Replace the required status checks contexts for the specified branch | 
| `Task<IReadOnlyList<String>>` | UpdateRequiredStatusChecksContexts(`Int64` repositoryId, `String` branch, `IReadOnlyList<String>` contexts) | Replace the required status checks contexts for the specified branch | 
| `Task<BranchProtectionRequiredReviews>` | UpdateReviewEnforcement(`String` owner, `String` name, `String` branch, `BranchProtectionRequiredReviewsUpdate` update) | Update required pull request review enforcement of protected branch | 
| `Task<BranchProtectionRequiredReviews>` | UpdateReviewEnforcement(`Int64` repositoryId, `String` branch, `BranchProtectionRequiredReviewsUpdate` update) | Update required pull request review enforcement of protected branch | 


## `RepositoryCollaboratorListRequest`

Used to request and filter a list of repository collaborators
```csharp
public class Octokit.RepositoryCollaboratorListRequest
    : RequestParameters

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `CollaboratorAffiliation` | Affiliation | Gets or sets the collaborator affiliation property. | 
| `String` | DebuggerDisplay |  | 


## `RepositoryCollection`

```csharp
public class Octokit.RepositoryCollection
    : Collection<String>, IList<String>, ICollection<String>, IEnumerable<String>, IEnumerable, IList, ICollection, IReadOnlyList<String>, IReadOnlyCollection<String>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Add(`String` owner, `String` name) |  | 
| `Boolean` | Contains(`String` owner, `String` name) |  | 
| `Boolean` | Remove(`String` owner, `String` name) |  | 


## `RepositoryCommentsClient`

A client for GitHub's Repository Comments API.
```csharp
public class Octokit.RepositoryCommentsClient
    : ApiClient, IRepositoryCommentsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<CommitComment>` | Create(`String` owner, `String` name, `String` sha, `NewCommitComment` newCommitComment) | Creates a new Commit Comment for a specified Commit. | 
| `Task<CommitComment>` | Create(`Int64` repositoryId, `String` sha, `NewCommitComment` newCommitComment) | Creates a new Commit Comment for a specified Commit. | 
| `Task` | Delete(`String` owner, `String` name, `Int32` number) | Deletes the specified Commit Comment | 
| `Task` | Delete(`Int64` repositoryId, `Int32` number) | Deletes the specified Commit Comment | 
| `Task<CommitComment>` | Get(`String` owner, `String` name, `Int32` number) | Gets a single Repository Comment by number. | 
| `Task<CommitComment>` | Get(`Int64` repositoryId, `Int32` number) | Gets a single Repository Comment by number. | 
| `Task<IReadOnlyList<CommitComment>>` | GetAllForCommit(`String` owner, `String` name, `String` sha) | Gets Commit Comments for a specified Commit. | 
| `Task<IReadOnlyList<CommitComment>>` | GetAllForCommit(`Int64` repositoryId, `String` sha) | Gets Commit Comments for a specified Commit. | 
| `Task<IReadOnlyList<CommitComment>>` | GetAllForCommit(`String` owner, `String` name, `String` sha, `ApiOptions` options) | Gets Commit Comments for a specified Commit. | 
| `Task<IReadOnlyList<CommitComment>>` | GetAllForCommit(`Int64` repositoryId, `String` sha, `ApiOptions` options) | Gets Commit Comments for a specified Commit. | 
| `Task<IReadOnlyList<CommitComment>>` | GetAllForRepository(`String` owner, `String` name) | Gets Commit Comments for a repository. | 
| `Task<IReadOnlyList<CommitComment>>` | GetAllForRepository(`Int64` repositoryId) | Gets Commit Comments for a repository. | 
| `Task<IReadOnlyList<CommitComment>>` | GetAllForRepository(`String` owner, `String` name, `ApiOptions` options) | Gets Commit Comments for a repository. | 
| `Task<IReadOnlyList<CommitComment>>` | GetAllForRepository(`Int64` repositoryId, `ApiOptions` options) | Gets Commit Comments for a repository. | 
| `Task<CommitComment>` | Update(`String` owner, `String` name, `Int32` number, `String` commentUpdate) | Updates a specified Commit Comment. | 
| `Task<CommitComment>` | Update(`Int64` repositoryId, `Int32` number, `String` commentUpdate) | Updates a specified Commit Comment. | 


## `RepositoryCommitsClient`

A client for GitHub's Repository Commits API.
```csharp
public class Octokit.RepositoryCommitsClient
    : ApiClient, IRepositoryCommitsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<CompareResult>` | Compare(`String` owner, `String` name, `String` base, `String` head) | Compare two references in a repository | 
| `Task<CompareResult>` | Compare(`Int64` repositoryId, `String` base, `String` head) | Compare two references in a repository | 
| `Task<GitHubCommit>` | Get(`String` owner, `String` name, `String` reference) | Gets a single commit for a given repository | 
| `Task<GitHubCommit>` | Get(`Int64` repositoryId, `String` reference) | Gets a single commit for a given repository | 
| `Task<IReadOnlyList<GitHubCommit>>` | GetAll(`String` owner, `String` name) | Gets all commits for a given repository | 
| `Task<IReadOnlyList<GitHubCommit>>` | GetAll(`Int64` repositoryId) | Gets all commits for a given repository | 
| `Task<IReadOnlyList<GitHubCommit>>` | GetAll(`String` owner, `String` name, `ApiOptions` options) | Gets all commits for a given repository | 
| `Task<IReadOnlyList<GitHubCommit>>` | GetAll(`Int64` repositoryId, `ApiOptions` options) | Gets all commits for a given repository | 
| `Task<IReadOnlyList<GitHubCommit>>` | GetAll(`String` owner, `String` name, `CommitRequest` request) | Gets all commits for a given repository | 
| `Task<IReadOnlyList<GitHubCommit>>` | GetAll(`Int64` repositoryId, `CommitRequest` request) | Gets all commits for a given repository | 
| `Task<IReadOnlyList<GitHubCommit>>` | GetAll(`String` owner, `String` name, `CommitRequest` request, `ApiOptions` options) | Gets all commits for a given repository | 
| `Task<IReadOnlyList<GitHubCommit>>` | GetAll(`Int64` repositoryId, `CommitRequest` request, `ApiOptions` options) | Gets all commits for a given repository | 
| `Task<String>` | GetSha1(`String` owner, `String` name, `String` reference) | Get the SHA-1 of a commit reference | 
| `Task<String>` | GetSha1(`Int64` repositoryId, `String` reference) | Get the SHA-1 of a commit reference | 


## `RepositoryContent`

Represents a piece of content in the repository. This could be a submodule, a symlink, a directory, or a file.  Look at the Type property to figure out which one it is.
```csharp
public class Octokit.RepositoryContent
    : RepositoryContentInfo

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Content | The unencoded content. Only access this if the content is expected to be text and not binary content. | 
| `String` | EncodedContent | The Base64 encoded content if this is a file. Otherwise it's null. | 
| `String` | Encoding | The encoding of the content if this is a file. Typically "base64". Otherwise it's null. | 
| `String` | SubmoduleGitUrl | The location of the submodule repository if this is a submodule. Otherwise it's null. | 
| `String` | Target | Path to the target file in the repository if this is a symlink. Otherwise it's null. | 


## `RepositoryContentChangeSet`

The response from the Repository Contents API. The API assumes a dynamic client type so we need  to model that.
```csharp
public class Octokit.RepositoryContentChangeSet

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Commit` | Commit | The commit information for the content change. | 
| `RepositoryContentInfo` | Content | The content of the response. | 
| `String` | DebuggerDisplay |  | 


## `RepositoryContentInfo`

Information about a file in a repository. It does not include the contents of the file.
```csharp
public class Octokit.RepositoryContentInfo

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | DownloadUrl | URL to the raw content | 
| `String` | GitUrl | The GIT URL to this content. | 
| `String` | HtmlUrl | The URL to view this content on GitHub. | 
| `String` | Name | Name of the content. | 
| `String` | Path | Path to this content. | 
| `String` | Sha | SHA of this content. | 
| `Int32` | Size | Size of the content. | 
| `StringEnum<ContentType>` | Type | The type of this content. It might be a File, Directory, Submodule, or Symlink | 
| `String` | Url | URL to this content | 


## `RepositoryContentLicense`

```csharp
public class Octokit.RepositoryContentLicense
    : RepositoryContentInfo

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `LicenseMetadata` | License | License information | 


## `RepositoryContentsClient`

Client for accessing contents of files within a repository as base64 encoded content.
```csharp
public class Octokit.RepositoryContentsClient
    : ApiClient, IRepositoryContentsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<RepositoryContentChangeSet>` | CreateFile(`String` owner, `String` name, `String` path, `CreateFileRequest` request) | Creates a commit that creates a new file in a repository. | 
| `Task<RepositoryContentChangeSet>` | CreateFile(`Int64` repositoryId, `String` path, `CreateFileRequest` request) | Creates a commit that creates a new file in a repository. | 
| `Task` | DeleteFile(`String` owner, `String` name, `String` path, `DeleteFileRequest` request) | Creates a commit that deletes a file in a repository. | 
| `Task` | DeleteFile(`Int64` repositoryId, `String` path, `DeleteFileRequest` request) | Creates a commit that deletes a file in a repository. | 
| `Task<IReadOnlyList<RepositoryContent>>` | GetAllContents(`String` owner, `String` name, `String` path) | Returns the contents of a file or directory in a repository. | 
| `Task<IReadOnlyList<RepositoryContent>>` | GetAllContents(`Int64` repositoryId, `String` path) | Returns the contents of a file or directory in a repository. | 
| `Task<IReadOnlyList<RepositoryContent>>` | GetAllContents(`String` owner, `String` name) | Returns the contents of a file or directory in a repository. | 
| `Task<IReadOnlyList<RepositoryContent>>` | GetAllContents(`Int64` repositoryId) | Returns the contents of a file or directory in a repository. | 
| `Task<IReadOnlyList<RepositoryContent>>` | GetAllContentsByRef(`String` owner, `String` name, `String` path, `String` reference) | Returns the contents of a file or directory in a repository. | 
| `Task<IReadOnlyList<RepositoryContent>>` | GetAllContentsByRef(`Int64` repositoryId, `String` path, `String` reference) | Returns the contents of a file or directory in a repository. | 
| `Task<IReadOnlyList<RepositoryContent>>` | GetAllContentsByRef(`String` owner, `String` name, `String` reference) | Returns the contents of a file or directory in a repository. | 
| `Task<IReadOnlyList<RepositoryContent>>` | GetAllContentsByRef(`Int64` repositoryId, `String` reference) | Returns the contents of a file or directory in a repository. | 
| `Task<Byte[]>` | GetArchive(`String` owner, `String` name) | Get an archive of a given repository's contents | 
| `Task<Byte[]>` | GetArchive(`Int64` repositoryId) | Get an archive of a given repository's contents | 
| `Task<Byte[]>` | GetArchive(`String` owner, `String` name, `ArchiveFormat` archiveFormat) | Get an archive of a given repository's contents | 
| `Task<Byte[]>` | GetArchive(`Int64` repositoryId, `ArchiveFormat` archiveFormat) | Get an archive of a given repository's contents | 
| `Task<Byte[]>` | GetArchive(`String` owner, `String` name, `ArchiveFormat` archiveFormat, `String` reference) | Get an archive of a given repository's contents | 
| `Task<Byte[]>` | GetArchive(`Int64` repositoryId, `ArchiveFormat` archiveFormat, `String` reference) | Get an archive of a given repository's contents | 
| `Task<Byte[]>` | GetArchive(`String` owner, `String` name, `ArchiveFormat` archiveFormat, `String` reference, `TimeSpan` timeout) | Get an archive of a given repository's contents | 
| `Task<Byte[]>` | GetArchive(`Int64` repositoryId, `ArchiveFormat` archiveFormat, `String` reference, `TimeSpan` timeout) | Get an archive of a given repository's contents | 
| `Task<Byte[]>` | GetRawContent(`String` owner, `String` name, `String` path) | Returns the raw content of the file at the given `` or <c>null</c> if the path is a directory. | 
| `Task<Byte[]>` | GetRawContentByRef(`String` owner, `String` name, `String` path, `String` reference) | Returns the raw content of the file at the given `` or <c>null</c> if the path is a directory. | 
| `Task<Readme>` | GetReadme(`String` owner, `String` name) | Gets the preferred README for the specified repository. | 
| `Task<Readme>` | GetReadme(`Int64` repositoryId) | Gets the preferred README for the specified repository. | 
| `Task<String>` | GetReadmeHtml(`String` owner, `String` name) | Gets the preferred README's HTML for the specified repository. | 
| `Task<String>` | GetReadmeHtml(`Int64` repositoryId) | Gets the preferred README's HTML for the specified repository. | 
| `Task<RepositoryContentChangeSet>` | UpdateFile(`String` owner, `String` name, `String` path, `UpdateFileRequest` request) | Creates a commit that updates the contents of a file in a repository. | 
| `Task<RepositoryContentChangeSet>` | UpdateFile(`Int64` repositoryId, `String` path, `UpdateFileRequest` request) | Creates a commit that updates the contents of a file in a repository. | 


## `RepositoryContributor`

Represents a users contributions on a GitHub repository.
```csharp
public class Octokit.RepositoryContributor
    : Author

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Contributions |  | 


## `RepositoryDeployKeysClient`

A client for GitHub's Repository Deploy Keys API.
```csharp
public class Octokit.RepositoryDeployKeysClient
    : ApiClient, IRepositoryDeployKeysClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<DeployKey>` | Create(`String` owner, `String` name, `NewDeployKey` newDeployKey) | Creates a new deploy key for a repository. | 
| `Task<DeployKey>` | Create(`Int64` repositoryId, `NewDeployKey` newDeployKey) | Creates a new deploy key for a repository. | 
| `Task` | Delete(`String` owner, `String` name, `Int32` number) | Deletes a deploy key from a repository. | 
| `Task` | Delete(`Int64` repositoryId, `Int32` number) | Deletes a deploy key from a repository. | 
| `Task<DeployKey>` | Get(`String` owner, `String` name, `Int32` number) | Get a single deploy key by number for a repository. | 
| `Task<DeployKey>` | Get(`Int64` repositoryId, `Int32` number) | Get a single deploy key by number for a repository. | 
| `Task<IReadOnlyList<DeployKey>>` | GetAll(`String` owner, `String` name) | Get all deploy keys for a repository. | 
| `Task<IReadOnlyList<DeployKey>>` | GetAll(`Int64` repositoryId) | Get all deploy keys for a repository. | 
| `Task<IReadOnlyList<DeployKey>>` | GetAll(`String` owner, `String` name, `ApiOptions` options) | Get all deploy keys for a repository. | 
| `Task<IReadOnlyList<DeployKey>>` | GetAll(`Int64` repositoryId, `ApiOptions` options) | Get all deploy keys for a repository. | 


## `RepositoryExistsException`

Exception thrown when creating a repository, but it already exists on the server.
```csharp
public class Octokit.RepositoryExistsException
    : ApiValidationException, ISerializable, _Exception

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Uri` | ExistingRepositoryWebUrl | The URL to the existing repository's web page on github.com (or enterprise instance). | 
| `String` | Message | A useful default error message. | 
| `String` | Organization | The login of the organization of the repository. | 
| `Boolean` | OwnerIsOrganization | True if the owner is an organization and not the user. | 
| `String` | RepositoryName | The Name of the repository that already exists. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | GetObjectData(`SerializationInfo` info, `StreamingContext` context) |  | 


## `RepositoryForksClient`

A client for GitHub's Repository Forks API.
```csharp
public class Octokit.RepositoryForksClient
    : ApiClient, IRepositoryForksClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Repository>` | Create(`String` owner, `String` name, `NewRepositoryFork` fork) | Creates a fork for a repository. Specify organization in the fork parameter to create for an organization. | 
| `Task<Repository>` | Create(`Int64` repositoryId, `NewRepositoryFork` fork) | Creates a fork for a repository. Specify organization in the fork parameter to create for an organization. | 
| `Task<IReadOnlyList<Repository>>` | GetAll(`String` owner, `String` name) | Gets the list of forks defined for a repository | 
| `Task<IReadOnlyList<Repository>>` | GetAll(`Int64` repositoryId) | Gets the list of forks defined for a repository | 
| `Task<IReadOnlyList<Repository>>` | GetAll(`String` owner, `String` name, `ApiOptions` options) | Gets the list of forks defined for a repository | 
| `Task<IReadOnlyList<Repository>>` | GetAll(`Int64` repositoryId, `ApiOptions` options) | Gets the list of forks defined for a repository | 
| `Task<IReadOnlyList<Repository>>` | GetAll(`String` owner, `String` name, `RepositoryForksListRequest` request) | Gets the list of forks defined for a repository | 
| `Task<IReadOnlyList<Repository>>` | GetAll(`Int64` repositoryId, `RepositoryForksListRequest` request) | Gets the list of forks defined for a repository | 
| `Task<IReadOnlyList<Repository>>` | GetAll(`String` owner, `String` name, `RepositoryForksListRequest` request, `ApiOptions` options) | Gets the list of forks defined for a repository | 
| `Task<IReadOnlyList<Repository>>` | GetAll(`Int64` repositoryId, `RepositoryForksListRequest` request, `ApiOptions` options) | Gets the list of forks defined for a repository | 


## `RepositoryForksListRequest`

Used to request and filter a list of repository forks.
```csharp
public class Octokit.RepositoryForksListRequest
    : RequestParameters

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `Sort` | Sort | Gets or sets the sort property. | 


## `RepositoryFormatException`

```csharp
public class Octokit.RepositoryFormatException
    : Exception, ISerializable, _Exception

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Message |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | GetObjectData(`SerializationInfo` info, `StreamingContext` context) |  | 


## `RepositoryHook`

```csharp
public class Octokit.RepositoryHook

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Active |  | 
| `IReadOnlyDictionary<String, String>` | Config |  | 
| `DateTimeOffset` | CreatedAt |  | 
| `String` | DebuggerDisplay |  | 
| `IReadOnlyList<String>` | Events |  | 
| `Int32` | Id |  | 
| `String` | Name |  | 
| `String` | PingUrl |  | 
| `String` | TestUrl |  | 
| `DateTimeOffset` | UpdatedAt |  | 
| `String` | Url |  | 


## `RepositoryHooksClient`

A client for GitHub's Repository Webhooks API.
```csharp
public class Octokit.RepositoryHooksClient
    : ApiClient, IRepositoryHooksClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<RepositoryHook>` | Create(`String` owner, `String` name, `NewRepositoryHook` hook) | Creates a hook for a repository | 
| `Task<RepositoryHook>` | Create(`Int64` repositoryId, `NewRepositoryHook` hook) | Creates a hook for a repository | 
| `Task` | Delete(`String` owner, `String` name, `Int32` hookId) | Deletes a hook for a repository | 
| `Task` | Delete(`Int64` repositoryId, `Int32` hookId) | Deletes a hook for a repository | 
| `Task<RepositoryHook>` | Edit(`String` owner, `String` name, `Int32` hookId, `EditRepositoryHook` hook) | Edits a hook for a repository | 
| `Task<RepositoryHook>` | Edit(`Int64` repositoryId, `Int32` hookId, `EditRepositoryHook` hook) | Edits a hook for a repository | 
| `Task<RepositoryHook>` | Get(`String` owner, `String` name, `Int32` hookId) | Gets a single hook by Id | 
| `Task<RepositoryHook>` | Get(`Int64` repositoryId, `Int32` hookId) | Gets a single hook by Id | 
| `Task<IReadOnlyList<RepositoryHook>>` | GetAll(`String` owner, `String` name) | Gets the list of hooks defined for a repository | 
| `Task<IReadOnlyList<RepositoryHook>>` | GetAll(`Int64` repositoryId) | Gets the list of hooks defined for a repository | 
| `Task<IReadOnlyList<RepositoryHook>>` | GetAll(`String` owner, `String` name, `ApiOptions` options) | Gets the list of hooks defined for a repository | 
| `Task<IReadOnlyList<RepositoryHook>>` | GetAll(`Int64` repositoryId, `ApiOptions` options) | Gets the list of hooks defined for a repository | 
| `Task` | Ping(`String` owner, `String` name, `Int32` hookId) | This will trigger a ping event to be sent to the hook. | 
| `Task` | Ping(`Int64` repositoryId, `Int32` hookId) | This will trigger a ping event to be sent to the hook. | 
| `Task` | Test(`String` owner, `String` name, `Int32` hookId) | Tests a hook for a repository | 
| `Task` | Test(`Int64` repositoryId, `Int32` hookId) | Tests a hook for a repository | 


## `RepositoryInvitation`

```csharp
public class Octokit.RepositoryInvitation

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `DateTimeOffset` | CreatedAt |  | 
| `String` | DebuggerDisplay |  | 
| `String` | HtmlUrl |  | 
| `Int32` | Id |  | 
| `User` | Invitee |  | 
| `User` | Inviter |  | 
| `String` | NodeId | GraphQL Node Id | 
| `StringEnum<InvitationPermissionType>` | Permissions |  | 
| `Repository` | Repository |  | 
| `String` | Url |  | 


## `RepositoryInvitationsClient`

```csharp
public class Octokit.RepositoryInvitationsClient
    : ApiClient, IRepositoryInvitationsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Boolean>` | Accept(`Int32` invitationId) | Accept a repository invitation. | 
| `Task<Boolean>` | Decline(`Int32` invitationId) | Decline a repository invitation. | 
| `Task<Boolean>` | Delete(`Int64` repositoryId, `Int32` invitationId) | Deletes a repository invitation. | 
| `Task<RepositoryInvitation>` | Edit(`Int64` repositoryId, `Int32` invitationId, `InvitationUpdate` permissions) | Updates a repository invitation. | 
| `Task<IReadOnlyList<RepositoryInvitation>>` | GetAllForCurrent() | Gets all invitations for the current user. | 
| `Task<IReadOnlyList<RepositoryInvitation>>` | GetAllForCurrent(`ApiOptions` options) | Gets all invitations for the current user. | 
| `Task<IReadOnlyList<RepositoryInvitation>>` | GetAllForRepository(`Int64` repositoryId) | Gets all the invitations on a repository. | 
| `Task<IReadOnlyList<RepositoryInvitation>>` | GetAllForRepository(`Int64` repositoryId, `ApiOptions` options) | Gets all the invitations on a repository. | 


## `RepositoryIssueRequest`

Used to request and filter a list of repository issues.
```csharp
public class Octokit.RepositoryIssueRequest
    : IssueRequest

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Assignee | Filter on the user assigned for the request | 
| `String` | Creator | The user that created the issue | 
| `String` | Mentioned | A user that’s mentioned in the issue | 
| `String` | Milestone | Identifies a filter for the milestone. Use "*" for issues with any milestone.  Use the milestone number for a specific milestone. Use the value "none" for issues with any milestones. | 


## `RepositoryLanguage`

```csharp
public class Octokit.RepositoryLanguage

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | Name |  | 
| `Int64` | NumberOfBytes |  | 


## `RepositoryPagesClient`

A client for GitHub's Repository Pages API.
```csharp
public class Octokit.RepositoryPagesClient
    : ApiClient, IRepositoryPagesClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Page>` | Get(`String` owner, `String` name) | Gets the page metadata for a given repository | 
| `Task<Page>` | Get(`Int64` repositoryId) | Gets the page metadata for a given repository | 
| `Task<IReadOnlyList<PagesBuild>>` | GetAll(`String` owner, `String` name) | Gets all build metadata for a given repository | 
| `Task<IReadOnlyList<PagesBuild>>` | GetAll(`Int64` repositoryId) | Gets all build metadata for a given repository | 
| `Task<IReadOnlyList<PagesBuild>>` | GetAll(`String` owner, `String` name, `ApiOptions` options) | Gets all build metadata for a given repository | 
| `Task<IReadOnlyList<PagesBuild>>` | GetAll(`Int64` repositoryId, `ApiOptions` options) | Gets all build metadata for a given repository | 
| `Task<PagesBuild>` | GetLatest(`String` owner, `String` name) | Gets the build metadata for the last build for a given repository | 
| `Task<PagesBuild>` | GetLatest(`Int64` repositoryId) | Gets the build metadata for the last build for a given repository | 
| `Task<PagesBuild>` | RequestPageBuild(`String` owner, `String` name) | Requests your site be built from the latest revision on the default branch for a given repository | 
| `Task<PagesBuild>` | RequestPageBuild(`Int64` repositoryId) | Requests your site be built from the latest revision on the default branch for a given repository | 


## `RepositoryPermissionRequest`

```csharp
public class Octokit.RepositoryPermissionRequest

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `Permission` | Permission | The permission to grant the team on this repository. | 


## `RepositoryPermissions`

```csharp
public class Octokit.RepositoryPermissions

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Admin | Whether the current user has administrative permissions | 
| `String` | DebuggerDisplay |  | 
| `Boolean` | Pull | Whether the current user has pull permissions | 
| `Boolean` | Push | Whether the current user has push permissions | 


## `RepositoryRequest`

Used to request and filter a list of repositories.
```csharp
public class Octokit.RepositoryRequest
    : RequestParameters

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Nullable<RepositoryAffiliation>` | Affiliation | Gets or sets the affiliation property. | 
| `String` | DebuggerDisplay |  | 
| `Nullable<SortDirection>` | Direction | Gets or sets the sort direction. | 
| `Nullable<RepositorySort>` | Sort | Gets or sets the sort property. | 
| `Nullable<RepositoryType>` | Type | Gets or sets the repository type. | 
| `Nullable<RepositoryRequestVisibility>` | Visibility | Gets or sets the visibility property. | 


## `RepositoryRequestVisibility`

The properties that repositories can be visible by.
```csharp
public enum Octokit.RepositoryRequestVisibility
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Public | Returns only public repositories | 
| `1` | Private | Returns only private repositories | 
| `2` | All | Return both public and private repositories | 
| `3` | Internal | Returns only internal repositories | 


## `RepositorySort`

The properties that repositories can be sorted by.
```csharp
public enum Octokit.RepositorySort
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Created | Sort by the date the repository was created. | 
| `1` | Updated | Sort by the date the repository was last updated. | 
| `2` | Pushed | Sort by the date the repository was last pushed. | 
| `3` | FullName | Sort by the repository name. | 


## `RepositoryStar`

Represents additional information about a star (such as creation time)
```csharp
public class Octokit.RepositoryStar

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `Repository` | Repo | The repository associated with the star. | 
| `DateTimeOffset` | StarredAt | The date the star was created. | 


## `RepositoryTag`

```csharp
public class Octokit.RepositoryTag

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `GitReference` | Commit |  | 
| `String` | DebuggerDisplay |  | 
| `String` | Name |  | 
| `String` | NodeId | GraphQL Node Id | 
| `String` | TarballUrl |  | 
| `String` | ZipballUrl |  | 


## `RepositoryTrafficClient`

```csharp
public class Octokit.RepositoryTrafficClient
    : ApiClient, IRepositoryTrafficClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<IReadOnlyList<RepositoryTrafficPath>>` | GetAllPaths(`Int64` repositoryId) | List the top 10 popular contents over the last 14 days | 
| `Task<IReadOnlyList<RepositoryTrafficPath>>` | GetAllPaths(`String` owner, `String` name) | List the top 10 popular contents over the last 14 days | 
| `Task<IReadOnlyList<RepositoryTrafficReferrer>>` | GetAllReferrers(`Int64` repositoryId) | List the top 10 referrers over the last 14 days | 
| `Task<IReadOnlyList<RepositoryTrafficReferrer>>` | GetAllReferrers(`String` owner, `String` name) | List the top 10 referrers over the last 14 days | 
| `Task<RepositoryTrafficCloneSummary>` | GetClones(`Int64` repositoryId, `RepositoryTrafficRequest` per) | Get the total number of clones and breakdown per day or week for the last 14 days | 
| `Task<RepositoryTrafficCloneSummary>` | GetClones(`String` owner, `String` name, `RepositoryTrafficRequest` per) | Get the total number of clones and breakdown per day or week for the last 14 days | 
| `Task<RepositoryTrafficViewSummary>` | GetViews(`Int64` repositoryId, `RepositoryTrafficRequest` per) | Get the total number of views and breakdown per day or week for the last 14 days | 
| `Task<RepositoryTrafficViewSummary>` | GetViews(`String` owner, `String` name, `RepositoryTrafficRequest` per) | Get the total number of views and breakdown per day or week for the last 14 days | 


## `RepositoryTrafficClone`

```csharp
public class Octokit.RepositoryTrafficClone

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Count |  | 
| `String` | DebuggerDisplay |  | 
| `DateTimeOffset` | Timestamp |  | 
| `Int32` | Uniques |  | 


## `RepositoryTrafficCloneSummary`

```csharp
public class Octokit.RepositoryTrafficCloneSummary

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IReadOnlyList<RepositoryTrafficClone>` | Clones |  | 
| `Int32` | Count |  | 
| `String` | DebuggerDisplay |  | 
| `Int32` | Uniques |  | 


## `RepositoryTrafficPath`

```csharp
public class Octokit.RepositoryTrafficPath

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Count |  | 
| `String` | DebuggerDisplay |  | 
| `String` | Path |  | 
| `String` | Title |  | 
| `Int32` | Uniques |  | 


## `RepositoryTrafficReferrer`

```csharp
public class Octokit.RepositoryTrafficReferrer

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Count |  | 
| `String` | DebuggerDisplay |  | 
| `String` | Referrer |  | 
| `Int32` | Uniques |  | 


## `RepositoryTrafficRequest`

```csharp
public class Octokit.RepositoryTrafficRequest
    : RequestParameters

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `TrafficDayOrWeek` | Per |  | 


## `RepositoryTrafficView`

```csharp
public class Octokit.RepositoryTrafficView

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Count |  | 
| `String` | DebuggerDisplay |  | 
| `DateTimeOffset` | Timestamp |  | 
| `Int32` | Uniques |  | 


## `RepositoryTrafficViewSummary`

```csharp
public class Octokit.RepositoryTrafficViewSummary

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Count |  | 
| `String` | DebuggerDisplay |  | 
| `Int32` | Uniques |  | 
| `IReadOnlyList<RepositoryTrafficView>` | Views |  | 


## `RepositoryTransfer`

Describes the transfer of a repository to a new owner.
```csharp
public class Octokit.RepositoryTransfer

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | NewOwner | The new owner of the repository after the transfer. | 
| `IReadOnlyList<Int32>` | TeamIds | A list of team Ids to add to the repository after the transfer (only applies to transferring to an Organization). | 


## `RepositoryType`

The properties that repositories can be filtered by.
```csharp
public enum Octokit.RepositoryType
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | All | Return all repositories. | 
| `1` | Owner | Return repositories that the current authenticated user owns. | 
| `2` | Public | Returns public repositories. | 
| `3` | Private | The privateReturn private repositories. | 
| `4` | Member | Return repositories for which the current authenticated user is a member of the org or team. | 


## `RepositoryUpdate`

Represents updatable fields on a repository. Values that are null will not be sent in the request.  Use string.empty if you want to clear a value.
```csharp
public class Octokit.RepositoryUpdate

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Nullable<Boolean>` | AllowMergeCommit | Optional. Allows the "Create a merge commit" merge method to be used. | 
| `Nullable<Boolean>` | AllowRebaseMerge | Optional. Allows the "Rebase and Merge" method to be used. | 
| `Nullable<Boolean>` | AllowSquashMerge | Optional. Allows the "Squash Merge" merge method to be used. | 
| `Nullable<Boolean>` | Archived | Optional. True to archive this repository.  Note: you cannot unarchive repositories through the API. | 
| `String` | DebuggerDisplay |  | 
| `String` | DefaultBranch | Optional. Gets or sets the default branch. The default is null (do not update). | 
| `Nullable<Boolean>` | DeleteBranchOnMerge |  | 
| `String` | Description | Optional. Gets or sets the repository description. The default is null (do not update) | 
| `Nullable<Boolean>` | HasDownloads | Optional. Gets or sets whether to enable downloads for the repository. The default is null (do not update). | 
| `Nullable<Boolean>` | HasIssues | Gets or sets whether to enable issues for the repository. The default is null (do not update). | 
| `Nullable<Boolean>` | HasWiki | Optional. Gets or sets whether to enable the wiki for the repository. The default is null (do not update). | 
| `String` | Homepage | Optional. Gets or sets the repository homepage url. The default is null (do not update). | 
| `String` | Name | Required. Gets or sets the repository name. | 
| `Nullable<Boolean>` | Private | Gets or sets whether to make the repository private. The default is null (do not update). | 
| `Nullable<RepositoryVisibility>` | Visibility | Optional. Gets or sets whether the new repository is public, private, or internal. A value provided here overrides any value set in the existing private field. | 


## `RepositoryVisibility`

The properties that repositories can be visible by.
```csharp
public enum Octokit.RepositoryVisibility
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Public | Sets repository visibility to public | 
| `1` | Private | Sets repository visibility to private | 
| `2` | Internal | Sets repository visibility to internal | 


## `RequestBody`

Container for the static [Octokit.RequestBody.Empty](Octokit.RequestBody#empty) method that represents an  intentional empty request body to avoid overloading <code>null</code>.
```csharp
public static class Octokit.RequestBody

```

Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Object` | Empty |  | 


## `RequestedReviews`

Users and teams requested to review a pull request
```csharp
public class Octokit.RequestedReviews

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `IReadOnlyList<Team>` | Teams |  | 
| `IReadOnlyList<User>` | Users |  | 


## `RequestParameters`

Base class for classes which represent query string parameters to certain API endpoints.
```csharp
public abstract class Octokit.RequestParameters

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDictionary<String, String>` | ToParametersDictionary() | Converts the derived object into a dictionary that can be used to supply query string parameters. | 


## `ResourceRateLimit`

```csharp
public class Octokit.ResourceRateLimit

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `RateLimit` | Core | Rate limits for core API (rate limit for everything except Search API) | 
| `String` | DebuggerDisplay |  | 
| `RateLimit` | Search | Rate Limits for Search API | 


## `SearchClient`

A client for GitHub's Search API.
```csharp
public class Octokit.SearchClient
    : ApiClient, ISearchClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<SearchCodeResult>` | SearchCode(`SearchCodeRequest` search) | search code  http://developer.github.com/v3/search/#search-code | 
| `Task<SearchIssuesResult>` | SearchIssues(`SearchIssuesRequest` search) | search issues  http://developer.github.com/v3/search/#search-issues | 
| `Task<SearchLabelsResult>` | SearchLabels(`SearchLabelsRequest` search) | search labels  https://developer.github.com/v3/search/#search-labels | 
| `Task<SearchRepositoryResult>` | SearchRepo(`SearchRepositoriesRequest` search) | search repos  http://developer.github.com/v3/search/#search-repositories | 
| `Task<SearchUsersResult>` | SearchUsers(`SearchUsersRequest` search) | search users  http://developer.github.com/v3/search/#search-users | 


## `SearchCode`

```csharp
public class Octokit.SearchCode

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | GitUrl | git-url to file | 
| `String` | HtmlUrl | html-url to file | 
| `String` | Name | file name | 
| `String` | Path | path to file | 
| `Repository` | Repository | Repo where this file belongs to | 
| `String` | Sha | Sha for file | 
| `String` | Url | api-url to file | 


## `SearchCodeRequest`

Searching Code/Files  http://developer.github.com/v3/search/#search-code
```csharp
public class Octokit.SearchCodeRequest
    : BaseSearchRequest

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `IEnumerable<String>` | Extensions | Matches files with certain extensions. | 
| `String` | FileName | Matches specific file names | 
| `Nullable<Boolean>` | Forks | Specifies that code from forked repositories should be searched.  Repository forks will not be searchable unless the fork has more  stars than the parent repository. | 
| `IEnumerable<CodeInQualifier>` | In |  | 
| `Nullable<Language>` | Language | Searches code based on the language it’s written in. | 
| `IEnumerable<String>` | Organizations | Limits searches to specific organizations. | 
| `String` | Path | Specifies the path that the resulting file must be at. | 
| `RepositoryCollection` | Repos | Limits searches to a specific repository. | 
| `Range` | Size | Finds files that match a certain size (in bytes). | 
| `String` | Sort |  | 
| `Nullable<CodeSearchSort>` | SortField | Optional Sort field. Can only be indexed, which indicates how recently  a file has been indexed by the GitHub search infrastructure.  If not provided, results are sorted by best match. | 
| `IEnumerable<String>` | Users | Limits searches to specific users. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IReadOnlyList<String>` | MergedQualifiers() |  | 


## `SearchCodeResult`

```csharp
public class Octokit.SearchCodeResult
    : SearchResult<SearchCode>

```

## `SearchIndexingResponse`

```csharp
public class Octokit.SearchIndexingResponse

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `IReadOnlyList<String>` | Message |  | 


## `SearchIndexTarget`

```csharp
public class Octokit.SearchIndexTarget

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Target |  | 


## `SearchIssuesRequest`

Searching Issues
```csharp
public class Octokit.SearchIssuesRequest
    : BaseSearchRequest

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Nullable<Boolean>` | Archived | Filters issues or pull requests based on whether they are in an archived repository. | 
| `String` | Assignee | Finds issues that are assigned to a certain user. | 
| `String` | Author | Finds issues created by a certain user. | 
| `String` | Base | Filters pull requests based on the branch they are merging into. | 
| `DateRange` | Closed | Filters issues based on times when they were last closed. | 
| `String` | Commenter | Finds issues that a certain user commented on. | 
| `Range` | Comments | Filters issues based on the quantity of comments. | 
| `DateRange` | Created | Filters issues based on times of creation. | 
| `String` | DebuggerDisplay |  | 
| `SearchIssuesRequestExclusions` | Exclusions |  | 
| `String` | Head | Filters pull requests based on the branch they came from. | 
| `IEnumerable<IssueInQualifier>` | In |  | 
| `String` | Involves | Finds issues that were either created by a certain user, assigned to that user,  mention that user, or were commented on by that user. | 
| `IEnumerable<IssueIsQualifier>` | Is | Searches for issues using a more human syntax covering options like state, type, merged status, private/public repository | 
| `IEnumerable<String>` | Labels | Filters issues based on the labels assigned. | 
| `Nullable<Language>` | Language | Searches for issues in repositories that match a certain language. | 
| `String` | Mentions | Finds issues that mention a certain user. | 
| `DateRange` | Merged | Filters pull requests based on times when they were last merged. | 
| `String` | Milestone | Gets or sets the milestone to filter issues based on | 
| `Nullable<IssueNoMetadataQualifier>` | No | Searches for issues based on missing metadata. | 
| `RepositoryCollection` | Repos |  | 
| `String` | Sort |  | 
| `Nullable<IssueSearchSort>` | SortField | Optional Sort field. One of comments, created, updated or merged  If not provided, results are sorted by best match. | 
| `Nullable<ItemState>` | State | Filter issues based on whether they’re open or closed. | 
| `Nullable<CommitState>` | Status | Filters pull requests based on the status of the commits. | 
| `String` | Team | Finds issues that @mention a team within the organization | 
| `Nullable<IssueTypeQualifier>` | Type | With this qualifier you can restrict the search to issues or pull request only. | 
| `DateRange` | Updated | Filters issues based on times when they were last updated. | 
| `String` | User | Limits searches to repositories owned by a certain user or organization. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IReadOnlyList<String>` | MergedQualifiers() |  | 


## `SearchIssuesRequestExclusions`

Searching Issues
```csharp
public class Octokit.SearchIssuesRequestExclusions

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Assignee | Excludes issues that are assigned to a certain user. | 
| `String` | Author | Excludes issues created by a certain user. | 
| `String` | Base | Excludes pull requests based on the branch they are merging into. | 
| `String` | Commenter | Excludes issues that a certain user commented on. | 
| `String` | DebuggerDisplay |  | 
| `String` | Head | Excludes pull requests based on the branch they came from. | 
| `String` | Involves | Excludes issues that were either created by a certain user, assigned to that user,  mention that user, or were commented on by that user. | 
| `IEnumerable<String>` | Labels | Excludes issues based on the labels assigned. | 
| `Nullable<Language>` | Language | Excludes issues in repositories that match a certain language. | 
| `String` | Mentions | Excludes issues that mention a certain user. | 
| `String` | Milestone | Excludes issues which target the specified milestone. | 
| `Nullable<ItemState>` | State | Excludes issues based on open/closed state. | 
| `Nullable<CommitState>` | Status | Excludes pull requests based on the status of the commits. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IReadOnlyList<String>` | MergedQualifiers() |  | 


## `SearchIssuesResult`

```csharp
public class Octokit.SearchIssuesResult
    : SearchResult<Issue>

```

## `SearchLabelsRequest`

Search labels  https://developer.github.com/v3/search/#search-labels
```csharp
public class Octokit.SearchLabelsRequest
    : BaseSearchRequest

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `Int64` | RepositoryId | The repository to search in | 
| `String` | Sort |  | 
| `Nullable<LabelSearchSort>` | SortField | Optional Sort field. One of created or updated.  If not provided, results are sorted by best match. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDictionary<String, String>` | AdditionalParameters() |  | 


## `SearchLabelsResult`

```csharp
public class Octokit.SearchLabelsResult
    : SearchResult<Label>

```

## `SearchQualifierOperator`

Used to qualify a search term.
```csharp
public enum Octokit.SearchQualifierOperator
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | GreaterThan | Greater than "&gt;" | 
| `1` | LessThan | Less than "&lt;" | 
| `2` | LessThanOrEqualTo | Less than or equal to. "&lt;=" | 
| `3` | GreaterThanOrEqualTo | Greater than or equal to. "&gt;=" | 


## `SearchRepositoriesRequest`

Searching Repositories  http://developer.github.com/v3/search/#search-repositories
```csharp
public class Octokit.SearchRepositoriesRequest
    : BaseSearchRequest

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Nullable<Boolean>` | Archived | Filters whether archived repositories should be included (true) or not (false). | 
| `DateRange` | Created | Filters repositories based on times of creation.  https://help.github.com/articles/searching-repositories#created-and-last-updated | 
| `String` | DebuggerDisplay |  | 
| `Nullable<ForkQualifier>` | Fork | Filters repositories based whether forked repositories should be included in the results at all.  Defaults to ExcludeForks  https://help.github.com/articles/searching-repositories#forks | 
| `Range` | Forks | Filters repositories based on the number of forks, and/or whether forked repositories should be included in the results at all.  https://help.github.com/articles/searching-repositories#forks | 
| `IEnumerable<InQualifier>` | In | The in qualifier limits what fields are searched. With this qualifier you can restrict the search to just the repository name, description, README, or any combination of these.  Without the qualifier, only the name and description are searched.  https://help.github.com/articles/searching-repositories#search-in | 
| `Nullable<Language>` | Language | Searches repositories based on the language they’re written in.  https://help.github.com/articles/searching-repositories#languages | 
| `Nullable<RepoSearchLicense>` | License | Filters repositories based on license  https://help.github.com/articles/searching-repositories#search-by-license | 
| `Range` | Size | The size qualifier finds repository's that match a certain size (in kilobytes).  https://help.github.com/articles/searching-repositories#size | 
| `String` | Sort |  | 
| `Nullable<RepoSearchSort>` | SortField | For https://help.github.com/articles/searching-repositories#sorting  Optional Sort field. One of stars, forks, or updated. If not provided, results are sorted by best match. | 
| `Range` | Stars | Searches repositories based on the number of stars.  https://help.github.com/articles/searching-repositories#stars | 
| `DateRange` | Updated | Filters repositories based on when they were last updated.  https://help.github.com/articles/searching-repositories#created-and-last-updated | 
| `String` | User | Limits searches to a specific user or repository.  https://help.github.com/articles/searching-repositories#users-organizations-and-repositories | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IReadOnlyList<String>` | MergedQualifiers() |  | 


## `SearchRepositoryResult`

```csharp
public class Octokit.SearchRepositoryResult
    : SearchResult<Repository>

```

## `SearchUsersRequest`

Searching Users
```csharp
public class Octokit.SearchUsersRequest
    : BaseSearchRequest

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Nullable<AccountSearchType>` | AccountType | With this qualifier you can restrict the search to just personal accounts or just organization accounts.  <remarks>https://help.github.com/articles/searching-users#type</remarks> | 
| `DateRange` | Created | Filter users based on when they joined.  <remarks>https://help.github.com/articles/searching-users#created</remarks> | 
| `String` | DebuggerDisplay |  | 
| `Range` | Followers | Filter users based on the number of followers they have.  <remarks>https://help.github.com/articles/searching-users#followers</remarks> | 
| `IEnumerable<UserInQualifier>` | In | Qualifies which fields are searched. With this qualifier you can restrict the search to just the username, public email, full name, or any combination of these.  <remarks>https://help.github.com/articles/searching-users#search-in</remarks> | 
| `Nullable<Language>` | Language | Search for users that have repositories that match a certain language.  <remarks>https://help.github.com/articles/searching-users#language</remarks> | 
| `String` | Location | Filter users by the location indicated in their profile.  <remarks>https://help.github.com/articles/searching-users#location</remarks> | 
| `Range` | Repositories | Filters users based on the number of repositories they have.  <remarks>https://help.github.com/articles/searching-users#repository-count</remarks> | 
| `String` | Sort | The sort field as a string. | 
| `Nullable<UsersSearchSort>` | SortField | Optional Sort field. One of followers, repositories, or joined. If not provided (null), results are sorted by best match.  <remarks>https://help.github.com/articles/searching-users#sorting</remarks> | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IReadOnlyList<String>` | MergedQualifiers() |  | 


## `SearchUsersResult`

```csharp
public class Octokit.SearchUsersResult
    : SearchResult<User>

```

## `Signature`

Information about an author or committer.
```csharp
public class Octokit.Signature

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | Email | The email address of the author/committer. | 
| `String` | Name | The full name of the author/committer. | 


## `Sort`

The sort order.
```csharp
public enum Octokit.Sort
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Newest | Sort by date and show the newest first. | 
| `1` | Oldest | Sort by date and show the oldest first. | 
| `2` | Stargazers | Sort by the number of stargazers. | 


## `SortDirection`

The two possible sort directions.
```csharp
public enum Octokit.SortDirection
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Ascending | Sort ascending | 
| `1` | Descending | Sort descending | 


## `SourceInfo`

```csharp
public class Octokit.SourceInfo

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `User` | Actor |  | 
| `String` | DebuggerDisplay |  | 
| `Int32` | Id |  | 
| `Issue` | Issue |  | 
| `String` | Url |  | 


## `StarredClient`

A client for GitHub's Activity Starring API.
```csharp
public class Octokit.StarredClient
    : ApiClient, IStarredClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Boolean>` | CheckStarred(`String` owner, `String` name) | Check if a repository is starred by the current authenticated user. | 
| `Task<IReadOnlyList<Repository>>` | GetAllForCurrent() | Retrieves all of the starred [Octokit.Repository](Octokit#repository)(ies) for the current user. | 
| `Task<IReadOnlyList<Repository>>` | GetAllForCurrent(`ApiOptions` options) | Retrieves all of the starred [Octokit.Repository](Octokit#repository)(ies) for the current user. | 
| `Task<IReadOnlyList<Repository>>` | GetAllForCurrent(`StarredRequest` request) | Retrieves all of the starred [Octokit.Repository](Octokit#repository)(ies) for the current user. | 
| `Task<IReadOnlyList<Repository>>` | GetAllForCurrent(`StarredRequest` request, `ApiOptions` options) | Retrieves all of the starred [Octokit.Repository](Octokit#repository)(ies) for the current user. | 
| `Task<IReadOnlyList<RepositoryStar>>` | GetAllForCurrentWithTimestamps() | Retrieves all of the starred [Octokit.Repository](Octokit#repository)(ies) for the current user with star creation timestamps. | 
| `Task<IReadOnlyList<RepositoryStar>>` | GetAllForCurrentWithTimestamps(`ApiOptions` options) | Retrieves all of the starred [Octokit.Repository](Octokit#repository)(ies) for the current user with star creation timestamps. | 
| `Task<IReadOnlyList<RepositoryStar>>` | GetAllForCurrentWithTimestamps(`StarredRequest` request) | Retrieves all of the starred [Octokit.Repository](Octokit#repository)(ies) for the current user with star creation timestamps. | 
| `Task<IReadOnlyList<RepositoryStar>>` | GetAllForCurrentWithTimestamps(`StarredRequest` request, `ApiOptions` options) | Retrieves all of the starred [Octokit.Repository](Octokit#repository)(ies) for the current user with star creation timestamps. | 
| `Task<IReadOnlyList<Repository>>` | GetAllForUser(`String` user) | Retrieves all of the [Octokit.Repository](Octokit#repository)(ies) starred by the specified user. | 
| `Task<IReadOnlyList<Repository>>` | GetAllForUser(`String` user, `ApiOptions` options) | Retrieves all of the [Octokit.Repository](Octokit#repository)(ies) starred by the specified user. | 
| `Task<IReadOnlyList<Repository>>` | GetAllForUser(`String` user, `StarredRequest` request) | Retrieves all of the [Octokit.Repository](Octokit#repository)(ies) starred by the specified user. | 
| `Task<IReadOnlyList<Repository>>` | GetAllForUser(`String` user, `StarredRequest` request, `ApiOptions` options) | Retrieves all of the [Octokit.Repository](Octokit#repository)(ies) starred by the specified user. | 
| `Task<IReadOnlyList<RepositoryStar>>` | GetAllForUserWithTimestamps(`String` user) | Retrieves all of the [Octokit.Repository](Octokit#repository)(ies) starred by the specified user with star creation timestamps. | 
| `Task<IReadOnlyList<RepositoryStar>>` | GetAllForUserWithTimestamps(`String` user, `ApiOptions` options) | Retrieves all of the [Octokit.Repository](Octokit#repository)(ies) starred by the specified user with star creation timestamps. | 
| `Task<IReadOnlyList<RepositoryStar>>` | GetAllForUserWithTimestamps(`String` user, `StarredRequest` request) | Retrieves all of the [Octokit.Repository](Octokit#repository)(ies) starred by the specified user with star creation timestamps. | 
| `Task<IReadOnlyList<RepositoryStar>>` | GetAllForUserWithTimestamps(`String` user, `StarredRequest` request, `ApiOptions` options) | Retrieves all of the [Octokit.Repository](Octokit#repository)(ies) starred by the specified user with star creation timestamps. | 
| `Task<IReadOnlyList<User>>` | GetAllStargazers(`String` owner, `String` name) | Retrieves all of the stargazers for the passed repository. | 
| `Task<IReadOnlyList<User>>` | GetAllStargazers(`Int64` repositoryId) | Retrieves all of the stargazers for the passed repository. | 
| `Task<IReadOnlyList<User>>` | GetAllStargazers(`String` owner, `String` name, `ApiOptions` options) | Retrieves all of the stargazers for the passed repository. | 
| `Task<IReadOnlyList<User>>` | GetAllStargazers(`Int64` repositoryId, `ApiOptions` options) | Retrieves all of the stargazers for the passed repository. | 
| `Task<IReadOnlyList<UserStar>>` | GetAllStargazersWithTimestamps(`String` owner, `String` name) | Retrieves all of the stargazers for the passed repository with star creation timestamps. | 
| `Task<IReadOnlyList<UserStar>>` | GetAllStargazersWithTimestamps(`Int64` repositoryId) | Retrieves all of the stargazers for the passed repository with star creation timestamps. | 
| `Task<IReadOnlyList<UserStar>>` | GetAllStargazersWithTimestamps(`String` owner, `String` name, `ApiOptions` options) | Retrieves all of the stargazers for the passed repository with star creation timestamps. | 
| `Task<IReadOnlyList<UserStar>>` | GetAllStargazersWithTimestamps(`Int64` repositoryId, `ApiOptions` options) | Retrieves all of the stargazers for the passed repository with star creation timestamps. | 
| `Task<Boolean>` | RemoveStarFromRepo(`String` owner, `String` name) | Unstars a repository for the authenticated user. | 
| `Task<Boolean>` | StarRepo(`String` owner, `String` name) | Stars a repository for the authenticated user. | 


## `StarredEventPayload`

```csharp
public class Octokit.StarredEventPayload
    : ActivityPayload

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Action |  | 


## `StarredRequest`

Used to retrieve and filter lists of stars.
```csharp
public class Octokit.StarredRequest
    : RequestParameters

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `SortDirection` | SortDirection | Gets or sets the sort direction. | 
| `StarredSort` | SortProperty | Gets or sets the sort property. | 


## `StarredSort`

Property to sort stars by.
```csharp
public enum Octokit.StarredSort
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Created | Sort y the date the star was created. | 
| `1` | Updated | Sort by the date the star was last updated. | 


## `StartMigrationRequest`

Request body for starting a migration.
```csharp
public class Octokit.StartMigrationRequest

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `Boolean` | ExcludeAttachments | Indicates whether attachments should be excluded from the migration  (to reduce migration archive file size). Default: false. | 
| `Boolean` | LockRepositories | Indicates whether repositories should be locked (to prevent manipulation)  while migrating data. Default: false. | 
| `IReadOnlyList<String>` | Repositories | Required. A list of arrays indicating which repositories should be migrated. | 


## `StatisticsClient`

A client for GitHub's Repository Statistics API.  Note that the GitHub API uses caching on these endpoints,  see <a href="https://developer.github.com/v3/repos/statistics/#a-word-about-caching">a word about caching</a> for more details.
```csharp
public class Octokit.StatisticsClient
    : ApiClient, IStatisticsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<CodeFrequency>` | GetCodeFrequency(`String` owner, `String` name) | Returns a weekly aggregate of the number of additions and deletions pushed to a repository. | 
| `Task<CodeFrequency>` | GetCodeFrequency(`Int64` repositoryId) | Returns a weekly aggregate of the number of additions and deletions pushed to a repository. | 
| `Task<CodeFrequency>` | GetCodeFrequency(`String` owner, `String` name, `CancellationToken` cancellationToken) | Returns a weekly aggregate of the number of additions and deletions pushed to a repository. | 
| `Task<CodeFrequency>` | GetCodeFrequency(`Int64` repositoryId, `CancellationToken` cancellationToken) | Returns a weekly aggregate of the number of additions and deletions pushed to a repository. | 
| `Task<CommitActivity>` | GetCommitActivity(`String` owner, `String` name) | Returns the last year of commit activity grouped by week. | 
| `Task<CommitActivity>` | GetCommitActivity(`Int64` repositoryId) | Returns the last year of commit activity grouped by week. | 
| `Task<CommitActivity>` | GetCommitActivity(`String` owner, `String` name, `CancellationToken` cancellationToken) | Returns the last year of commit activity grouped by week. | 
| `Task<CommitActivity>` | GetCommitActivity(`Int64` repositoryId, `CancellationToken` cancellationToken) | Returns the last year of commit activity grouped by week. | 
| `Task<IReadOnlyList<Contributor>>` | GetContributors(`String` owner, `String` name) | Returns a list of [Octokit.Contributor](Octokit#contributor) for the given repository | 
| `Task<IReadOnlyList<Contributor>>` | GetContributors(`Int64` repositoryId) | Returns a list of [Octokit.Contributor](Octokit#contributor) for the given repository | 
| `Task<IReadOnlyList<Contributor>>` | GetContributors(`String` owner, `String` name, `CancellationToken` cancellationToken) | Returns a list of [Octokit.Contributor](Octokit#contributor) for the given repository | 
| `Task<IReadOnlyList<Contributor>>` | GetContributors(`Int64` repositoryId, `CancellationToken` cancellationToken) | Returns a list of [Octokit.Contributor](Octokit#contributor) for the given repository | 
| `Task<Participation>` | GetParticipation(`String` owner, `String` name) | Returns the total commit counts for the owner and total commit counts in total. | 
| `Task<Participation>` | GetParticipation(`Int64` repositoryId) | Returns the total commit counts for the owner and total commit counts in total. | 
| `Task<Participation>` | GetParticipation(`String` owner, `String` name, `CancellationToken` cancellationToken) | Returns the total commit counts for the owner and total commit counts in total. | 
| `Task<Participation>` | GetParticipation(`Int64` repositoryId, `CancellationToken` cancellationToken) | Returns the total commit counts for the owner and total commit counts in total. | 
| `Task<PunchCard>` | GetPunchCard(`String` owner, `String` name) | Returns a list of the number of commits per hour in each day | 
| `Task<PunchCard>` | GetPunchCard(`Int64` repositoryId) | Returns a list of the number of commits per hour in each day | 
| `Task<PunchCard>` | GetPunchCard(`String` owner, `String` name, `CancellationToken` cancellationToken) | Returns a list of the number of commits per hour in each day | 
| `Task<PunchCard>` | GetPunchCard(`Int64` repositoryId, `CancellationToken` cancellationToken) | Returns a list of the number of commits per hour in each day | 


## `StatusEventPayload`

```csharp
public class Octokit.StatusEventPayload
    : ActivityPayload

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IReadOnlyList<Branch>` | Branches | The branches involved. | 
| `GitHubCommit` | Commit | The relevant commit. | 
| `String` | Context | A string label to differentiate this status from the status of other systems. | 
| `DateTimeOffset` | CreatedAt | The date the commit status was created. | 
| `String` | Description | Short description of the status. | 
| `Int64` | Id | The unique identifier of the status. | 
| `String` | Name | The name of the repository. | 
| `Organization` | Organization | The organization associated with the event. | 
| `String` | Sha | The SHA of the reference. | 
| `StringEnum<CommitState>` | State | The state of the commit | 
| `String` | TargetUrl | URL associated with this status. GitHub.com displays this URL as a link to allow users to easily see the  ‘source’ of the Status. | 
| `DateTimeOffset` | UpdatedAt | The date the commit status was updated. | 


## `StringEnum<TEnum>`

```csharp
public struct Octokit.StringEnum<TEnum>
    : IEquatable<StringEnum<TEnum>>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | StringValue |  | 
| `TEnum` | Value |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Equals(`StringEnum<TEnum>` other) |  | 
| `Boolean` | Equals(`Object` obj) |  | 
| `Int32` | GetHashCode() |  | 
| `String` | ToString() |  | 
| `Boolean` | TryParse(`TEnum&` value) |  | 


## `Subscription`

```csharp
public class Octokit.Subscription

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `DateTimeOffset` | CreatedAt | The `System.DateTimeOffset` for when this [Octokit.Subscription](Octokit#subscription) was created. | 
| `String` | DebuggerDisplay |  | 
| `Boolean` | Ignored | Determines if all notifications should be blocked from this repository. | 
| `String` | Reason | Url of the label | 
| `String` | RepositoryUrl | The API URL for this [Octokit.Repository](Octokit#repository). | 
| `Boolean` | Subscribed | Determines if notifications should be received from this repository. | 
| `String` | Url | The API URL for this [Octokit.Subscription](Octokit#subscription). | 


## `TaggedType`

Represents the type of object being tagged
```csharp
public enum Octokit.TaggedType
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Commit |  | 
| `1` | Blob |  | 
| `2` | Tree |  | 
| `3` | Tag |  | 


## `TagObject`

```csharp
public class Octokit.TagObject
    : GitReference

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `StringEnum<TaggedType>` | Type |  | 


## `TagsClient`

A client for GitHub's Git Tags API.
```csharp
public class Octokit.TagsClient
    : ApiClient, ITagsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<GitTag>` | Create(`String` owner, `String` name, `NewTag` tag) | Create a tag for a given repository | 
| `Task<GitTag>` | Create(`Int64` repositoryId, `NewTag` tag) | Create a tag for a given repository | 
| `Task<GitTag>` | Get(`String` owner, `String` name, `String` reference) | Gets a tag for a given repository by sha reference | 
| `Task<GitTag>` | Get(`Int64` repositoryId, `String` reference) | Gets a tag for a given repository by sha reference | 


## `Team`

organization teams
```csharp
public class Octokit.Team

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | Description | team description | 
| `String` | HtmlUrl | The HTML URL for this team. | 
| `Int32` | Id | team id | 
| `String` | LdapDistinguishedName | LDAP Binding (GitHub Enterprise only) | 
| `Int32` | MembersCount | how many members in this team | 
| `String` | Name | team name | 
| `String` | NodeId | GraphQL Node Id | 
| `Organization` | Organization | who this team belongs to | 
| `Team` | Parent | The parent team | 
| `StringEnum<PermissionLevel>` | Permission | permission attached to this team | 
| `StringEnum<TeamPrivacy>` | Privacy | team privacy | 
| `Int32` | ReposCount | how many repo this team has access to | 
| `String` | Slug | team slug | 
| `String` | Url | url for this team | 


## `TeamMembershipDetails`

```csharp
public class Octokit.TeamMembershipDetails

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `StringEnum<TeamRole>` | Role |  | 
| `StringEnum<MembershipState>` | State |  | 


## `TeamMembersRequest`

Used to filter requests for team members
```csharp
public class Octokit.TeamMembersRequest
    : RequestParameters

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `TeamRoleFilter` | Role | Which membership roles to get | 


## `TeamPrivacy`

Used to describe a team's privacy level.
```csharp
public enum Octokit.TeamPrivacy
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Secret | Only visible to organization owners and members of the team. | 
| `1` | Closed | Visible to all members of the organization. | 


## `TeamRole`

Roles within a Team
```csharp
public enum Octokit.TeamRole
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Member | Regular Team Member | 
| `1` | Maintainer | Team Maintainer | 


## `TeamRoleFilter`

Filtering by Roles within a Team
```csharp
public enum Octokit.TeamRoleFilter
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Member | Regular Team Member | 
| `1` | Maintainer | Team Maintainer | 
| `2` | All | All Roles | 


## `TeamsClient`

A client for GitHub's Organization Teams API.
```csharp
public class Octokit.TeamsClient
    : ApiClient, ITeamsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<TeamMembershipDetails>` | AddOrEditMembership(`Int32` id, `String` login, `UpdateTeamMembership` request) | Adds a [Octokit.User](Octokit#user) to a [Octokit.Team](Octokit#team). | 
| `Task<Boolean>` | AddRepository(`Int32` id, `String` organization, `String` repoName) | Add a repository to the team | 
| `Task<Boolean>` | AddRepository(`Int32` id, `String` organization, `String` repoName, `RepositoryPermissionRequest` permission) | Add a repository to the team | 
| `Task<Team>` | Create(`String` org, `NewTeam` team) | Returns newly created [Octokit.Team](Octokit#team) for the current org. | 
| `Task` | Delete(`Int32` id) | Delte a team - must have owner permissions to this | 
| `Task<Team>` | Get(`Int32` id) | Gets a single [Octokit.Team](Octokit#team) by identifier. | 
| `Task<IReadOnlyList<Team>>` | GetAll(`String` org) | Returns all [Octokit.Team](Octokit#team)s for the current org. | 
| `Task<IReadOnlyList<Team>>` | GetAll(`String` org, `ApiOptions` options) | Returns all [Octokit.Team](Octokit#team)s for the current org. | 
| `Task<IReadOnlyList<Team>>` | GetAllChildTeams(`Int32` id) | Returns all child teams of the given team. | 
| `Task<IReadOnlyList<Team>>` | GetAllChildTeams(`Int32` id, `ApiOptions` options) | Returns all child teams of the given team. | 
| `Task<IReadOnlyList<Team>>` | GetAllForCurrent() | Returns all [Octokit.Team](Octokit#team)s for the current user. | 
| `Task<IReadOnlyList<Team>>` | GetAllForCurrent(`ApiOptions` options) | Returns all [Octokit.Team](Octokit#team)s for the current user. | 
| `Task<IReadOnlyList<User>>` | GetAllMembers(`Int32` id) | Returns all members of the given team. | 
| `Task<IReadOnlyList<User>>` | GetAllMembers(`Int32` id, `ApiOptions` options) | Returns all members of the given team. | 
| `Task<IReadOnlyList<User>>` | GetAllMembers(`Int32` id, `TeamMembersRequest` request) | Returns all members of the given team. | 
| `Task<IReadOnlyList<User>>` | GetAllMembers(`Int32` id, `TeamMembersRequest` request, `ApiOptions` options) | Returns all members of the given team. | 
| `Task<IReadOnlyList<OrganizationMembershipInvitation>>` | GetAllPendingInvitations(`Int32` id) | List all pending invitations for the given team. | 
| `Task<IReadOnlyList<OrganizationMembershipInvitation>>` | GetAllPendingInvitations(`Int32` id, `ApiOptions` options) | List all pending invitations for the given team. | 
| `Task<IReadOnlyList<Repository>>` | GetAllRepositories(`Int32` id) | Returns all team's repositories. | 
| `Task<IReadOnlyList<Repository>>` | GetAllRepositories(`Int32` id, `ApiOptions` options) | Returns all team's repositories. | 
| `Task<TeamMembershipDetails>` | GetMembershipDetails(`Int32` id, `String` login) | Gets whether the user with the given ``  is a member of the team with the given ``.  A [Octokit.NotFoundException](Octokit#notfoundexception) is thrown if the user is not a member. | 
| `Task<Boolean>` | IsRepositoryManagedByTeam(`Int32` id, `String` owner, `String` repo) | Gets whether or not the given repository is managed by the given team. | 
| `Task<Boolean>` | RemoveMembership(`Int32` id, `String` login) | Removes a [Octokit.User](Octokit#user) from a [Octokit.Team](Octokit#team). | 
| `Task<Boolean>` | RemoveRepository(`Int32` id, `String` organization, `String` repoName) | Remove a repository from the team | 
| `Task<Team>` | Update(`Int32` id, `UpdateTeam` team) | Returns updated [Octokit.Team](Octokit#team) for the current org. | 


## `ThreadSubscription`

```csharp
public class Octokit.ThreadSubscription

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `DateTimeOffset` | CreatedAt | The `System.DateTimeOffset` for when this [Octokit.Subscription](Octokit#subscription) was created. | 
| `String` | DebuggerDisplay |  | 
| `Boolean` | Ignored | Determines if all notifications should be blocked from this repository. | 
| `String` | Reason | Url of the label | 
| `Boolean` | Subscribed | Determines if notifications should be received from this repository. | 
| `String` | ThreadUrl | The API URL for this thread. | 
| `String` | Url | The API URL for this [Octokit.Subscription](Octokit#subscription). | 


## `TimelineEventInfo`

```csharp
public class Octokit.TimelineEventInfo

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `User` | Actor |  | 
| `User` | Assignee |  | 
| `String` | CommitId |  | 
| `DateTimeOffset` | CreatedAt |  | 
| `String` | DebuggerDisplay |  | 
| `StringEnum<EventInfoState>` | Event |  | 
| `Int64` | Id |  | 
| `Label` | Label |  | 
| `Milestone` | Milestone |  | 
| `String` | NodeId | GraphQL Node Id | 
| `IssueEventProjectCard` | ProjectCard | The name of the column that the card was listed in prior to column_name.  Only returned for moved_columns_in_project events | 
| `RenameInfo` | Rename | An object containing rename details  Only provided for renamed events | 
| `SourceInfo` | Source | The source of reference from another issue  Only provided for cross-referenced events | 
| `String` | Url |  | 


## `TrafficDayOrWeek`

```csharp
public enum Octokit.TrafficDayOrWeek
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Day |  | 
| `1` | Week |  | 


## `TreeItem`

```csharp
public class Octokit.TreeItem

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | Mode | The mode of this Tree Item. | 
| `String` | Path | The path for this Tree Item. | 
| `String` | Sha | The SHA of this Tree Item. | 
| `Int32` | Size | The size of this Tree Item. | 
| `StringEnum<TreeType>` | Type | The type of this Tree Item. | 
| `String` | Url | The URL of this Tree Item. | 


## `TreeResponse`

```csharp
public class Octokit.TreeResponse

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | Sha | The SHA for this Tree response. | 
| `IReadOnlyList<TreeItem>` | Tree | The list of Tree Items for this Tree response. | 
| `Boolean` | Truncated | Whether the response was truncated due to GitHub API limits. | 
| `String` | Url | The URL for this Tree response. | 


## `TreesClient`

A client for GitHub's Git Trees API.
```csharp
public class Octokit.TreesClient
    : ApiClient, ITreesClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<TreeResponse>` | Create(`String` owner, `String` name, `NewTree` newTree) | Creates a new Tree in the specified repo | 
| `Task<TreeResponse>` | Create(`Int64` repositoryId, `NewTree` newTree) | Creates a new Tree in the specified repo | 
| `Task<TreeResponse>` | Get(`String` owner, `String` name, `String` reference) | Gets a Tree Response for a given SHA. | 
| `Task<TreeResponse>` | Get(`Int64` repositoryId, `String` reference) | Gets a Tree Response for a given SHA. | 
| `Task<TreeResponse>` | GetRecursive(`String` owner, `String` name, `String` reference) | Gets a Tree Response for a given SHA. | 
| `Task<TreeResponse>` | GetRecursive(`Int64` repositoryId, `String` reference) | Gets a Tree Response for a given SHA. | 


## `TreeType`

```csharp
public enum Octokit.TreeType
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Blob |  | 
| `1` | Tree |  | 
| `2` | Commit |  | 


## `TwoFactorAuthorizationException`

Represents a failed 2FA challenge from the API
```csharp
public abstract class Octokit.TwoFactorAuthorizationException
    : AuthorizationException, ISerializable, _Exception

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `TwoFactorType` | TwoFactorType | Expected 2FA response type | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | GetObjectData(`SerializationInfo` info, `StreamingContext` context) |  | 


## `TwoFactorChallengeFailedException`

Represents a failed 2FA challenge from the API
```csharp
public class Octokit.TwoFactorChallengeFailedException
    : TwoFactorAuthorizationException, ISerializable, _Exception

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | AuthorizationCode |  | 
| `String` | Message |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | GetObjectData(`SerializationInfo` info, `StreamingContext` context) |  | 


## `TwoFactorChallengeResult`

Represents the response to a 2FA challenge from the API
```csharp
public class Octokit.TwoFactorChallengeResult

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | AuthenticationCode | The user-specified authentication code | 
| `Boolean` | ResendCodeRequested | True if this request should resent an authentication code | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `TwoFactorChallengeResult` | RequestResendCode | Helper action for resending the 2FA code | 


## `TwoFactorRequiredException`

```csharp
public class Octokit.TwoFactorRequiredException
    : TwoFactorAuthorizationException, ISerializable, _Exception

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Message |  | 


## `TwoFactorType`

Methods for receiving 2FA authentication codes
```csharp
public enum Octokit.TwoFactorType
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | None | No method configured | 
| `1` | Unknown | Unknown method | 
| `2` | Sms | Receive via SMS | 
| `3` | AuthenticatorApp | Receive via application | 


## `UpdateFileRequest`

Represents the parameters to update a file in a repository.
```csharp
public class Octokit.UpdateFileRequest
    : CreateFileRequest

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | Sha | The blob SHA of the file being replaced. | 


## `UpdateMaintenanceRequest`

```csharp
public class Octokit.UpdateMaintenanceRequest
    : FormUrlEncodedParameters

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `UpdateMaintenanceRequestDetails` | Maintenance | Details for the maintenance request | 


## `UpdateMaintenanceRequestDetails`

```csharp
public class Octokit.UpdateMaintenanceRequestDetails

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `Boolean` | Enabled | Whether maintenance mode is enabled or disabled | 
| `String` | When | When maintenance mode will take effect (only applicable when enabling maintenance) | 


## `UpdatePreReceiveEnvironment`

Describes an update to an existing pre-receive environment.
```csharp
public class Octokit.UpdatePreReceiveEnvironment

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | ImageUrl | URL to the tarball that will be downloaded and extracted. | 
| `String` | Name | The name of the environment as displayed in the UI. | 


## `UpdateTeam`

Used to update a team.
```csharp
public class Octokit.UpdateTeam

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | Description | The description of the team. | 
| `String` | Name | The name of the team (required). | 
| `Nullable<Int64>` | ParentTeamId | Id of a team to set as the parent team | 
| `Nullable<Permission>` | Permission | The permission that new repositories will be added to the team with when none is specified (default: Pull) | 
| `Nullable<TeamPrivacy>` | Privacy | The level of privacy this team should have (default: Secret) | 


## `UpdateTeamMembership`

Used to filter requests for team members
```csharp
public class Octokit.UpdateTeamMembership

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `TeamRole` | Role | Which membership roles to get | 


## `UriExtensions`

Extensions for working with Uris
```csharp
public static class Octokit.UriExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Uri` | ApplyParameters(this `Uri` uri, `IDictionary<String, String>` parameters) | Merge a dictionary of values with an existing `System.Uri` | 
| `Uri` | ReplaceRelativeUri(this `Uri` uri, `Uri` relativeUri) | Returns a Uri where any existing relative Uri component is replaced with the respective value  eg https://example.com/some/path becomes https://example.com/replacement/path | 
| `Uri` | StripRelativeUri(this `Uri` uri) | Returns a Uri where any existing relative Uri component is stripped  eg https://example.com/some/path becomes https://example.com | 


## `User`

Represents a user on GitHub.
```csharp
public class Octokit.User
    : Account

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | LdapDistinguishedName | LDAP Binding (GitHub Enterprise only) | 
| `RepositoryPermissions` | Permissions |  | 
| `Boolean` | SiteAdmin | Whether or not the user is an administrator of the site | 
| `Boolean` | Suspended | Whether or not the user is currently suspended | 
| `Nullable<DateTimeOffset>` | SuspendedAt | When the user was suspended, if at all (GitHub Enterprise) | 
| `DateTimeOffset` | UpdatedAt | Date the user account was updated. | 


## `UserAdministrationClient`

A client for GitHub's User Administration API (GitHub Enterprise)
```csharp
public class Octokit.UserAdministrationClient
    : ApiClient, IUserAdministrationClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<User>` | Create(`NewUser` newUser) | Create a new user (must be Site Admin user). | 
| `Task<Authorization>` | CreateImpersonationToken(`String` login, `NewImpersonationToken` newImpersonationToken) | Create an impersonation OAuth token (must be Site Admin user). | 
| `Task` | Delete(`String` login) | Delete a user (must be Site Admin user). | 
| `Task` | DeleteImpersonationToken(`String` login) | Deletes an impersonation OAuth token (must be Site Admin user). | 
| `Task` | DeletePublicKey(`Int32` keyId) | Delete a public key (must be Site Admin user). | 
| `Task` | Demote(`String` login) | Demotes a site administrator to an ordinary user (must be Site Admin user). | 
| `Task<IReadOnlyList<PublicKey>>` | ListAllPublicKeys() | List all public keys (must be Site Admin user). | 
| `Task` | Promote(`String` login) | Promotes ordinary user to a site administrator (must be Site Admin user). | 
| `Task<UserRenameResponse>` | Rename(`String` login, `UserRename` userRename) | Rename an existing user (must be Site Admin user). | 
| `Task` | Suspend(`String` login) | Suspends a user (must be Site Admin user). | 
| `Task` | Unsuspend(`String` login) | Unsuspends a user (must be Site Admin user). | 


## `UserEmailsClient`

A client for GitHub's User Emails API.
```csharp
public class Octokit.UserEmailsClient
    : ApiClient, IUserEmailsClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<IReadOnlyList<EmailAddress>>` | Add(`String[]` emailAddresses) | Adds email addresses for the authenticated user. | 
| `Task` | Delete(`String[]` emailAddresses) | Deletes email addresses for the authenticated user. | 
| `Task<IReadOnlyList<EmailAddress>>` | GetAll() | Gets all email addresses for the authenticated user. | 
| `Task<IReadOnlyList<EmailAddress>>` | GetAll(`ApiOptions` options) | Gets all email addresses for the authenticated user. | 


## `UserGpgKeysClient`

A client for GitHub's UserUser GPG Keys API.
```csharp
public class Octokit.UserGpgKeysClient
    : ApiClient, IUserGpgKeysClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<GpgKey>` | Create(`NewGpgKey` newGpgKey) | Creates a new [Octokit.GpgKey](Octokit#gpgkey) for the authenticated user. | 
| `Task` | Delete(`Int32` id) | Deletes the GPG key for the specified Id. | 
| `Task<GpgKey>` | Get(`Int32` id) | View extended details of the [Octokit.GpgKey](Octokit#gpgkey) for the specified id. | 
| `Task<IReadOnlyList<GpgKey>>` | GetAllForCurrent() | Gets all GPG keys for the authenticated user. | 
| `Task<IReadOnlyList<GpgKey>>` | GetAllForCurrent(`ApiOptions` options) | Gets all GPG keys for the authenticated user. | 


## `UserInQualifier`

User type to filter search results
```csharp
public enum Octokit.UserInQualifier
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Username | Search by the username | 
| `1` | Email | Search by the user's email address | 
| `2` | Fullname | Search by the user's full name | 


## `UserIsLastOwnerOfOrganizationException`

Represents an error that occurs when trying to convert the  last owner of the organization to an outside collaborator
```csharp
public class Octokit.UserIsLastOwnerOfOrganizationException
    : ApiException, ISerializable, _Exception

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Message |  | 


## `UserIsNotMemberOfOrganizationException`

Represents an error that occurs when trying to convert a user  that is not a member of the organization to an outside collaborator
```csharp
public class Octokit.UserIsNotMemberOfOrganizationException
    : ApiException, ISerializable, _Exception

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Message |  | 


## `UserIsOrganizationMemberException`

Represents an error that occurs when trying to remove an  outside collaborator that is a member of the organization
```csharp
public class Octokit.UserIsOrganizationMemberException
    : ApiException, ISerializable, _Exception

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Message |  | 


## `UserKeysClient`

A client for GitHub's User Keys API.
```csharp
public class Octokit.UserKeysClient
    : ApiClient, IUserKeysClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<PublicKey>` | Create(`NewPublicKey` newKey) | Create a public key [Octokit.NewPublicKey](Octokit#newpublickey). | 
| `Task` | Delete(`Int32` id) | Delete a public key. | 
| `Task<PublicKey>` | Get(`Int32` id) | Retrieves the [Octokit.PublicKey](Octokit#publickey) for the specified id. | 
| `Task<IReadOnlyList<PublicKey>>` | GetAll(`String` userName) | Gets all verified public keys for a user. | 
| `Task<IReadOnlyList<PublicKey>>` | GetAll(`String` userName, `ApiOptions` options) | Gets all verified public keys for a user. | 
| `Task<IReadOnlyList<PublicKey>>` | GetAllForCurrent() | Gets all public keys for the authenticated user. | 
| `Task<IReadOnlyList<PublicKey>>` | GetAllForCurrent(`ApiOptions` options) | Gets all public keys for the authenticated user. | 


## `UserRename`

Describes the new login when renaming a user via the [Octokit.IUserAdministrationClient.Rename(System.String,Octokit.UserRename)](Octokit.IUserAdministrationClient.Rename(System.String,Octokit#userrename)) method.
```csharp
public class Octokit.UserRename

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | Login | The new username for the user | 


## `UserRenameResponse`

Represents the response information from a [Octokit.UserAdministrationClient.Rename(System.String,Octokit.UserRename)](Octokit.UserAdministrationClient.Rename(System.String,Octokit#userrename)) operation
```csharp
public class Octokit.UserRenameResponse

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | Message | Message indicating if the Rename request was queued | 
| `String` | Url | Url to the user that will be renamed | 


## `UsersClient`

A client for GitHub's Users API.
```csharp
public class Octokit.UsersClient
    : ApiClient, IUsersClient

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IUserAdministrationClient` | Administration | A client for GitHub's User Administration API | 
| `IUserEmailsClient` | Email | A client for GitHub's User Emails API | 
| `IFollowersClient` | Followers | A client for GitHub's User Followers API | 
| `IUserKeysClient` | GitSshKey | A client for GitHub's User Keys API | 
| `IUserGpgKeysClient` | GpgKey | A client for GitHub's UserUser GPG Keys API. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<User>` | Current() | Returns a [Octokit.User](Octokit#user) for the current authenticated user. | 
| `Task<User>` | Get(`String` login) | Returns the user specified by the login. | 
| `Task<User>` | Update(`UserUpdate` user) | Update the specified [Octokit.UserUpdate](Octokit#userupdate). | 


## `UsersSearchSort`

```csharp
public enum Octokit.UsersSearchSort
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Followers |  | 
| `1` | Repositories |  | 
| `2` | Joined |  | 


## `UserStar`

Represents additional information about a star (such as creation time)
```csharp
public class Octokit.UserStar

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `DateTimeOffset` | StarredAt | The date the star was created. | 
| `User` | User | The user associated with the star. | 


## `UserUpdate`

Represents updatable fields on a user. Values that are null will not be sent in the request.  Use string.empty if you want to clear a value.
```csharp
public class Octokit.UserUpdate

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Bio | This user's bio. | 
| `String` | Blog | URL for this user's blog. | 
| `String` | Company | The company this user's works for. | 
| `String` | DebuggerDisplay |  | 
| `String` | Email | This user's email. | 
| `Nullable<Boolean>` | Hireable | Tells if this user is currently hireable. | 
| `String` | Location | The geographic location of this user. | 
| `String` | Name | This user's full name. | 


## `Verification`

Represents a Signature Verification Object in Git Data Commit Payload.
```csharp
public class Octokit.Verification

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DebuggerDisplay |  | 
| `String` | Payload | The value that was signed. | 
| `StringEnum<VerificationReason>` | Reason | The reason for verified value. | 
| `String` | Signature | The signature that was extracted from the commit. | 
| `Boolean` | Verified | Does GitHub consider the signature in this commit to be verified? | 


## `VerificationReason`

```csharp
public enum Octokit.VerificationReason
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | ExpiredKey |  | 
| `1` | NotSigningKey |  | 
| `2` | GpgVerifyError |  | 
| `3` | GpgVerifyUnavailable |  | 
| `4` | Unsigned |  | 
| `5` | UnknownSignatureType |  | 
| `6` | NoUser |  | 
| `7` | UnverifiedEmail |  | 
| `8` | BadEmail |  | 
| `9` | UnknownKey |  | 
| `10` | MalformedSignature |  | 
| `11` | Invalid |  | 
| `12` | Valid |  | 


## `WatchedClient`

A client for GitHub's Watching API.
```csharp
public class Octokit.WatchedClient
    : ApiClient, IWatchedClient

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Boolean>` | CheckWatched(`String` owner, `String` name) | Check if a repository is watched by the current authenticated user. | 
| `Task<Boolean>` | CheckWatched(`Int64` repositoryId) | Check if a repository is watched by the current authenticated user. | 
| `Task<IReadOnlyList<Repository>>` | GetAllForCurrent() | Retrieves all of the watched [Octokit.Repository](Octokit#repository)(ies) for the current user. | 
| `Task<IReadOnlyList<Repository>>` | GetAllForCurrent(`ApiOptions` options) | Retrieves all of the watched [Octokit.Repository](Octokit#repository)(ies) for the current user. | 
| `Task<IReadOnlyList<Repository>>` | GetAllForUser(`String` user) | Retrieves all of the [Octokit.Repository](Octokit#repository)(ies) watched by the specified user. | 
| `Task<IReadOnlyList<Repository>>` | GetAllForUser(`String` user, `ApiOptions` options) | Retrieves all of the [Octokit.Repository](Octokit#repository)(ies) watched by the specified user. | 
| `Task<IReadOnlyList<User>>` | GetAllWatchers(`String` owner, `String` name) | Retrieves all of the watchers for the passed repository. | 
| `Task<IReadOnlyList<User>>` | GetAllWatchers(`Int64` repositoryId) | Retrieves all of the watchers for the passed repository. | 
| `Task<IReadOnlyList<User>>` | GetAllWatchers(`String` owner, `String` name, `ApiOptions` options) | Retrieves all of the watchers for the passed repository. | 
| `Task<IReadOnlyList<User>>` | GetAllWatchers(`Int64` repositoryId, `ApiOptions` options) | Retrieves all of the watchers for the passed repository. | 
| `Task<Boolean>` | UnwatchRepo(`String` owner, `String` name) | Unwatches a repository for the authenticated user. | 
| `Task<Boolean>` | UnwatchRepo(`Int64` repositoryId) | Unwatches a repository for the authenticated user. | 
| `Task<Subscription>` | WatchRepo(`String` owner, `String` name, `NewSubscription` newSubscription) | Watches a repository for the authenticated user. | 
| `Task<Subscription>` | WatchRepo(`Int64` repositoryId, `NewSubscription` newSubscription) | Watches a repository for the authenticated user. | 


## `WebHookConfigComparer`

```csharp
public class Octokit.WebHookConfigComparer
    : IEqualityComparer<KeyValuePair<String, String>>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Equals(`KeyValuePair<String, String>` x, `KeyValuePair<String, String>` y) |  | 
| `Int32` | GetHashCode(`KeyValuePair<String, String>` obj) |  | 


## `WebHookContentType`

The supported content types for payload serialization.
```csharp
public enum Octokit.WebHookContentType
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Form |  | 
| `1` | Json |  | 


## `WeeklyCommitActivity`

```csharp
public class Octokit.WeeklyCommitActivity

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IReadOnlyList<Int32>` | Days | The days array is a group of commits per day, starting on Sunday. | 
| `String` | DebuggerDisplay |  | 
| `Int32` | Total | Totally number of commits made this week. | 
| `Int64` | Week | The week of commits | 
| `DateTimeOffset` | WeekTimestamp |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | GetCommitCountOn(`DayOfWeek` dayOfWeek) | Get the number of commits made on any `System.DayOfWeek` | 


## `WeeklyHash`

```csharp
public class Octokit.WeeklyHash

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | A |  | 
| `Int32` | Additions |  | 
| `Int32` | C |  | 
| `Int32` | Commits |  | 
| `Int32` | D |  | 
| `String` | DebuggerDisplay |  | 
| `Int32` | Deletions |  | 
| `Int64` | W |  | 
| `DateTimeOffset` | Week |  | 


