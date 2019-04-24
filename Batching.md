# Make Batch Requests to Microsoft Graph!
Learn more about [json batching in this doc](https://docs.microsoft.com/en-us/graph/json-batching)
## 1. Create MSBatch Request Steps (examples below)
```java
Request requestGetMe = new Request.Builder().url("https://graph.microsoft.com/v1.0/me/").build();
List<String> arrayOfDependsOnIdsGetMe = null;
MSBatchRequestStep stepGetMe = new MSBatchRequestStep("1", requestGetMe, arrayOfDependsOnIdsGetMe);
```
```java
Request requestGetMePlannerTasks = new Request.Builder().url("https://graph.microsoft.com/v1.0/me/planner/tasks").build();
List<String> arrayOfDependsOnIdsGetMePlannerTasks = Arrays.asList("1");
MSBatchRequestStep stepMePlannerTasks = new MSBatchRequestStep("2", requestGetMePlannerTasks, arrayOfDependsOnIdsGetMePlannerTasks);
```
```java
String body = "{" + 
		"\"displayName\": \"My Notebook\"" + 
		"}";
RequestBody postBody = RequestBody.create(MediaType.parse("application/json"), body);
Request requestCreateNotebook = new Request
	.Builder()
        .addHeader("Content-Type", "application/json")
	.url("https://graph.microsoft.com/v1.0/me/onenote/notebooks")
	.post(postBody)
	.build();
MSBatchRequestStep stepCreateNotebook = new MSBatchRequestStep("3", requestCreateNotebook, Arrays.asList("2"));
```
## 2. Create MSBatch Request Content and get content
```java
List<MSBatchRequestStep> steps = Arrays.asList(stepGetMe, stepMePlannerTasks, stepCreateNotebook);
MSBatchRequestContent requestContent = new MSBatchRequestContent(steps);
String content = requestContent.getBatchRequestContent();
```
## 3. Make call to $batch endpoint
```java
OkHttpClient client = HttpClients.createDefault(auth);
Request batchRequest = new Request
	.Builder()
	.url("https://graph.microsoft.com/v1.0/$batch")
	.post(RequestBody.create(MediaType.parse("application/json"), content))
	.build();
Response batchResponse = client.newCall(batchRequest).execute();
```
## 4. Create MSBatch Response Content
```java
MSBatchResponseContent responseContent = new MSBatchResponseContent(batchResponse);
Response responseGetMe = responseContent.getResponseById("1");
// Use the response of each request
```