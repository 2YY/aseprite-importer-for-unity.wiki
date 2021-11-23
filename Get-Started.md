## Installation

Please use Unity Package Manager. Follow steps in [official document](https://docs.unity3d.com/2020.3/Documentation/Manual/upm-ui-giturl.html).

Git URL is below.

`https://github.com/2YY/aseprite-importer-for-unity.git`

## Usage

After Installed, you can see "Window > Aseprite Importer" menu. At first, please click it to open Aseprite Importer window.

Then, Aseprite Importer window pops up in screen.

In this window, you can see some input fields. Please fill them. Explain below in detail.

### Import setting 1: Select Assets

In this area, you can select assets that you want to import Aseprite data. There are 2 assets.

#### 1. `Texture2D` Asset

This is your sprite sheet texture that exported by Aseprite.

##### MUST to Import

- Please make sure your imported Texture type is `Sprite (2D and UI)` and Sprite Mode is `Multiple` to working correctly Aseprite Importer for Unity.

#### 2. `Text` Asset

This is your JSON file that exported by Aseprite.

##### MUST to Import

- Aseprite Importer for Unity is only support `Array` type as JSON data type in Aseprite export sprite sheet settings. Not working correctly with `Hash` type. 