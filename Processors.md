_Processors_ provide orchestrations in the system [[core]].

* They generally form the command API for the system core.
* They define the [[business transaction]] boundaries. 
* They often coordinate operations between multiple [[aggregates]].
* 

In the **ork** model, processors are considered part of the domain.

##PietroFi Implementation

[[PietroFi]] is an **ork** tool that transforms ordinary C# process code into robust [[state machine]]s that can be hosted by the [[Pietro Core]].

To create a processor, just create a C# class. There are a few requirements for processor classes:

* must be `public partial` and derived directly from `PietroFi.Processor`.
* must accept an `IMessageContext` in its constructor(s) and passes it the base class.
* must not define properties.
* must define any fields as `private readonly`.

````C#
public sealed partial class MyProcessor : Processor
{
  public MyProcessor(IMessageContext context) : base(context)
  {
  }
}
````