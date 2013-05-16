## Settings
Use the [AccountConfiguration](http://maxtoroq.users.sourceforge.net/mvcaccount/library/?topic=html/Properties_T_MvcAccount_AccountConfiguration.htm) class to customize the behavior of MvcAccount. See the [Installation Instructions](Installation-Instructions#registration) for more info.

## CSS
To use a 2 column tabular display for the forms use this CSS:

```css
.MvcAccount form > div { display: table-row; }
.MvcAccount form > div > div { display: table-cell; padding: .2em .5em; }
.MvcAccount form > div.buttons > div { padding-top: 1em; }
```

To use a colon after the label text use this:

```css
.MvcAccount form label[for]:after { content: ":"; }
```

You can customize a specific view using a CSS class named like the view model, but hyphen-separated:

```css
.MvcAccount-Web-Auth-SignInViewModel form > div > div:first-child { text-align: right; }
```

## Views
MvcAccount includes all Razor views embedded as assembly resources. Embedded views can be individually overridden by files views in your project.

To extract all views use the [Extract-Views](https://mvccoderouting.codeplex.com/wikipage?title=Extract-Views) command, using the same value of `baseRoute` (used at [registration](Installation-Instructions#registration)) for the `-ViewsDirectory` parameter.