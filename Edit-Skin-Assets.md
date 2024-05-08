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