# Event system
The event system is made so that code can get triggered when something happens.
You can subscribe to an event and when the event has triggered the method that was subscribed will be called.

# Events

## Player
|Event name|Description|Input|
|:--|:--|:--|
|`OnPlayerLevelUp`|Is triggered when the player levels up|`None`|
|`OnAbilityCooldownStart`|Is triggered when ability cooldown starts|`int` id|
|`OnAbilityCooldownEnd`|Is triggered when ability cooldown ends|`int` id|
|`OnDamageEnemy`|Is triggered when the player hits an enemy|`None`|

## Level
|Event name|Description|Input|
|:--|:--|:--|
|`OnLevelStart`|Is triggered when the level starts and the player gets controll|`None`|
|`OnLevelEnd`|Is triggered when the level ends and the player loses controll|`None`|

## Spawn
|Event name|Description|Input|
|:--|:--|:--|
|`OnEnemySpawnTriggerEnter`|Is triggered when the player enters an enemy spawn trigger|`int` id|

## UI
|Event name|Description|Input|
|:--|:--|:--|
||||

## Enemy
|Event name|Description|Input|
|:--|:--|:--|
||||

# Using Game Event system
How to use different parts of the event system.

To use the event system you need to include the event system namespace
```cs
using EventSystem;
```

## Subscribe to an event

```cs
void Start()
{
	GameEvents.current.eventChategory.OnEventName += DoSomething;
}

void DoSomething(){
	//Code to get trigger by event
}
```

## Subscribe to an event with input

```cs
void Start()
{
	GameEvents.current.eventChategory.OnEventName += DoSomething;
}

//The subscribed method needs to have an input of the type that the event has
void DoSomething(int id){
	//Code to get trigger by event
}
```

## Unsubscribe to an event

```cs
void OnDestroy()
{
	GameEvents.current.eventChategory.OnEventName -= DoSomething;
}

void DoSomething(){
	//Code to get trigger by event
}
```

## Trigger an event

```cs
void SomethingHappend()
{
	GameEvents.current.eventChategory.SomethingHappend();	
}
```

## Create an event

```cs
public class EventChategory
{
	public event Action OnSomethingHappend;
	public void SomethingHappend()
	{
		OnSomethingHappend?.Invoke();
	}
}
```


Created by @lolmanQ
