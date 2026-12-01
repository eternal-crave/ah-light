# AH-Light

A first-person horror prototype in Unity 6. You walk an endless corridor while doors ahead of you open and let enemies out. Your only tool is a torch: keep the beam on an enemy long enough and it shrinks away; look away too early and it appears right in front of you.

## Architecture

The game runs in two scenes with two VContainer scopes. `Bootstrap` holds everything that has to survive a death. `Main`, the corridor, is loaded on top of it and thrown away on every restart. All game code is in [`Assets/_Project/Scripts/Runtime/`](Assets/_Project/Scripts/Runtime).

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 30, "rankSpacing": 35}}}%%
flowchart TB
  subgraph Boot["Bootstrap scene: BootstrapLifetimeScope, lives for the whole session"]
    direction LR
    BS[BootstrapState] --> LS[LoadingState] --> GS[GameplayState]
    GS -->|restart requested| RS[RestartState]
    RS -->|Main reloaded| GS
    SV["input, MessageHub,<br/>death counter, player,<br/>death screen"]
  end
  subgraph Level["Main scene: LevelLifetimeScope, child scope, rebuilt on restart"]
    direction LR
    LC[LevelController]
    SM[EnemySpawnManager] -->|opens| DR[Door] -->|Get| PL[EnemyPool] -->|Create| EF[EnemyFactory]
  end
  Boot -.->|"loads Main additively,<br/>reloads it on restart"| Level
```

Each enemy runs its own small state machine. **Patrol**: walk out of the door, wander the corridor, walk back into the wall. **Chase** starts when the player comes within detection range. **Stunned** starts when the torch beam hits a chasing enemy: after `torchStunDuration` seconds in the beam it disappears, but if the beam leaves it first, it teleports in front of the player and kills them.

## Design decisions

- **Two scopes, split by lifetime.** [`BootstrapLifetimeScope`](Assets/_Project/Scripts/Runtime/InjectionBase/BootstrapLifetimeScope.cs) registers the game state machine and its states, input, the message hub, the death counter, the player and the death screen. [`LevelLifetimeScope`](Assets/_Project/Scripts/Runtime/InjectionBase/LevelLifetimeScope.cs) is its child scope in `Main` and registers the level controller, the corridor loop, enemy spawning, `EnemyFactory` and `EnemyPool`. [`RestartState`](Assets/_Project/Scripts/Runtime/StateMachine/States/RestartState.cs) unloads `Main` and loads it again.
  *Why:* a restart rebuilds every level object, the pool and the spawn bookkeeping from scratch, so there is no reset code to forget, while the player, input and death count carry over.

- **States come from the container.** [`GameStateMachine`](Assets/_Project/Scripts/Runtime/StateMachine/GameStateMachine.cs) receives every registered `IState` in its constructor and keys them by type. Code moves on with `Enter<TState>(payload)`. Each state gets its own dependencies through the container: `GameplayState` takes the death screen, the message hub and the player, and `BootstrapState` and `RestartState` get the scene index through `WithParameter`.
  *Why:* adding a state is one registration line, the machine doesn't know what any state needs, and entering a state that was never registered throws instead of failing silently.

- **The level registers itself with the long-lived state.** `GameplayState` lives in the bootstrap scope, so the container can't hand it the level's `LevelController`: that object is destroyed on every restart. Instead [`LevelController`](Assets/_Project/Scripts/Runtime/Gameplay/LevelController.cs) passes itself to `GameplayState` when the child scope injects it, and [`GameplayState`](Assets/_Project/Scripts/Runtime/StateMachine/States/GameplayState.cs) waits for it with an R3 `EveryUpdate().Where(...).Take(1)` if gameplay starts first.
  *Why:* the persistent side never holds a reference into a scene it doesn't own, and the order in which the scene and the state come up doesn't matter.

- **Pool, then factory, then container.** [`EnemyPool`](Assets/_Project/Scripts/Runtime/Enemy/EnemyPool.cs) wraps Unity's `ObjectPool<T>`. Its create callback calls [`EnemyFactory`](Assets/_Project/Scripts/Runtime/Enemy/EnemyFactory.cs), which instantiates through VContainer's `IObjectResolver`, so a new enemy gets its `[Inject]` dependencies like any object placed in the scene. The get and release callbacks reset the NavMeshAgent, the scale and the AI state ([`EnemyControllerBase`](Assets/_Project/Scripts/Runtime/Enemy/EnemyControllerBase.cs)).
  *Why:* every door that opens takes an enemy, and every enemy that walks into a wall or fades in the torch gives one back. Reusing them saves an instantiate and a destroy per door, and creating through the resolver keeps injection working for objects made at runtime.

- **Events between systems, flags inside the AI.** The torch only tells an enemy whether it is in the beam ([`Torch`](Assets/_Project/Scripts/Runtime/Player/Torch.cs) calls `SetTorchZonePresence`); the enemy's [states](Assets/_Project/Scripts/Runtime/Enemy/States) decide what that means. Outcomes other systems care about go through the message hub: an enemy publishes `PlayerKilledEvent`, [`PlayerDeathHandler`](Assets/_Project/Scripts/Runtime/Player/PlayerDeathHandler.cs) plays the death sequence and publishes `RestartRequestedEvent`, and `GameplayState` switches to `RestartState`. MonoBehaviour subscribers use `SubscribeSafe` from [`MessageHubExtensions`](Assets/_Project/Scripts/Runtime/Helpers/MessageHubExtensions.cs), which unsubscribes on the owner's `OnDestroy` or `OnDisable` through R3.
  *Why:* enemies don't reference the UI, the death counter or the state machine, and a subscription can't outlive the object that made it.

## How it was made

Built in November 2025, partly written with AI agents.

## Getting started

1. Open the project in Unity 6000.2.6f2.
2. Open `Assets/_Project/Scenes/Bootstrap.unity` and press Play. In the editor, pressing Play in any scene loads `Bootstrap` first.
3. Controls: WASD or the arrow keys to move, the mouse to look, Left Shift to sprint, F to switch the torch on and off.

Built with URP, VContainer, R3, Easy.MessageHub, DOTween, NaughtyAttributes, the Input System and AI Navigation (NavMesh).
