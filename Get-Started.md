## Installation

Please use Unity Package Manager. Follow steps in [official document](https://docs.unity3d.com/2020.3/Documentation/Manual/upm-ui-giturl.html).

Use below Git URL.

`https://github.com/2YY/aseprite-importer-for-unity.git?path=Packages/net.niwaiwai.aseprite_importer`

Note: `path` GET parameter is required.

## Usage

After Installed, you can see "Window > Aseprite Importer" menu. At first, please click it to open Aseprite Importer window.

![Click Aseprite Importer menu](assets/images/getstarted_fig_1.png)

Then, Aseprite Importer window pops up in screen.

![After clicked, Aseprite Importer window will shown](assets/images/getstarted_fig_2.png)

In this window, you can see some input fields. Please fill them. Explain below in detail.

### Import setting 1/2: Select Assets

In this area, you can select assets that you want to import Aseprite data. There are 2 assets.

![Select 2 assets](assets/images/getstarted_fig_3.png)

#### 1. `Texture2D` Asset

This is your sprite sheet texture that exported by Aseprite.

##### MUST to Import

- Please make sure your imported Texture type is `Sprite (2D and UI)` and Sprite Mode is `Multiple` to working correctly Aseprite Importer for Unity.

#### 2. `Text` Asset

This is your JSON file that exported by Aseprite.

##### MUST to Import

- Aseprite Importer for Unity is only support `Array` type as JSON data type in Aseprite export sprite sheet settings. Not working correctly with `Hash` type. 

![You mast need array type](assets/images/getstarted_fig_4.png)

### Import setting 2/2: Select Pivot Coords

In this area, you can select pivot coords that you want apply to sliced each frames in sprite sheet.

![Select pivot coords](assets/images/getstarted_fig_3a.png)

This coords are **TOP LEFT** origin. (Same as Aseprite)

You can select `X` in the `0` to `frameWidth` range.

And also, you can select `Y` in the `0` to `frameHeight` range.

`frameWidth` and `frameHeight` will shown when you selected `Text` asset that JSON file that exported by Aseprite in asset selecting area.

![Please refer to choice your pivot coords](assets/images/getstarted_fig_3b.png)

### Import

When settings are finished, please press `Import` button.

![Finally your settings are done, press import button](assets/images/getstarted_fig_5.png)

Note: If your settings are not finished, `Import` button will disabled. Then, make sure all input fields are filled.

After `Import` button pressed, in Project view in Unity editor, you can see generated animator controller and animation clips. And also texture that you selected is sliced.

Later, If you reimported same sprite sheets, generated ahead of time assets (texture, animator controller, animation clips) are updated but keep same GUID of each assets.

It's mean you don't need reattatch each assets after reimport.

Therefore, you can update your sprite sheets and import as many times as you want.