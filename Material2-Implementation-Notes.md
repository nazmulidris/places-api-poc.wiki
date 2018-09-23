<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Mysterious case of Snackbar animations not working on some devices](#mysterious-case-of-snackbar-animations-not-working-on-some-devices)
- [Snackbar theming](#snackbar-theming)
  - [1. In XML](#1-in-xml)
  - [2. In code](#2-in-code)
- [BottomSheetDialogFragment theming](#bottomsheetdialogfragment-theming)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Mysterious case of Snackbar animations not working on some devices
While using the design support library, I ran into the issue of Snackbar animations
not occurring on certain devices I tested this app on (I tested it on Pixel XL, Pixel 2, and 
Pixel 2XL). The devices that were running Lastpass had a strange behavior of Snackbars not 
animation when they were shown (they are supposed to animation and move the FAB out of the way 
when they appear and disappear).

Turns out the reason for this is that when Accessibility Services (Talkback) is turned on,
this triggers a bug in the Snackbar codebase, which prevents the animation from showing.
1. [More info on SO](https://stackoverflow.com/a/37233527/2085356)
1. [🕷 The bug](https://issuetracker.google.com/issues/37092972#c2)

The current solution is to use M2 (Material Design 2) components for Android, which are in
alpha (as of Sep 2, 2018). To get started w/ M2 for Android, here are some links. It looks
promising, as there are plans to address theming along with quite a few bugs.

1. [Material Design 2 Components for Android, Getting Started](http://tinyurl.com/yak2s4jo)
1. [Material Design 2 Components for Android, Theming](http://tinyurl.com/y7rs6f6z)

## Snackbar theming
With the current implementation of the Design Support lib (and the Material Design Components
AndroidX library) there's a [🕷 bug in Snackbar](https://issuetracker.google.com/issues/37120757)
that hardcodes the background and text colors, instead of inheriting them from the current theme.
This is planned to be addressed in the future with the [revamp of 
theming](http://tinyurl.com/yb5equps) coming soon in Material Design Components (AndroidX library).

In the meantime, there are 2 workarounds, one in XML and one in code.

### 1. In XML
If you take a look at the [source code for `theme_base.xml` file](http://tinyurl.com/y8eex34w) 
that's defined in the Android Material Components (AndroidX library), and search for the 
`<!-- Widget styles -->` comment, you will find the `snackbarStyle` item that's defined there.

This is the style that we have to override in order to get our app's theme to be applied to
the Snackbar widget (without having to write any extra code to style our specific Snackbar
widget as is shown in the next section). 

Also, this technique can be used to override any default
widget styles (do this with `materialButtonStyle` to change the default style of all Material
Button components).

1. Define the new style that will override the existing style.

    ```xml
    <style name="AppSnackbarStyle" parent="Widget.MaterialComponents.Snackbar">
        <item name="android:background">@color/colorPrimary</item>
    </style>
    ```

2. In your theme, make sure to apply this new style (`AppSnackbarStyle`) to the theme's
   `snackbarStyle` element (you're telling your theme to use your style instead of default).
   This is the style that's used by `Snackbar` in order to paint itself. Again, this is
   [planned to be fixed in the future](http://tinyurl.com/yb5equps), since you shouldn't have 
   to perform this step at all, and the Snackbar should really inherit items like 
   `colorPrimary`, etc that are defined in your theme.

    ```xml
    <!-- Base application theme. -->
    <style name="AppTheme" parent="Theme.MaterialComponents">
        ...
        <item name="snackbarStyle">@style/AppSnackbarStyle</item>
    </style>
    ```

### 2. In code
The code below shows the approach of overriding the Snackbar's background color and action
text color w/ the desired color values (which are loaded from the currently applied theme).

```kotlin
object ThemedSnackbar {

    fun show(containerView: View, message: CharSequence, duration: Int = Snackbar.LENGTH_SHORT) {
        Snackbar.make(containerView, message, duration).apply {
            setActionTextColor(
                getFromTheme(containerView.context, android.R.attr.textColorPrimary)
            )
            view.setBackgroundColor(
                getFromTheme(containerView.context, android.R.attr.colorPrimary)
            )
        }.show()
    }

    fun show(containerView: View, resId: Int, duration: Int) {
        show(containerView, containerView.resources.getText(resId), duration)
    }

    private fun getFromTheme(context: Context, resId: Int): Int {
        val typedValue = TypedValue()
        context.theme.resolveAttribute(resId, typedValue, true)
        return typedValue.data
    }

}
```

## BottomSheetDialogFragment theming

The process of theming the `BottomSheetDialog` was very similar to what had to be done with the
`Snackbar` above. Here's a code snippet.

```xml
<resources>
    <!-- Base application theme. -->
    <style name="AppTheme" parent="Theme.MaterialComponents">
        ...
        <!-- Override the default BottomSheetDialog theme to dark -->
        <item name="bottomSheetDialogTheme">@style/AppBottomSheetDialogStyle</item>
    </style>

    <style name="AppBottomSheetDialogStyle" parent="Theme.MaterialComponents.BottomSheetDialog">
        <!-- Base.V7.Theme.AppCompat.Dialog defines a style with item "android:colorBackground"
        that has to be updated to match the current theme-->
        <item name="android:colorBackground">@color/colorPrimary</item>
    </style>
</resources>
```

Notes on the code above:
1. In the `AppTheme` it is necessary to override `bottomSheetDialogTheme` item with a custom style
   that I've defined as `AppBottomSheetDialogStyle`. This overrides the default styling of the
   `bottomSheetDialogTheme` which uses the default dark background color (for a dark theme) and
   not the `colorPrimary` value that I've set in `AppTheme`.
1. The `AppBottomSheetDialogStyle` itself extends Material Design 
   `Theme.MaterialComponents.BottomSheetDialog` which thru a series of dependencies, ends up in an
   ancestor style (`Base.V7.Theme.AppCompat.Dialog`) that defines `android:colorBackground`. Once
   this color is overridden w/ `colorPrimary`, the job is done.
