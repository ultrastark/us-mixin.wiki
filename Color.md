Contain scss mixin for colors and instantiate class name

## Installing

In the working repository

```
npm i @ultrastark/us-mixin --save
```

Then import it in you style.scss and everywhere where you need it

```
@import '~@ultrastark/us-mixin/mixins/color';
```

A default color map was already created, you have to change the color variable before the import (only the **base is needed**)
It's better to add this one in the main.scss file, (or if you follow the [sass 7-1 pattern]()`@todo` under base/colors).

**And before you import the mixin**
ex:

```
// 'base/colors.scss'

$us-color-settings: (
  primary: (
    base: #3880ff,
    contrast: #000,
    shade: #3880FF,
    tint: #84B1FF,
    trans: rgba(#3880ff, 0.9)
  ),
  secondary: (
    base: #0cd1e8,
  )
)

$color-darken: 12%;
$color-lighten: 12%;
$color-opacity: 0.3;
```
`Remark, you if you didn't set any value, the mixin will create default with the base value you gave`
`to use the constrast, add **.contrast-content** class which gonna add contrast color to all the child elements`

@import 'base/colors';

@import '\~@ultrastark/us-mixin/color/mixin';  
@import '\~@ultrastark/us-mixin/color/utilities';

or

@import '\~@ultrastark/us-mixin/color/utilities/color';

## List of mixins

**included**

```
color: color(); //for primary
color: color('secondary');
color: color('secondary', 'light'); // Shade
color: color('secondary', 'light', 0.5); // Shade and alpha
```

## How to use

When installed, simply use it in your scss file

`In angular, for exemple, you need to import it in every file where you want to use it`

`I recommend you to create a shared.scss file that contain every mixin you want to share`

**`@todo`** [`See the exemple`](https://github.com/rbalet/us-mixin)

```
h1 {
  border: color();
  color: color('primary', 'light');
  background: color('secondary', 'light', 0.5);
}
<div class="bg-primary color-primary border-primary"></div>
<div class="bg-secondary-light color-secondary-dark border-default-warning contrast-content"></div>
```

## Authors

- **Raphaël Balet** - _Initial work_ - [Ultrastark](https://ultrastark.ch)

## License

This project is licensed under the MIT License - see the [LICENSE.md](LICENSE.md) file for details

## Acknowledgments

- [Ionic Theme](https://github.com/ionic-team/ionic/blob/master/core/src/themes/ionic.theme.default.scss)
