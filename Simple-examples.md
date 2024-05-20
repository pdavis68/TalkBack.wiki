TalkBack is meant to be very simple to use.

You inject the ILLM and IProviderActivator into the class that's using it. 

```csharp

public class MyClass
{
   private readonly ILLM _llm;
   private readonly IConversationContext _conversationContext;

   public MyClass(ILLM llm, IProviderActivator providerActivator)
   {
      _llm = llm;
      var provider = providerActivator.CreateProvider<OpenAIProvider>();
      provider.InitProvider(new OpenAIOptions()
      {
         ApiKey = "<your key here>",
         Model = "gpt-4-turbo"
      });
      _conversationContext = provider.CreateNewContext();
   }
}
```

At this point, the object is ready to use. The interface for ILLM is:

```csharp
public interface ILLM
{
    void SetProvider(ILLMProvider provider);
    IConversationContext? CreateNewContext();
    Task StreamCompletionAsync(ICompletionReceiver receiver, string prompt, IConversationContext? context = null);
    Task<IModelResponse> CompleteAsync(string prompt, IConversationContext? context = null);
}
```


From here you can chat either blocking or streaming. Context is optional. If you don't include a context object, then there will be no recollection from one completion to the next. Each chat message will exist in isolation. To use context, simply create one with `ILLMProvider.CreateNewContext()` and pass that same context to every call to either `StreamCompletionAsync()` or `CompleteAsync()`, and it will maintain the conversation history and automatically include it in calls.

The non-streaming version is as simple as this:

```csharp
var result = await _llm.CompleteAsync("Hello assistant.", _conversationContext);
string responseText = result.Response;
```


Streaming requires that you have a class that implements the ICompletionReceiver interface:


```csharp

public class MyClass : ICompletionReceiver
{
   private readonly ILLM _llm;
   private readonly IConversationContext _conversationContext;
   private string _llmResponse = string.Empty;

   public MyClass(ILLM llm, IProviderActivator providerActivator)
   {
      _llm = llm;
      var provider = providerActivator.CreateProvider<OpenAIProvider>();
      provider.InitProvider(new OpenAIOptions()
      {
         ApiKey = "<your key here>",
         Model = "gpt-4-turbo"
      });
      _conversationContext = provider.CreateNewContext();
   }

   public async Task ReceiveCompletionPartAsync(IModelResponse response, bool final)
    {
        if (!final) // final contains a copy of the entire response that was streamed.
        {
            Console.Write(response.Response);
        }
        return;
    }
}
```
