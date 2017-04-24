The Xablu ADAL component needs a valid configuration in order to start the login process. This configuration has to be provided before any login validation can take place. Best practice is to provide it during your app start:

    CrossAdal.Current.Configure(new AdalConfiguration
    {
        //authentication context to connect to for retrieving a token
        "https://login.microsoftonline.com/mytenant.onmicrosoft.com",

        // client that is asking for access
        "7226D655-D555-44C9-A22F-07F7C6C31F9C",

        // uri where the user is redirected after successful login
        new Uri("https://myapp.myorg.com"),

        // requested resource to gain access to
        "https://myresource.myorg.com/"
    });

