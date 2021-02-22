# Triggers

1. Every object should only have one trigger.
2. Triggers should contain no business logic.
3. Triggers should execute in all contexts.
4. Triggers should call one Object Handler class using the DispatchTriggerHandler.dispatchHandlerToFire() method.
5. Trigger Names should be the first 33 characters of the Object API Name (excluding the __c for custom objects), followed by the word 'Trigger'.

```Apex
trigger AccountTrigger on Account (
  before insert, 
  before update, 
  before delete, 
  after insert, 
  after update, 
  after delete, 
  after undelete
) {
    DispatchTriggerHandler.dispatchHandlerToFire(
      new AccountTriggerHandler(), 
      Bypass_Triggers__mdt.Account_Bypass__c
    );
}
```

***

# Object Classes

1. Each Object should have one Object Handler Class.
2. That Object handler class should extend TriggerHandlerExtension and implement TriggerHandlerInterface
3. Object Handler class names should be the first 26 characters of the Object API Name (excluding the __c for custom objects), followed by the word 'TriggerHandler'. In the event that this naming convention does not accurately reflect the object, the first 32 characters of the Object API Name followed by 'TrigHdlr' is also acceptable.
4. Object Handler classes should have public methods that match all trigger contexts.


# Batch Classes

# Scheduled Classes

# Future Annotated Methods

# Queuable Interface Methods