It is possible to edit existing skin-assets and register new ones to customize the possibilities your Skin-Creator offers.

# Asset Settings
Every asset-layer has its own folder inside of the respective asset-pack. (e.g. skin_resource_packs/default_pack/hat/) This folder contains the asset-settings.yml for that layer. Edit this file to customize or add new assets for the layer. It is best to study the default_pack, to see how assets are properly configured.
<br><br>
If you want to edit assets inside of the default_pack, that comes with the skin-creator, you need to set `Update_Default_Skin_Pack` to `false` in the [config.yml](https://github.com/HoldernIndustries/SkinCreator/wiki/Configuration).
<br><br>
**Example of a hat.yml that contains two hats**
```
no_hat: # ID
  displayname_en: "No Hat"
  description_line_1_en: "You are not wearing a hat."
  description_line_2_en: ""

cool_hat: # ID
  permission: "myranks.diamondrank"
  model-restriction: "steve"
  displayname_en: "Cool Hat"
  description_line_1_en: "A very cool hat."
  description_line_2_en: "You need the servers Diamond-Rank."
  colors:
    0: #green
      value_1: "#425440"
      value_2: "#3c4f3a"
      value_3: "#384a37"
      value_4: "#364736"
      value_5: "#314232"
    1: #blue
      value_1: "#323558"
      value_2: "#2f3354"
      value_3: "#2a2e4d"
      value_4: "#272a47"
      value_5: "#232642"
```
<br>

## ID
The first key of the asset will be used as its ID. There must be an image-file (.png) with the exact same filename inside of this layer folders /files folder. If you want to make an empty asset like no_hat in the example above, there must still be an fully transparent .png with the name no_hat.png.
<br><br>
**Can be:** `lower-case id with no spaces or special characters`
<br>
**Example:**
`cool_hat:` will point to the image `hat/files/cool_hat.png`
<br><br>

## displayname_[languagecode]
The name that will appear in the tooltip box, when this asset is selected. If you are using multiple supported languages in your [config.yml](https://github.com/HoldernIndustries/SkinCreator/wiki/Configuration), there must be one displayname for every supported language e.g. displayname_en & displayname_de.
<br><br>
**Can be:** `Text-String (max 40 characters)`
<br>
**Example:**
`displayname_en: "Cool Hat"`<br>
`displayname_de: "Schicker Hut"`
<br><br>

## description_line_1_[languagecode]
This is a short description aka "lore" that will appear in the tooltip box, when this asset is selected in the editor. It is usually used to give your assets a bit of flavor. You need one for every supported language.
<br><br>
**Can be:** `Text-String (max 40 characters)`
<br>
**Example:**
`description_line_1_en: "A very useful hat."`<br>
`description_line_1_de: "Ein sehr nützlicher Hut."`
<br><br>

## description_line_2_[languagecode]
This text will appear as a second line in the tooltip box. In contrast to line_1, this line will be colored red. It can be used to explain the conditions for permission-restricted assets to your users (see example above). It should be left empty ("") if the asset has no permission restriction.
<br><br>
**Can be:** `String (max 40 characters)`
<br>
**Example:**
`description_line_2_en: "You need the servers Diamond-Rank."`<br>
`description_line_2_de: "Du benötigst den Diamant-Rang."`
<br><br>

## model-restriction (Optional)
Restricts the asset to only show up, when a specific body-model is selected. Can be "steve" or "alex". Since the alex aka slim model has 3px wide arms, while the steve model has 4px wide arms, this is especially important for clothing assets, that affect the arms. It can also be used to implement different male & female hairstyles or clothing assets.
<br><br>
**Can be:** `"steve" or "alex"`
<br>
**Example:**
`model-restriction: "steve"`
<br><br>

## permission (Optional)
Users can only use this asset, if they have the correct permission.
<br><br>
**Can be:** `"myperm" or with a sub-permission: "myrank.myperm"`
<br>
**Example:**
`permission: "myperm"`
<br><br>

## colors (Optional)
If this asset utilizes custom color tinting, you can register the colors for this asset here. The colors must always be numbered and start from 0. Read [Color Mapping](#Color-Mapping) for more information.
<br><br>
**Can be:** `List of colors with lists for each colors value.`
<br>
**Example:**
```
  colors:
    0: #green
      value_1: "#425440"
      value_2: "#3c4f3a"
      value_3: "#384a37"
      value_4: "#364736"
      value_5: "#314232"
    1: #blue
      value_1: "#323558"
      value_2: "#2f3354"
      value_3: "#2a2e4d"
      value_4: "#272a47"
      value_5: "#232642"
```

# Color Mapping
Individual skin assets can be tinted dynamically by the skin-creator. This is useful if you want to offer many different color variations for the same hairstyle or piece of clothing.

To achieve this, the assets .png must include pixels with the specific hex-codes below. The skin-creator will look for these colors and dynamically replace them with the colors, registered in the `skin-assets/colors.ini` and linked in the assets [colors](###colors).

| Name  | HEX |
| ------------- | ------------- |
| value_1  | <img valign='middle' alt='' src='https://readme-swatches.vercel.app/b07fb7?style=round'/> `#b07fb7`  |
| value_2  | <img valign='middle' alt='' src='https://readme-swatches.vercel.app/a874b8?style=round'/> `#a874b8`  |
| value_3  | <img valign='middle' alt='' src='https://readme-swatches.vercel.app/9768a6?style=round'/> `#9768a6`  |
| value_4  | <img valign='middle' alt='' src='https://readme-swatches.vercel.app/875d94?style=round'/> `#875d94`  |
| value_5  | <img valign='middle' alt='' src='https://readme-swatches.vercel.app/775282?style=round'/> `#775282`  |
| value_6  | <img valign='middle' alt='' src='https://readme-swatches.vercel.app/64456e?style=round'/> `#64456e`  |
| value_7  | <img valign='middle' alt='' src='https://readme-swatches.vercel.app/513859?style=round'/> `#513859`  |
| value_8  | <img valign='middle' alt='' src='https://readme-swatches.vercel.app/422d4a?style=round'/> `#422d4a`  |
| value_9  | <img valign='middle' alt='' src='https://readme-swatches.vercel.app/312138?style=round'/> `#312138`  |
| value_10  | <img valign='middle' alt='' src='https://readme-swatches.vercel.app/231729?style=round'/> `#231729`  |
| special_color_1 value_1  | <img valign='middle' alt='' src='https://readme-swatches.vercel.app/f0ba3e?style=round'/> `#f0ba3e`  |
| special_color_1 value_2 | <img valign='middle' alt='' src='https://readme-swatches.vercel.app/e3b13b?style=round'/> `#e3b13b`  |
| special_color_1 value_3 | <img valign='middle' alt='' src='https://readme-swatches.vercel.app/d6a738?style=round'/> `#d6a738`  |
| special_color_1 value_4 | <img valign='middle' alt='' src='https://readme-swatches.vercel.app/c99d34?style=round'/> `#c99d34`  |
| special_color_1 value_5 | <img valign='middle' alt='' src='https://readme-swatches.vercel.app/bd9331?style=round'/> `#bd9331`  |
| filter_color | <img valign='middle' alt='' src='https://readme-swatches.vercel.app/6495ed?style=round'/> `#6495ed`  |

## Creating a color
The `skin-assets/colors.ini` holds all available colors. To register a new color, insert the hex codes you want to replace the default values with. To show up in the skin-creator, the color then has to be linked in the  [settings](###colors) of the asset/s that should use it.

Example:
```
[skin_teint_1]
value_1="#d1c7ba"
value_2="#cfc2b4"
value_3="#ccbfaf"
value_4="#c9b8a9"
value_5="#c7b4a5"
value_6="#c2ae9d"
```

## Eyes

special_color_1 value_1 to special_color_1 value_5 will be replaced with the current hair colors base values 1-5