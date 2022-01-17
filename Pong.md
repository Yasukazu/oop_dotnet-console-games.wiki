### Game Loop
##  Interval timer

## Task Cancellation
just after "Task.Wait" , check the cancellation token.
```csharp
if(!ctoken.IsCancellationRequested){
```