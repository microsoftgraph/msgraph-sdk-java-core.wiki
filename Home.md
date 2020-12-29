## Welcome to the MSGraph Sdk Java core library wiki!
### Middlewares provided by core
1. Retry handler
2. Redirect handler
3. Authentication handler

### Using AuthenticationHandler
Create an instance of authProvider in android using [msgraph-sdk-android-auth](https://github.com/microsoftgraph/msgraph-sdk-android-auth) or java desktop [msgraph-sdk-java-auth](https://github.com/microsoftgraph/msgraph-sdk-java-auth)
Once you get authProvider instance use it to make client
```java
OkHttpClient client = HttpClients.createDefault(authProvider);
```
### Creating Client
#### 1. Client with default middlewares, default options and user provided authProvider
```java
OkHttpClient client = HttpClients.createDefault(authProvider);
```
#### 2. Client with custom middlewares
```java
Builder clientBuilder = HttpClients.custom();
clientBuilder.addInterceptor(middleware1); // middleware1 implements Interceptor
clientBuilder.addInterceptor(middleware2); // middleware2 implements Interceptor
clientBuilder.addNetworkInterceptor(middleware3) // // middleware3 implements Interceptor
OkHttpClient client = clientBuilder.build(); // Build the client
```

### Using RetryOptions at request level
```java
IShouldRetry shouldRetry = new IShouldRetry() {
	@Override
	public boolean shouldRetry(long delay, int executionCount, Request request, Response response) {
		boolean retry  = true;
		// your logic to retry or not
                // this function gets called if we have to retry
		return retry;
	}
};
int maxRetries = 5; // any value suitable less than 10
long delay = 6; // any value less tha 180 seconds
RetryOptions retryOptions = new RetryOptions(shouldRetry, maxRetries, delay);
Request request = new Request.Builder()
		.tag(RetryOptions.class, retryOptions) // add request level retry options with custom values
		.url("url")
                .build();
```

> Note: due the the way OkHttp interceptors are designed, an error will only be returned if all the retry attempts for a request fail. No errors will be returned for previous unsuccessful attempts if one attempt completes successfully.

### Using RedirectOptions at request level
```java
IShouldRedirect shouldRedirect = new IShouldRedirect() {
	@Override
	public boolean shouldRedirect(Response response) {
		boolean redirect = true;
		// logic to decide to redirect or not
		return redirect;
	}
};
int maxRedirects = 10; // any value <= 20
RedirectOptions redirectOptions = new RedirectOptions(maxRedirects, shouldRedirect);
		
Request request = new Request.Builder()
		.tag(RedirectOptions.class, redirectOptions) // add request level redirect options with custom values
		.url("url").build();
```
### Client level options
```java
Builder clientBuilder = HttpClients.custom();
clientBuilder.addInterceptor(new RetryHandler(retryOptions)); // retryOptions is custom retry options
clientBuilder.addInterceptor(new RedirectHandler(redirectOptions)); // redirectOptions is custom redirect options
clientBuilder.addInterceptor(new AuthenticationHandler(authProvider));
OkHttpClient client = clientBuilder.build();
```
### Using custom AuthProvider
Implement interface ICoreAuthenticationProvider
```java
ICoreAuthenticationProvider authProvider = new ICoreAuthenticationProvider() {
	@Override
	public Request authenticateRequest(Request request) {
		String accessToken = null;
		// Logic to get access token
		Request authenticatedRequest = request
				.newBuilder()
				.addHeader("Authorization", "Bearer "+accessToken)
				.build();
		return authenticatedRequest;
	}
};
OkHttpClient client = HttpClients.createDefault(authProvider);
```
### Make calls to MSGraph 
Example : get your info
```java
Request request = new Request.Builder().url("https://graph.microsoft.com/v1.0/me/").build();

client.newCall(request).enqueue(new Callback() {
	@Override
	public void onResponse(Call call, Response response) throws IOException {
		String responseBody = response.body().string();
		// Your processing with the response body 
	}
			
	@Override
	public void onFailure(Call call, IOException e) {
		e.printStackTrace();
	}
});
```
### Batching requests
To learn how to use batching [MSGraph Batching](https://github.com/microsoftgraph/msgraph-sdk-java-core/wiki/Batching)