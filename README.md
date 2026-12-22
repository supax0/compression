<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# ضغط

**ديفليت وجي زيب وبي زيب2 وإل زد4 وإل زد إم إيه وإكس زد وزد ستاندرد**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

**العربية** · [English](docs/en/README.md)

</div>

<div dir="rtl">

صيغ الضغط الشائعة بدوال متشابهة: تدخل بايتات، وتخرج بايتات أو خطأ. وكل تنفيذ مكتوب بالسلطان ولا يحتاج إلى مكتبة خارجية.

## الميزات

- ضغط وفك لكل الصيغ، إلا بي زيب2 ففك فقط
- يعمل ديفليت وجي زيب أيضا على بيانات تصل قطعة بعد قطعة
- حدود لحجم الناتج، فلا يستهلك مدخل صغير غيغابايتات
- التحقق من مجاميع التحقق في الصيغة
- قواميس زد ستاندرد عند الفك

## التثبيت

باستعمال [سوباكس](https://github.com/sultan-language/supax)، من دليل المشروع:

<div dir="ltr">

```sh
supax add compression
```

</div>

## الوحدات

| الوحدة | الاسم الإنجليزي | المحتوى |
|---|---|---|
| `ضغط.ديفليت` | `compression.deflate` | ديفليت الخام (RFC 1951) |
| `ضغط.جي_زيب` | `compression.gzip` | صيغة جي زيب |
| `ضغط.بي_زيب2` | `compression.bzip2` | فك بي زيب2 |
| `ضغط.إل_زد4` | `compression.lz4` | كتل إل زد4 وإطاراته |
| `ضغط.إل_زد_إم_إيه` | `compression.lzma` | إل زد إم إيه وإل زد إم إيه2 |
| `ضغط.إكس_زد` | `compression.xz` | حاوية إكس زد |
| `ضغط.زد_ستد` | `compression.zstd` | زد ستاندرد (RFC 8878) |

## ملاحظات

- للمدخلات غير الموثوقة، اختر دالة الفك التي تأخذ حدا للناتج.
- إطارات إل زد4 التي تحتاج إلى قاموس غير مدعومة.

## الاعتماديات

تثبت تلقائيا: [checksum](https://github.com/supax0/checksum)، [crypto](https://github.com/supax0/crypto)، [data_encoding](https://github.com/supax0/data_encoding)، [xxhash](https://github.com/supax0/xxhash)

## الترخيص

[MIT](LICENSE)

</div>
