# User Guide
Just inject an [OAuth2Manager](../blob/master/org.nibiru.oauth.core/src/main/java/org/nibiru/oauth/core/api/OAuth2Manager.java) and call the `authenticate`method:

```
public class OAuth2Example {
    private final OAuth2Manager oAuth2Manager;

    @Inject
    public OAuth2Example(OAuth2Manager oAuth2Manager) {
        this.oAuth2Manager = checkNotNull(oAuth2Manager);
    }

    public void doSomething() {
        OAuth2App app = new OAuth2AppImpl(OAuth2Providers.OFFICE365,
                "12341bfb7-6548a8-8521-25d1-34da04a654a2",
                "https://mydomain.com/response",
                "openid+https://outlook.office.com/user.readbasic.all",
                null);

        oAuth2Manager.authenticate(app)
                .then((oAuthResponse) -> {
                    // Use the auth code to do the login...
                    myLoginComponent.login(oAuthResponse.getCode());
                })
                .capture(error -> {
                    // Show exception...
                });

    }
}
```

The `OAuth2App` instance provides all the OAuth2 parameters, such as URLs, client ID, scope, etc. You can make it injectable as well.