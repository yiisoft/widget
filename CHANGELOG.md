# Yii Widget Change Log

## 2.2.4 under development

- no changes in this release.

## 2.2.3 December 15, 2026

- Chg #132: Replace Psalm with PHPStan (@dyaskur, @vjik)
- Enh #125: Explicitly import functions in "use" section (@vjik)
- Enh #132: Narrow `WidgetFactoryInitializationException::getSolution()` return type from `string|null` to
  `string` (@dyaskur)
- Enh #133: Add PHP 8.6 support (@dyaskur)

## 2.2.2 March 18, 2026

- Enh #114: Add support for `yiisoft/html` version `^4.0` (@vjik)

## 2.2.1 December 16, 2025

- Chg #111, #113: Change PHP constraint in `composer.json` to `8.0 - 8.5` (@vjik)

## 2.2.0 December 25, 2023

- Chg #99: Mark `WidgetFactoryInitializationException` as deprecated (@vjik)
- Enh #98: Add ability to set default theme for concrete widget (@vjik)
- Enh #99: Allow to use widgets without widget factory initialization (@vjik)

## 2.1.0 November 16, 2023

- Enh #84, #87: Add protected method `Widget::getThemeConfig()` that allows to implement a logic of configuring
  a theme (@vjik)
- Enh #87: Add widget themes (@vjik)
- Bug #83: Fix merge constructor arguments with array definition configuration into `Widget::widget()` (@vjik)

## 2.0.0 January 22, 2023

- Chg #72, #80: Change `Widget::widget()` method to using constructor arguments only or whole array definition (@vjik)
- Chg #74: Remove from abstract `Widget` class methods `beforeRun()`, `afterRun()` and `run()`, use `render()` only
  instead it (@vjik)

## 1.1.0 November 08, 2022

- Enh #26: Add support for `yiisoft/definitions` version `^3.0` (@vjik)
- Enh #58: Raise minimum PHP version to `^8.0` and minor refactor code (@xepozz, @vjik)
- Enh #61: Add support for `yiisoft/html` version `^3.0` (@vjik)
- Bug #62: Fix typo in `WidgetFactoryInitializationException` solution (@vjik)

## 1.0.1 June 17, 2022

- Enh #55: Add support for `yiisoft/definitions` version `^2.0` (@vjik)
- Bug #51: Fix solution description to `WidgetFactoryInitializationException` (@devanych)

## 1.0.0 December 12, 2021

- Initial release.
