On Android, the ADAL package requires a small addition to the Activity that is going to show the login. The login view itself is started with [StartActivityForResult](https://developer.xamarin.com/recipes/android/fundamentals/activity/start_activity_for_result/). To handle the result from the ADAL login page, you will need to override the `OnActivityForResult` method and pass the result to the Xablu ADAL component to handle:

    protected override void OnActivityResult(int requestCode, Result resultCode, Intent data)
    {
        CrossAdal.Current.OnActivityResult(requestCode, resultCode, data);
    }

If this code is omitted, the call to `await CrossAdal.Current.EnsureUserLoggedIn()` will not return.