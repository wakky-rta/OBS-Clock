# OBS-Clock

[English](#english) · [変更履歴](CHANGELOG.md)

## 概要

OBS Studio の画面に、PC のローカル日時を `YYYY/MM/DD HH:mm:ss` の24時間表記で重ねる時計です。表示例は `2026/12/31 23:59:59`。透明な背景に、黒い縁を付けた白い文字を描きます。必要なファイルは HTML 1点だけで、外部フォントやネット接続は不要です。

## 開発の意図・背景

配信や録画を見返したときに、プレイ中の時刻を秒単位で確認できるようにしました。ゲーム画面を隠す範囲を小さくするため、時計全体を **115×9 px** に収めています。OBS では時計だけを画面の隅などに移動できます。

## 使い方・クイックスタート

1. [OBS-Clock-115x9.html](OBS-Clock-115x9.html) を開き、GitHub の **Download raw file** で HTML 本体を保存します。
2. OBS のシーンに「ブラウザ」ソースを追加し、「ローカルファイル」を有効にして保存した HTML を選びます。
3. **幅を 115、高さを 9** に設定します。等倍のまま好きな位置に移動し、秒が進むことを確認します。

文字がぼやける場合は、ソースを等倍に戻し、位置を整数ピクセルに合わせてください。日時が合わない場合は、PC の時計とタイムゾーンを確認します。設定項目については [OBS のブラウザソース設定](https://obsproject.com/kb/Browser-Source)を参照してください。

## 内部処理の詳細

- **時刻の更新** — `tick()` が毎回 `new Date()` で現在時刻を読み、次の秒の境界までの時間を `1000 - now.getMilliseconds()` で求めます。描画が遅れても次回は PC の時刻を読み直します。
- **文字の配置** — `draw()` が年月日と時分秒をゼロ埋めし、空白と区切りを含む19文字を組み立てます。1文字は最大 5×7 ドット、横の送りは 6 px です。文字間の空きと両端の縁を含めると、幅は `19 × 5 + 18 + 2 = 115`、高さは `7 + 2 = 9` になります。
- **縁取り** — Canvas を透明に戻し、文字の各ドットに黒い 3×3 px の正方形を描きます。全体の縁を描き終えてから、各正方形の中央に白い 1×1 px の点を重ねます。

## 免責事項

- 本プロジェクトの成果物は現状のまま提供されます。ご自身の責任でご利用ください。利用により生じたいかなる損害や不利益についても、法令で認められる範囲で、作者は一切の責任を負わず、補償も行いません。
- 十分なテストを行っていないため、不具合が残っている可能性があります。不具合をご報告いただいても、返信・調査・修正などの対応ができない場合があります。

---

# English

[Changelog](CHANGELOG.md#english)

## Overview

OBS-Clock overlays the PC's local date and time in OBS Studio. It uses the 24-hour format `YYYY/MM/DD HH:mm:ss`, for example `2026/12/31 23:59:59`. White text with a black outline appears on a transparent background. The single HTML file works offline without external fonts.

## Motivation and background

The clock makes it easy to check the exact second a play happened when reviewing a stream or recording. The whole clock fits in **115×9 px** to keep the game visible. You can move it independently to any corner of the scene.

## Quick start and usage

1. Open [OBS-Clock-115x9.html](OBS-Clock-115x9.html) and use **Download raw file** on GitHub to save the HTML itself.
2. Add a **Browser** source to the OBS scene, enable **Local file** and select the saved HTML.
3. Set **Width to 115** and **Height to 9**. Move the source into position at its original size and check that the seconds advance.

If the text looks blurry, restore the original scale and position the source on whole pixels. If the date or time is wrong, check the PC clock and time zone. See [OBS Browser Source settings](https://obsproject.com/kb/Browser-Source).

## Implementation details

- **Timing** — On every call, `tick()` reads `new Date()` and schedules the next update at the next second boundary using `1000 - now.getMilliseconds()`. If rendering runs late, the next call reads the PC clock again.
- **Layout** — `draw()` zero-pads the date and time fields and builds a 19-character string including separators and a space. Each glyph occupies up to 5×7 dots with a 6 px advance. Including gaps and the outline, the width is `19 × 5 + 18 + 2 = 115` and the height is `7 + 2 = 9`.
- **Outline** — The script clears the canvas to transparent, draws a black 3×3 px square for each lit dot, then draws a white 1×1 px pixel at the center of each square in a second pass.

## Disclaimer

- This project is provided “as is”. Use it at your own risk. To the extent permitted by applicable law, the author accepts no liability and provides no compensation for any damage, loss or other adverse consequences arising from its use.
- Testing has been limited, and bugs may remain. The author may be unable to respond to bug reports, investigate issues or provide fixes.
