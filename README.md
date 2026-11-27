# Dictator installers

Official installers of [Dictator](https://dictator.my): voice typing, speech-to-text and translation for Windows, macOS, Linux and Android.

The [latest release](https://github.com/upsoftt/dictator-releases/releases/latest) always holds the same files as the download section of https://dictator.my/#download. Older versions are removed when a new one comes out.

## Check a download

Every release has a `SHA256SUMS` file, and the same hashes are shown under the download buttons on the site (hover to see the full value, click to copy).

- Windows PowerShell: `Get-FileHash .\Dictator_<version>_x64_ru-RU.msi -Algorithm SHA256`
- Windows cmd: `certutil -hashfile Dictator_<version>_x64_ru-RU.msi SHA256`
- macOS: `shasum -a 256 Dictator_<version>_universal.pkg`
- Linux: `sha256sum -c SHA256SUMS --ignore-missing`

The result must match the line for that file in `SHA256SUMS`.

## Проверка загрузки

Установщики те же, что в разделе «Скачать» на https://dictator.my. Хеш SHA-256 каждого файла есть в `SHA256SUMS` выпуска и под кнопками скачивания на сайте. Сверить можно командами выше.
