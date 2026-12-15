# ACE Radio

[English](README.md) | [日本語](README.ja.md)

ACE Musicで曲を生成しながら連続再生する、ターミナル向けのラジオ風プレイヤーです。
WinAmp風のスペクトラム表示とプレイリスト操作を、1画面にまとめています。

本体は実行ファイル `ace-radio` です。Python依存は起動時に `uv` が解決します。
曲の生成には [ACE Music](https://acemusic.ai) を使います。

![ACE Radioのスクリーンショット](assets/images/ace-radio-screenshot.png)

## 必要なもの

起動には [uv](https://docs.astral.sh/uv/)、[ACE Music CLI](https://github.com/ACE-Music/ACE-Music-V1-Flash)（`acemusic`）、ffmpegが必要です。
ffmpegは再生とスペクトラム表示用です。

ACE Music CLIまたはffmpegが見つからない場合、起動前に不足内容とインストールコマンドを表示します。
承認したときだけ、可能な範囲でインストーラを実行します。
ACE Musicの初回セットアップでは、モデルのダウンロードに数GB規模の容量と時間が必要です。

## 起動方法

```bash
chmod +x ace-radio
./ace-radio ~/Music/ace-radio
```

出力先フォルダは必須です。なければ作成し、同じ出力先では同時に1つだけ起動できます。

## オプション

| オプション | 説明 | 既定値 |
| --- | --- | --- |
| `outdir` | 生成曲の保存先（位置引数） | なし（必須） |
| `-p`, `--prompt` | 生成プロンプト | lo-fi向けの英文プロンプト |
| `-d`, `--duration` | 目標尺（秒） | ACE Music側の既定 |
| `-f`, `--format` | `mp3` / `wav` / `flac` | `mp3` |
| `--ace-bin` | ACE Music CLIのパス | macOSのアプリ同梱CLI、または環境変数 |

環境変数でも同じ設定を渡せます。

`ACE_RADIO_PROMPT` / `ACE_RADIO_DURATION` / `ACE_RADIO_FORMAT` / `ACE_MUSIC_BIN`

```bash
./ace-radio ~/Music/ace-radio \
  -p "late night jazz radio, soft piano, brush drums" \
  -d 180 \
  -f mp3
```

## 操作キー

| キー | 動作 |
| --- | --- |
| Enter / Space | 再生・一時停止。待機中は選択中の曲を再生 |
| `n` | 次の曲へ |
| `g` | 無限生成の開始・停止 |
| `s` | スペクトラム表示の切り替え |
| `t` | スペクトラム配色テーマへフォーカス |
| ↑↓ | テーマ一覧の移動（選択は即反映） |
| `p` / Esc | プレイリストへフォーカスを戻す |
| `i` | STATION内のパス一覧の表示・非表示 |
| `q` | 終了 |

終了時は `SHUTDOWN` を表示したあと、再生と生成を止めてから画面の消灯演出へ進み、ターミナルに戻ります。

## 画面の見方

上部は生成状態とスペクトラムです。
左はプレイリストで、通し番号・Seed・音源形式を揃えて表示します。
中央のSTATIONはプロンプトと、保存先・設定ファイルなどのパスです。
右はスペクトラムの配色テーマで、10種類から選べます。

出力先に再生可能な曲がない初回起動では、最初の1曲を生成しているあいだ、スペクトラム領域に待機用のASCIIアニメーションを出します。

## ファイルの場所

| 用途 | 場所 |
| --- | --- |
| 生成曲 | 起動時に指定した `outdir` |
| アプリ設定 | `~/.config/ace-radio/settings.json` |
| 最後に再生した曲 | `outdir/.ace-radio-last-track` |
| 二重起動防止ロック | `outdir/.ace-radio-lock/` |
| 生成ログ | `outdir/.ace-radio-gen-{n}.err` |

生成ファイル名は `0001-s1234567890.mp3` の形式です。番号、Seed、拡張子の順です。
設定ファイルには、スペクトラムの表示有無と選択中の配色テーマを保存します。

## 補足

Pythonは3.11以上が必要です。依存パッケージはスクリプト先頭の宣言に従い、`uv` が用意します。
ACE Music CLIの既定探索順は、`--ace-bin`、PATH上の `acemusic`、`~/.local/bin/acemusic` です。
macOSでは `/Applications/ACE Music.app/Contents/MacOS/acemusic` も参照します。

## ライセンス

AceRadioはMIT Licenseです。詳細は [LICENSE](LICENSE) を見てください。

生成音源とACE Musicのモデルは別扱いです。生成の実行には、このリポジトリのMITだけでなく [ACE Music v1 Flash Community License](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash/blob/main/LICENSE) が適用されます。
ACE MusicのソースコードリポジトリはApache-2.0です。

## トラブルシューティング

動作確認はmacOSでのみ行っています。
WindowsやLinuxなどで起動・再生・生成時にエラーが出た場合は、表示されたエラー全文（特にターミナル上の出力）を手元のAIに渡し、原因の切り分けと修正を依頼してください。
`ace-radio` は単一ファイルなので、該当箇所の修正案をそのまま反映しやすい構成です。
