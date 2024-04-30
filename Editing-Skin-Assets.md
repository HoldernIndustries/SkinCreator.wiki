# Asset Settings
### texture
Defines the path of the assets .png file.
<br>
Can be: `file-path ending with .png`
<br>
Example:
`texture="skin_assets/hats/files/example.png"`

### preview
Defines the path of the assets preview file. The preview image will appear in the asset selection menu of the skin-editor. It should have a width of 120px.
<br>
Can be: `file-path ending with .png`
<br>
Example:
`preview="skin_assets/hats/previews/example.png"`

### model-restriction
Restricts the asset to only show up, when a specific body-model is selected. Can be "steve" or "alex". Since the alex aka slim model has 3px wide arms, while the steve model has 4px wide arms, this is especially important for clothing assets, that affect the arms. It can also be used to implement different male & female hairstyles or clothing assets.
<br>
Can be: `"steve" or "alex"`
<br>
Example:
`model-restriction="steve"`

### permission-restriction
PLACEHOLDER
<br>
Can be: `PLACEHOLDER`
<br>
Example:
`permission-restriction="PLACEHOLDER"`

### colors
If this asset utilizes custom color tinting, you can link the colors that should be used by this specific asset here. Read [Color Mapping](#Color-Mapping) for more information.
<br>
Can be: `comma separated list (no spaces)`
<br>
Example:
`colors="red-fabric,blue-fabric"`

### displayname_[languagecode]
The name that will appear in the tooltip box, when this asset is selected. This setting should exist for every language you want to include.
<br>
Can be: `String (max 40 characters)`
<br>
Example:
`displayname_en="Cool Hat"`<br>
`displayname_de="Schicker Hut"`

### description_line_1_[languagecode]
This is a short description aka "lore" that will appear in the tooltip box, when this asset is selected in the editor. It is usually used to give your assets a bit of flavor.
<br>
Can be: `String (max 40 characters)`
<br>
Example:
`description_line_1_en="A very useful hat."`<br>
`description_line_1_de="Ein sehr nützlicher Hut."`

### description_line_2_[languagecode]
This optional string will appear as a second line of text in the tooltip box. In contrast to line_1, line_2 will be colored red. It can be used to explain the conditions for permission-restricted assets (See example). Should be left empty ("") if the asset has no permission-restriction.
<br>
Can be: `String (max 40 characters)`
<br>
Example:
`description_line_2_en="You need the servers Diamond-Rank."`<br>
`description_line_2_de="Du benötigst den Diamant-Rang."`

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