# Publish android library as GitHub package [Obsolete]

- Create `github.properties` file in your project root folder and add below values into `github.properties` file

```java 
gpr.usr=GITHUB_USER
gpr.key=GITHUB_TOKEN
```
- Make sure `github.properties` file is added to gitIgnore
- Create github developer token with `package write` , `repo` permissions
- Replace `GITHUB_USER` and `GITHUB_TOKEN` with github username and developer token
- Increment version code inside `publications` gradle block
- Run `gradle publish`