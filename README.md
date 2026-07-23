# UnityでScreenFadeを制御する方法

Unity上で画面のフェードイン・フェードアウト，およびブラックアウト制御を行うためのコンポーネントです．

VRアプリケーション，実験環境，シーン遷移，視覚刺激制御などに利用できます．

本リポジトリでは，Meta Oculus SDKに含まれる `ScreenFade` 実装を利用しています．

---

## Features

- 画面全体のフェードイン制御
- 画面全体のフェードアウト制御
- 任意の透明度によるブラックアウト
- フェード時間の変更
- 実験刺激提示前後の視覚遮蔽
- VR環境での画面遷移制御

---

# Installation

## 1. Script配置

`ScreenFade.cs` をUnityプロジェクトへ追加します．

例:

```
Assets/
└── WorkSpace/
    └── Scripts/
        └── ScreenFade.cs
```

---

## 2. GameObjectへ追加

Unity Editorで空のGameObjectを作成します．

例:

```
Hierarchy
    > Main Camera
        > ScreenFadeController
```

作成したGameObjectへ，

```
ScreenFade.cs
```

をAdd Componentします．

---

## 3. 初期設定

Inspectorで以下を設定できます．

|項目|説明|初期値|
|-|-|-|
|Fade Time|フェード時間|2秒|
|Fade Color|フェード色|黒|
|Fade On Start|開始時にFade In|有効|

---

# Basic Usage

## Fade In

ブラックアウト状態から通常表示へ戻します．

```csharp
ScreenFade.instance.FadeIn();
```

動作:

```
黒画面
  |
  | Fade In
  ↓
通常表示
```

---

## Fade Out

通常表示からブラックアウトします．

```csharp
ScreenFade.instance.FadeOut();
```

動作:

```
通常表示
  |
  | Fade Out
  ↓
黒画面
```

---

# Blackout Control

## 即時ブラックアウト

フェードを行わず，指定した透明度へ変更できます．

```csharp
ScreenFade.instance.BlackOut(1.0f);
```

Alpha値:

| 値   | 状態        |
| --- | --------- |
| 0.0 | 完全表示      |
| 0.5 | 半透明黒      |
| 1.0 | 完全ブラックアウト |

例:

```csharp
// 50%遮蔽
ScreenFade.instance.BlackOut(0.5f);
```

---

## ブラックアウト解除

```csharp
ScreenFade.instance.SetExplicitFade(0.0f);
```

または，

```csharp
ScreenFade.instance.FadeIn();
```

を使用します．

---

# Toggle Blackout

ブラックアウト状態を切り替える場合は，現在状態を保持する管理クラスを作成します．

例:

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

動作:

```
通常表示
    ↓
Toggle
    ↓
ブラックアウト
    ↓
Toggle
    ↓
通常表示
```

---

# Scene Transition Example

シーン切替時に利用する例:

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

VR実験や視覚刺激提示では，以下のような流れで利用できます．

```
参加者待機
↓
ブラックアウト
↓
刺激準備
↓
Fade In
↓
刺激提示
↓
Fade Out
↓
次試行
```

例:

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

| Function                 | Description       |
| ------------------------ | ----------------- |
| `FadeIn()`               | 黒画面から通常表示へ遷移      |
| `FadeOut()`              | 通常表示から黒画面へ遷移      |
| `BlackOut(alpha)`        | 指定Alphaで即時ブラックアウト |
| `SetExplicitFade(alpha)` | フェード透明度を直接指定      |
| `SetUIFade(alpha)`       | UI用フェード透明度を設定     |

---

# VR Usage Notes

VR環境では以下を確認してください．

* XR Plugin Managementが有効であること
* Camera設定が正しいこと
* FadeオブジェクトがCameraの描画対象になっていること
* Render Queueが他のUIより高いこと

---

# URP Compatibility

このスクリプトでは以下のShaderを使用しています．

```
Oculus/Unlit Transparent Color
```

URP環境でShaderが見つからない場合は，

`ScreenFade.cs`

内の

```csharp
Shader.Find("Oculus/Unlit Transparent Color")
```

をURP対応Shaderへ変更してください．

例:

```
Universal Render Pipeline/Unlit
```

---

# License

`ScreenFade.cs`は，Meta Oculus SDK によって作成されたスクリプトです．

元の著作権：

```
Copyright (c) Meta Platforms, Inc. and affiliates.
```

元のコードは，Oculus SDK ライセンス契約に基づいてライセンスされています．

`ScreenFade.cs` に含まれる元の著作権表示は，必ず保持する必要があります．

ライセンス情報：

[https://developer.oculus.com/licenses/oculussdk/](https://developer.oculus.com/licenses/oculussdk/)
