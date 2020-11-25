## Using Game Event system

## Subscribe to an event

```cs
void Start()
{
	GameEvents.current.level.OnLevelStart += StartTheLevel;
}

void StartTheLevel(){
	//Code to trigger by event
}
```

## Unsubscribe to an event

```cs
void OnDestroy()
{
	GameEvents.current.level.OnLevelStart -= StartTheLevel;
}

void StartTheLevel(){
	//Code to trigger by event
}
```

## Trigger an event

```cs
void PlayerGotHit()
{
	GameEvents.current.player.GotHit();	
}
```

