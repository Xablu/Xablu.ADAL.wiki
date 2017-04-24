In most situations, you would like your application to ask the user to login only once. Every next startup, you want the login to take place silently and only show the login view again after the user actively logged out or if the login session was invalidated or expired in the Active Directory environment.

The Xablu ADAL component contains a default implementation that will persist the login cache in memory as long as the application is active. This means that the user does will need to login again after as the application was not killed. This can be avoided by setting a custom persistence handler that implements the `IAdalPersistence` interface, e.g.:

    CrossAdal.Current.Persistence = new AkavachePersistence();


    class AkavachePersistence : IAdalPersistence
    {
        public async Task PersistTokenCache(byte[] data)
        {
            await BlobCache.Secure.Insert("tokenCache", data).ToTask().ConfigureAwait(false);
        }

        public async Task PersistUserId(string userId)
        {
            await BlobCache.Secure.InsertObject("userId", userId).ToTask().ConfigureAwait(false);
        }

        public async Task RemoveTokenCache()
        {
            await BlobCache.Secure.Invalidate("tokenCache").ToTask().ConfigureAwait(false);
        }

        public async Task RemoveUserId()
        {
            await BlobCache.Secure.Invalidate("userId").ToTask().ConfigureAwait(false);
        }

        public async Task<byte[]> RetrieveTokenCache()
        {
            return await BlobCache.Secure.Get("tokenCache").ToTask().ConfigureAwait(false);
        }

        public async Task<string> RetrieveUserId()
        {
            return await BlobCache.Secure.GetObject<string>("userId").ToTask().ConfigureAwait(false);
        }
    }

