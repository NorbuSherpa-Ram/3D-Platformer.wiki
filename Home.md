# 3D platformer 

## Introduction 
This document outlines the technical implementation and features used in the development of a 3D platformer game prototype. The game involves the player collecting coins, navigating platforms, and using advanced movement abilities such as dashing, sliding, wall-running, and wall-jumping. This project leverages several key features of Unity to ensure optimized performance, user feedback, and modular system design.

#  Gameplay Mechanics

## Player Movement
Basic Controls: The player can move using the WASD keys.
* W: Move forward
* A: Move left
* S: Move backward
* D: Move right

* Sprinting: The player can Sprint by pressing left-shift key while while walking.
* Jumping: The player can jump using the Spacebar key. Jumping can be combined with other mechanics, like wall-running and wall-jumping.
* Dashing: Pressing F allows the player to dash forward. The dash can be used to quickly avoid obstacles or reach distant platforms.
* Sliding: Pressing C triggers a slide action. The player can slide under obstacles or while moving downhill for extra speed.
* Wall-Running: The player can wall-run by jumping onto a wall and holding the forward input (W key). The wall-run is initiated when the player touches the wall mid-air and continues as long as the forward key is pressed and the player has momentum and not grounded.
* Wall-Jumping: After wall-running, the player can jump off the wall to reach higher platforms or avoid falling.

## Objective: Collect Coins
Coins: Scattered throughout each level, the player's main goal is to collect as many coins as possible. Coins are placed in strategic locations, encouraging the player to explore the level fully and use their movement abilities.
Score: Each coin collected contributes to the player’s overall score for the level.

# Tools and Techniques Used

## 1. Occlusion Culling
Occlusion culling was implemented to optimize rendering performance. By ensuring that objects not visible to the camera (e.g., behind walls) are not rendered, the game maintains a smooth frame rate even in complex scenes.
Benefit: This significantly reduces the rendering load, especially in larger levels with multiple platforms and objects.

## 2. Camera Shake
Camera shake was added to enhance feedback for certain actions, such as dashing or landing from a high jump. A subtle shake effect helps immerse the player and makes actions feel more impactful.

## 3. Postprocessing and Particles for Feedback
Distortion effects were implemented to provide visual feedback during special actions like dashing or sliding. 

## 4. Hierarchical State Machine
The player’s movement and abilities (walking, jumping, dashing, sliding, wall-running, wall-jumping) were managed through a state machine.

### Base State 

```using UnityEngine;

public abstract class PlayerState
{
    protected PlayerStateMachine playerStateMachine;
    protected PlayerController player;

    private string animBoolName;

    protected CharacterController characterController;

    protected float xInput;
    protected float yInput;
    protected float stateTimer;


    protected bool triggerCall;

    public PlayerState(PlayerController _player, PlayerStateMachine _playerStateMachine, string _animBoolName)
    {
        this.playerStateMachine = _playerStateMachine;
        this.player = _player;
        this.animBoolName = _animBoolName;
    }
    public virtual void Enter()
    {
        player.m_Animator.SetBool(animBoolName, true);
        characterController = player.m_CharacterController;
        triggerCall = false;
    }
    public virtual void Update()
    {
        if (stateTimer > 0)
            stateTimer -= Time.deltaTime;

        xInput = Input.GetAxisRaw("Horizontal");
        yInput = Input.GetAxisRaw("Vertical");

        player.m_Animator.SetFloat("yVelocity", characterController.velocity.y);


    }
    public virtual void Exit()
    {
        player.m_Animator.SetBool(animBoolName, false);
    }

    public virtual void AnimationFinishTrigger()
    {
        triggerCall = true;
    }
}
```
### State Machine 
```
using System;

public class PlayerStateMachine
{
    public PlayerState currentState { get; private set; }

    //Initilized First Sttate 
    public void Initilization(PlayerState _newState)
    {
        currentState = _newState;
        currentState.Enter();
    }
    //Update CurrentState
    public void ExecuteState()
    {
        currentState.Update();
    }
    // Exit Current State //Change  CurrentState // Enter  New State 
    public void ChangeState(PlayerState _newState)
    {
        currentState.Exit();
        currentState = _newState;
        currentState.Enter();
    }

    internal void ChangeState(object slideState)
    {
        throw new NotImplementedException();
    }
}
```

## 5. Observer pattern for UI ( Evets, Delegate , EventArgs for UI ) 
A Unity event-driven system was used for managing UI interactions, such as updating the coin counter . By using events, the UI system was decoupled from the gameplay logic, making the code more flexible and reusable.

### Coin Collect Event trigger

```    private void OnTriggerEnter(Collider other)
    {
        //PASS COIN VALUE AS EVENT ARGS IF DIFFRENT COIN HAVE DIFFRENT VALUE 
        OnAnyCoinCollect?.Invoke(this, EventArgs.Empty);
        PlayClip();
        Destroy(this.gameObject);
    }
```

### Event Subscribe by Coin UI
```
    private void Start()
    {
        currencyManager = FindFirstObjectByType<CurrencyManager>();

        if (currencyManager != null)
            currencyManager.OnCoinUpdate += CurrencyManager_OnCoinUpdate;

        UpdateCoinText();
    }

   //Subscribe Event 
   private void CurrencyManager_OnCoinUpdate(object sender, EventArgs e)
   {
       UpdateCoinText();
   }

   private void UpdateCoinText()
   {
      //Update text 
   }
```



# Assets Used

## 1. Mixamo (Animations)
 Used Mixamo to implement character animations such as running, jumping, dashing, sliding, and other movement-related actions.
Benefit: Streamlined the animation process by utilizing high-quality pre-made animations, allowing for faster prototyping and iteration.

## 2. DoTween (Animation and Delay Call)
Description: DoTween was used for smooth animation transitions and to handle delays in various game actions.
Animation: Simplified the handling of camera movements, UI animations, and in-game object animations.
DelayCall: Used to execute actions after a delay, such as initiating cooldowns after dashes or timed events.
Benefit: Optimized animation management, making it easy to script dynamic movement, camera effects, and time-based events.

## 3. MoreMountains Feel (Feedback)
Description: Integrated MoreMountains Feel to handle various types of player feedback, including camera shake, vibrations, and other effects triggered by in-game actions like jumping or collecting coins.
Benefit: Enhanced the game’s responsiveness and feedback loop, providing players with a more immersive experience through subtle visual and tactile cues.
