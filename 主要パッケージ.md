# **主要パッケージとドキュメント**
AnimeToolboxはUnityのPackageManagerを通じて、アニメに必要なすべての機能を提供しています。以下がAnimeToolboxに含まれているUnityパッケージです。

### **主要機能**
#### **Cinemachine (シネマシーン)** 
![UAT_006](https://user-images.githubusercontent.com/2647923/206105714-85f25a8c-7c6c-468c-9354-a7ecc4a06446.png)


洗練されたカメラワークを実現するためのモジュールです。ターゲットのトラッキングやコンポジション、カメラのブレンドなど多くの機能があります。（[ドキュメント](https://docs.unity3d.com/Packages/com.unity.cinemachine@2.8/manual/index.html)）
#### **High Definition RP（ハイデフィニッション・レンダーパイプライン）**
![UAT_007](https://user-images.githubusercontent.com/2647923/206105738-9d3a4a13-fafd-499d-bb26-b21e081b0eb7.png)


高精細な映像を実現するための描画パイプラインです。ComputeShaderが使えるプラットフォームに向けて作られています。（[ドキュメント](https://docs.unity3d.com/Packages/com.unity.render-pipelines.high-definition@10.7/manual/index.html)）

#### **Universal Render Pipeline（ユニバーサル・レンダーパイプライン）**
![UAT_008](https://user-images.githubusercontent.com/2647923/206105761-dd14e6d7-6ca6-41d7-ae51-1a571c26e5c2.png)


幅広いデバイスで利用可能な描画パイプラインです。カスタマイズのしやすさの面でも魅力があります。（[ドキュメント](https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@10.7/manual/)）
####
#### **Timeline（タイムライン）**
![UAT_009](https://user-images.githubusercontent.com/2647923/206105776-2ff14ebd-84f6-40b1-9ea7-469ae6fe3efc.png)


映像作品やゲーム内のカットシーン、ゲームプレイシーケンスやオーディオシーケンス、複雑なパーティクル表現などを可能にするパッケージです。（[ドキュメント](https://docs.unity3d.com/ja/Packages/com.unity.timeline@1.5/manual/index.html)）
####
#### **Material Switch（マテリアルスイッチ）**
![UAT_010](https://user-images.githubusercontent.com/2647923/206105801-7ce172d2-d654-43be-9afe-9c2ac5acd710.png)


複数マテリアルのプロパティをタイムラインから一括で変更します。カラーチャートによる色指定も可能です。（[ドキュメント](https://docs.unity3d.com/Packages/com.unity.material-switch@0.7/manual/index.html)）

####
#### **StreamingImageSequence（ストリーミングイメージシーケンス）**
![UAT_011](https://user-images.githubusercontent.com/2647923/206105848-82eb0afb-9680-4d6e-823e-2073c586326a.png)


Timeline で連番画像を簡単に再生する機能を提供します。（[ドキュメント](https://docs.unity3d.com/Packages/com.unity.streaming-image-sequence@0.15/manual/index.html)）

#### **Visual Compositor（ビジュアルコンポジター）**
![UAT_012](https://user-images.githubusercontent.com/2647923/206105888-5feafd6c-416a-4915-b43e-e12cf98815b8.png)


2Dと3Dの映像を自由に構成したり、２Ｄ合成やエフェクトをかけて絵作りを行うことを可能にする機能を提供します。（[ドキュメント](https://docs.unity3d.com/ja/Packages/com.unity.visual-compositor@0.23/manual/index.html)）

#### **Unity Toon Shader(Unityトゥーンシェーダー)**
![UAT_013](https://user-images.githubusercontent.com/2647923/206105917-a8cfba85-14cb-4861-83f6-529696528520.png)


Unityが提供するすべてのレンダーパイプラインにハイクオリティなトゥーン表現を提供します。（[ドキュメント](https://docs.unity3d.com/Packages/com.unity.toonshader@0.8/manual/index.html)）
#### **Recorder(レコーダー)**
![UAT_014](https://user-images.githubusercontent.com/2647923/206105974-80d67d64-45d8-4d1c-bc3b-174c9ab94279.png)


Unityで生成する映像をApple ProResや連番画像、MP4などのフォーマットで記録する機能を提供します。（[ドキュメント](https://docs.unity3d.com/Packages/com.unity.recorder@3.0/manual/index.html)）

**Storyboard(ストーリーボード)**
![UAT_015](https://user-images.githubusercontent.com/2647923/206106020-66cbbdba-e724-4af3-b741-3816e10c7670.png)
UnityのTimelineを使って、より直感的に撮影のためのカット・シーン設計ができるようにするためのツールを提供します。（[参考動画](https://youtu.be/YrvPpKwjlsw)）

Storyboardは本リリースではテンプレートには統合しておりません。
お試しになりたい場合は、パッケージおよびドキュメントを個別にダウンロードしてお試し下さい。

- [ドキュメント(zip)](https://drive.google.com/file/d/1HBPsdZaSKxuE5F91QE2-Cz6s--EDHqdC/view?usp=sharing)
- [パッケージ(zip)](https://drive.google.com/file/d/1phgwggMZX92f370mblrPa4cSHRhm87cx/view?usp=sharing)

### **実験的機能：**
#### **Raytraced Hard Shadow （レイトレースハードシャドウ）（Windowsのみ）**
![UAT_016](https://user-images.githubusercontent.com/2647923/206106104-285f7174-4ecb-44ae-a14a-64dc80fb3661.png)


レイトレースの技術を使用して、よりアニメらしい影表現を可能にします。この機能は実験的機能で、動作にはWindowsおよび対応ビデオカードが必要になります。（[ドキュメント](https://github.com/unity3d-jp/RaytracedHardShadow/blob/dev/Documentation~/jp/index.md)）