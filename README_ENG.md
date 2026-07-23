# How to Control ScreenFade in Unity

This component provides screen fade-in, fade-out, and blackout control in Unity.

It can be used for:

- VR applications
- Experimental environments
- Scene transitions
- Visual stimulus control

This repository utilizes the `ScreenFade` implementation originally included in the Meta Oculus SDK.

---

# Features

- Full-screen fade-in control
- Full-screen fade-out control
- Instant blackout with arbitrary transparency
- Adjustable fade duration
- Visual masking before and after experimental stimuli
- Screen transition control in VR environments

---

# Installation

## 1. Add the Script

Add `ScreenFade.cs` to your Unity project.

Example:

```
Assets/
└── WorkSpace/
    └── Scripts/
        └── ScreenFade.cs
```

---

## 2. Attach to a GameObject

Create an empty GameObject in the Unity Editor.

Example:

```
Hierarchy
    > Main Camera
        > ScreenFadeController
```

Attach:

```
ScreenFade.cs
```

to the created GameObject using **Add Component**.

---

## 3. Initial Settings

The following parameters can be configured from the Inspector.

| Parameter | Description | Default |
| --- | --- | --- |
| Fade Time | Fade transition duration | 2 seconds |
| Fade Color | Color used for fading | Black |
| Fade On Start | Automatically fade in at startup | Enabled |

---

# Basic Usage

## Fade In

Transitions from a blackout state to the normal display.

```csharp
ScreenFade.instance.FadeIn();
```

Behavior:

```
Black screen
    |
    | Fade In
    ↓
Normal display
```

---

## Fade Out

Transitions from the normal display to a blackout state.

```csharp
ScreenFade.instance.FadeOut();
```

Behavior:

```
Normal display
    |
    | Fade Out
    ↓
Black screen
```

---

# Blackout Control

## Instant Blackout

The screen transparency can be changed immediately without using a fade transition.

```csharp
ScreenFade.instance.BlackOut(1.0f);
```

Alpha values:

| Value | State |
| --- | --- |
| 0.0 | Fully visible |
| 0.5 | Semi-transparent black |
| 1.0 | Complete blackout |

Example:

```csharp
// 50% visual occlusion
ScreenFade.instance.BlackOut(0.5f);
```

---

## Release Blackout

To immediately remove the blackout:

```csharp
ScreenFade.instance.SetExplicitFade(0.0f);
```

Alternatively:

```csharp
ScreenFade.instance.FadeIn();
```

can be used.

---

# Toggle Blackout

To toggle between normal display and blackout states, maintain the current state using a management class.

Example:

```csharp
private bool isBlack = false;


public void ToggleBlackout()
{
    if(isBlack)
    {
        ScreenFade.instance.FadeIn();
        isBlack = false;
    }
    else
    {
        ScreenFade.instance.FadeOut();
        isBlack = true;
    }
}
```

Behavior:

```
Normal display
    ↓
Toggle
    ↓
Blackout
    ↓
Toggle
    ↓
Normal display
```

---

# Scene Transition Example

Example usage during scene transitions:

```csharp
IEnumerator ChangeScene()
{
    ScreenFade.instance.FadeOut();

    yield return new WaitForSeconds(2.0f);

    UnityEngine.SceneManagement.SceneManager.LoadScene("NextScene");

    yield return new WaitForSeconds(1.0f);

    ScreenFade.instance.FadeIn();
}
```

---

# Experimental Use Example

For VR experiments or visual stimulus presentation, the following workflow can be used.

```
Participant preparation
↓
Blackout
↓
Stimulus preparation
↓
Fade In
↓
Stimulus presentation
↓
Fade Out
↓
Next trial
```

Example:

```csharp
IEnumerator TrialStart()
{
    ScreenFade.instance.FadeOut();

    yield return new WaitForSeconds(1.0f);

    PrepareStimulus();

    ScreenFade.instance.FadeIn();

    StartExperiment();
}
```

---

# API Reference

| Function | Description |
| --- | --- |
| `FadeIn()` | Transition from black screen to normal display |
| `FadeOut()` | Transition from normal display to black screen |
| `BlackOut(alpha)` | Immediately set blackout transparency |
| `SetExplicitFade(alpha)` | Directly set fade transparency |
| `SetUIFade(alpha)` | Set UI-related fade transparency |

---

# VR Usage Notes

For VR applications, verify the following:

- XR Plugin Management is enabled
- Camera settings are correctly configured
- The fade object is rendered by the target camera
- The Render Queue is higher than other UI elements

---

# URP Compatibility

This script uses the following shader:

```
Oculus/Unlit Transparent Color
```

If the shader cannot be found in a URP project, modify:

`ScreenFade.cs`

from:

```csharp
Shader.Find("Oculus/Unlit Transparent Color")
```

to a URP-compatible shader.

Example:

```
Universal Render Pipeline/Unlit
```

---

# License

`ScreenFade.cs` is a script originally developed as part of the Meta Oculus SDK.

Original copyright:

```
Copyright (c) Meta Platforms, Inc. and affiliates.
```

The original code is licensed under the Oculus SDK License Agreement.

The original copyright notice included in `ScreenFade.cs` must be retained.

License information:

https://developer.oculus.com/licenses/oculussdk/
