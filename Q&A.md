### Why do I have an error related HttpClient?

HttpClient used in `Octokit.GraphQL.NET` does not work properly for users using Windows 11 Dev/Beta versions with `TLS` and `SSL` settings disabled. https://github.com/FluentHub/FluentHub/issues/169
</br>Try: `Win+R` > `inetcpl.cpl` > `Advanced` tab > enable all `TLS` and `SSL` versions > restart

![image](https://user-images.githubusercontent.com/99880210/164863685-27770148-4c68-4920-bf87-8c0dd2b0272f.png)

### Why FluentHub, downloaded from Microsoft Store and GitHub Releases, encounter an exception displayed 'Select() is not support'?

Upon checking, there was no problem with authentication, and there was a problem with the code that was getting the user's information at the time of authentication. But this wasn't an exception caused by our code, it was caused by [Octokit.GraphQL.](https://github.com/octokit/octokit.graphql.net) So the lead developer [reported it to the GitHub Octokit.GraphQL team](https://github.com/octokit/octokit.graphql.net/issues/262), but the project had seemingly been abandoned as he hadn't received a reply for over a week. We didn't want to support a non-maintainable project, and we came up with a new solution, but the cost of utilising this idea would be huge and it would make the code utterly verbose.

**Update (7/24/2022)**
This problem should not occur after published v0.3.3

