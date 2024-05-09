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
| filter_color | <img valign='middle' alt='' src='https://readme-swatches.vercel.app/6495ed?style=round'/> `#6495ed`  |

## Special Color
The special values below can not be defined in your asset's settings color section. Instead, they will be replaced with a color from another layer. This can be used for example, to create fitting eyebrows for an eye-asset, that will have the correct hair color. Keep in mind, that pixels that are colored with special values, will only work if the other layer it will try to refer, has enough color values!
| Name  | HEX | Eyes-Layer |
| ------------- | ------------- | ------------- |
| special value 1  | <img valign='middle' alt='' src='https://readme-swatches.vercel.app/f0ba3e?style=round'/> `#f0ba3e`  |Gets replaced by body color value_1|
| special value 2 | <img valign='middle' alt='' src='https://readme-swatches.vercel.app/e3b13b?style=round'/> `#e3b13b`  |Gets replaced by body color value_2|
| special value 3 | <img valign='middle' alt='' src='https://readme-swatches.vercel.app/d6a738?style=round'/> `#d6a738`  |Gets replaced by body color value_3|
| special value 4 | <img valign='middle' alt='' src='https://readme-swatches.vercel.app/c99d34?style=round'/> `#c99d34`  |Gets replaced by body color value_4|
| special value 5 | <img valign='middle' alt='' src='https://readme-swatches.vercel.app/bd9331?style=round'/> `#bd9331`  |Gets replaced by body color value_5|
| special value 6 | <img valign='middle' alt='' src='https://readme-swatches.vercel.app/b38b2e?style=round'/> `#b38b2e`  |Gets replaced by hair color value_1|
| special value 7 | <img valign='middle' alt='' src='https://readme-swatches.vercel.app/a8832c?style=round'/> `#a8832c`  |Gets replaced by hair color value_2|
| special value 8 | <img valign='middle' alt='' src='https://readme-swatches.vercel.app/9e7b29?style=round'/> `#9e7b29`  |Gets replaced by hair color value_3|
| special value 9 | <img valign='middle' alt='' src='https://readme-swatches.vercel.app/947326?style=round'/> `#947326`  |Gets replaced by hair color value_4|
| special value 10 | <img valign='middle' alt='' src='https://readme-swatches.vercel.app/8a6b24?style=round'/> `#8a6b24`  |Gets replaced by hair color value_5|
