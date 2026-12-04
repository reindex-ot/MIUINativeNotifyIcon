# HyperOS/MIUI Stock Notification Icon

[![GitHub license](https://img.shields.io/github/license/fankes/MIUINativeNotifyIcon?color=blue&style=flat-square)](https://github.com/fankes/MIUINativeNotifyIcon/blob/master/LICENSE)
[![GitHub CI](https://img.shields.io/github/actions/workflow/status/fankes/MIUINativeNotifyIcon/commit_ci.yml?label=CI%20builds&style=flat-square)](https://github.com/fankes/MIUINativeNotifyIcon/actions/workflows/commit_ci.yml)
[![GitHub release](https://img.shields.io/github/v/release/fankes/MIUINativeNotifyIcon?display_name=release&logo=github&color=green&style=flat-square)](https://github.com/fankes/MIUINativeNotifyIcon/releases)
![GitHub all releases](https://img.shields.io/github/downloads/fankes/MIUINativeNotifyIcon/total?label=downloads&style=flat-square)
![GitHub all releases](https://img.shields.io/github/downloads/Xposed-Modules-Repo/com.fankes.miui.notify/total?label=LSPosed%20downloads&labelColor=F48FB1&style=flat-square)

[![Telegram CI](https://img.shields.io/badge/CI%20builds-Telegram-blue.svg?logo=telegram&style=flat-square)](https://t.me/MIUINativeNotifyIcon_CI)
[![Telegram Channel](https://img.shields.io/badge/channel-Telegram-blue.svg?logo=telegram&style=flat-square)](https://t.me/XiaofangDaily)
[![Telegram](https://img.shields.io/badge/discussion-Telegram-blue.svg?logo=telegram&style=flat-square)](https://t.me/XiaofangInternet)
[![QQ](https://img.shields.io/badge/discussion-QQ-blue.svg?logo=tencent-qq&logoColor=red&style=flat-square)](https://qm.qq.com/cgi-bin/qm/qr?k=dp2h5YhWiga9WWb_Oh7kSHmx01X8I8ii&jump_from=webapi&authKey=Za5CaFP0lk7+Zgsk2KpoBD7sSaYbeXbsDgFjiWelOeH4VSionpxFJ7V0qQBSqvFM)
[![QQ Channel](https://img.shields.io/badge/discussion-QQ%20频道-blue.svg?logo=tencent-qq&logoColor=red&style=flat-square)](https://pd.qq.com/s/44gcy28h)

<img src="img-src/icon.png" width = "100" height = "100" alt="LOGO"/>

[English](README.md) | [简体中文](README-zh-CN.md) | **日本語**

HyperOS/MIUI の開発チームによって放棄された標準の通知バーアイコン機能を修正します。

## プロジェクト移行についてのお知らせ

**HyperOS/MIUI** と **ColorOS** のそれぞれに対応にする 2 つのモジュールを平行して維持するのは非常に不便なため、これらの 2 つのプロジェクトを段階的に統合・分離し、新たなプロジェクトに変更する予定です。今後は、AOSP や AOSP ベースのシステムをはじめ、より多くのシステムやデバイスを対応できるよう計画中です。

現在開発中の新しいプロジェクト、[Sumi](https://github.com/fankes/Sumi) があります。この新しいプロジェクトを正式リリース後に、本プロジェクトのメンテナンスを終了するため、新しいプロジェクトへの移行をおすすめします。

## 互換性に関する注意

- **LSPosed** (スコープ: システム UI) の指定が必要です。
- 公式の HyperOS/MIUI のビルドを使用していることを確認してください。サードパーティーの ROM で発生した問題は、開発者が解決または修正する義務を負いません。
- 対応している最小バージョンは、Android 9 ベースの MIUI 11 または MIUI 12/12.5 です。
- MIUI 12.5 の「2021-5-18」以降の開発者ビルドに含まれるモジュールを使用することを推奨します。それより以前のバージョンでは、MIUI 固有のバグにより、モジュールが機能しなかったり、アイコンがモノクロのブロック状に表示される可能性があります。

## 背景

このモジュールの背景や調査の歴史については、[こちら](EXPLORE_HISTORY.md)をクリックしてください (中国語のみ)。

## ANIP に貢献

本プロジェクトの通知アイコンは、ANIP プロジェクトのものです。詳細については、[こちら](https://github.com/BetterAndroid/android-notification-icon-project)をクリックしてください。

## リリースチャンネル

| <img src="https://avatars.githubusercontent.com/in/15368?s=64&v=4" width = "30" height = "30" alt="LOGO"/> | [GitHub CI](https://github.com/fankes/MIUINativeNotifyIcon/actions/workflows/commit_ci.yml) | CI 自動ビルド (ベータ) |
|------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|----------------------------|

| <img src="https://github.com/peter-iakovlev/Telegram/blob/public/Icon.png?raw=true" width = "30" height = "30" alt="LOGO"/> | [Telegram CI チャンネル](https://t.me/MIUINativeNotifyIcon_CI) | CI 自動ビルド (ベータ) |
|-----------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|----------------------------|

| <img src="https://avatars.githubusercontent.com/in/15368?s=64&v=4" width = "30" height = "30" alt="LOGO"/> | [GitHub リリース](https://github.com/fankes/MIUINativeNotifyIcon/releases) | 公式リリース (安定版) |
|------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------|----------------------------|

| <img src="https://avatars.githubusercontent.com/u/78217009?s=200&v=4?raw=true" width = "30" height = "30" alt="LOGO"/> | [Xposed-Modules-Repo](https://github.com/Xposed-Modules-Repo/com.fankes.miui.notify/releases) | 公式リリース (安定版) |
|------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|----------------------------|

本モジュールの配布先は、上記に記載されたものに限られます。その他の非公式な経路からダウンロードされたものによって生じた、いかなる影響については一切の責任を負いかねます。

### シナリオに応じたモジュールのバージョン

インストールパッケージは 2 つの系統が存在します: **modern** と **legacy** の 2 種類です。

- **modern** は、LSPosed などの libxposed API に対応する Xposed フレームワーク向け
- **legacy** は、旧バージョンの LSPosed (1.9.0 以下) や EdXposed などの Xposed フレームワーク API に対応する Xposed フレームワーク向け

**modern** 版は、LSPosed 2.1.0 以降でホットリロードに対応しています。初回インストール以降は、モジュールを更新してもシステム UI を再起動することなく変更が反映されます。

## 注意

1. 本ソフトウェアは無料であり、純粋な興味・関心、学習およびコミュニケーションのみを目的として開発されたものです。非公式な経路かつ、対価を支払って本ソフトウェアを入手された場合、詐欺被害に遭われた可能性があります。不審な点や行為がありましたら、ぜひ当方までご報告ください。
2. このソフトウェアは **GNU Affero General Public License (AGPL 3.0)** に基づきライセンスされています:
    1. 派生の著作物は AGPLv3 を同じく使用しなければなりません
    2. 本ソフトウェアまたは、その改変版を頒布する際に完全なソースコードを提供する必要があります
    3. 元の著作権表示およびライセンス情報を保持しなければなりません
    4. 本ソフトウェアの他者による自由な利用は制限するような、いかなる追加的な制約を課してはなりません
3. AGPLv3 の条項に基づき、自由な配布や改良を推奨しますが、著者のクレジットを尊重し、元の著者になりすます行為はしないでください

## その他のプロジェクト

<!--suppress HtmlDeprecatedAttribute -->
<div align="center">
    <h2>ねぇ、ちょっと待って！ 👋</h2>
    <h3>このプロジェクトが役に立ったのであれば、ぜひ他のプロジェクトも見てみてください！</h3>
    <h3>もしも、これらのプロジェクトが役に立ったなら、フォローや Star をしてくれると嬉しいです ⭐️!</h3>
    <h1><a href="https://github.com/fankes/fankes/blob/main/project-promote/README.md">→ 私のプロジェクトをもっと確認するには、こちらをクリック ←</a></h1>
</div>

## Star の推移

[![Star History Chart](https://api.star-history.com/chart?repos=fankes/MIUINativeNotifyIcon&type=date&legend=top-left&sealed_token=e08B7CwtCWLIhfayg8iVh4-3aBIVSVi2eNIWy2MbhxI2KND4ObyRmak37WHM3IGMOmmlFV8qaYfrTpqFA6IPjYuhCPNOlSCUeQ2Jj3Kt1bU--xm6e3Q6uQ)](https://www.star-history.com/?repos=fankes%2FMIUINativeNotifyIcon&type=date&legend=top-left)

## ライセンス

- [AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html)

```
Copyright (C) 2017 Fankes Studio(qzmmcn@163.com)

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU Affero General Public License as
published by the Free Software Foundation, either version 3 of the
License, or (at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU Affero General Public License for more details.

You should have received a copy of the GNU Affero General Public License
along with this program.  If not, see <https://www.gnu.org/licenses/>.
```

Powered by [YukiHook](https://github.com/HighCapable/YukiHook)

Copyright © 2017 Fankes Studio(qzmmcn@163.com)
