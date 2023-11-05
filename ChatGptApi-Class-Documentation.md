# ChatGptApi Class Documentation

## Overview
The `ChatGptApi` class provides an interface for interacting with OpenAI's ChatGPT API. It enables sending and receiving messages, maintaining the context of the conversation, and managing dialogue states.

## Namespace
```csharp
 FractalGPT.SharpGPTLib.API.ChatGPT
```

## Dependencies
- System
- System.Net.Http
- System.Net.Http.Headers
- System.Net.Http.Json
- System.Threading.Tasks
- FractalGPT.SharpGPTLib.Prompts

## Constructors


```csharp
 ChatGptApi(string key, string modelName = "gpt-3.5-turbo", string prompt = null, double t = 0.7)
```
Initializes a new instance of the `ChatGptApi` class.
- `key`: API key for authentication.
- `modelName`: The model to use for responses. Default is "gpt-3.5-turbo".
- `prompt`: Initial prompt for the dialogue. If `null`, a default prompt is used.
- `t`: Temperature parameter for the API. Defaults to 0.7.

## Methods

### Async Methods

```csharp
Task<ChatCompletionsResponse> SendAsync(string text)
```

Sends text asynchronously to ChatGPT and receives a response while maintaining dialogue context.
- `text`: The text message to send.
- Returns: A `ChatCompletionsResponse` object containing the API's response.

```csharp
Task<string> SendAsyncReturnText(string text)
```
Sends text asynchronously to ChatGPT and returns only the text content of the response.
- `text`: The text message to send.
- Returns: The text content of ChatGPT's response.

### Synchronous Methods

```csharp
ChatCompletionsResponse Send(string text)
```

Sends text synchronously to ChatGPT and receives a response while maintaining dialogue context.
- `text`: The text message to send.
- Returns: A `ChatCompletionsResponse` object containing the API's response.

```csharp
string SendReturnText(string text)
```

Sends text synchronously to ChatGPT and returns only the text content of the response.
- `text`: The text message to send.
- Returns: The text content of ChatGPT's response.

### Other Methods

```csharp
void ClearContext()
```
Clears the current dialogue context, preserving the initial system prompt.

```csharp
void SetPrompt(string prompt)
```

Sets a new system prompt and resets the context.
- `prompt`: The new system prompt to set.

## Remarks
- The class is marked as `[Serializable]`.
- It implements the `IText2TextChatAPI` interface.
- A static readonly field `ApiUrl` holds the URL for the API endpoint.

## Examples

### Initializing the API
```csharp
string apiKey = "your_api_key";
ChatGptApi chatApi = new ChatGptApi(apiKey);
```

### Sending a Message Asynchronously
```csharp
string userMessage = "Hello, how are you?";
ChatCompletionsResponse response = await chatApi.SendAsync(userMessage);
Console.WriteLine(response.Choices[0].Message.Content);
```

### Clearing Context
```csharp
chatApi.ClearContext();
```

### Changing the Prompt
```csharp
string newPrompt = "The following is a conversation with an AI assistant.";
chatApi.SetPrompt(newPrompt);
```