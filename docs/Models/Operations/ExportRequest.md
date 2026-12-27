# ExportRequest

Dane wejściowe określające kryteria i format eksportu paczki faktur.


## Fields

| Field                                                                                 | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `encryption`                                                                          | [Operations\ExportEncryption](../../Models/Operations/ExportEncryption.md)            | :heavy_check_mark:                                                                    | Informacje wymagane do zaszyfrowania wyniku zapytania.                                |
| `onlyMetadata`                                                                        | *?bool*                                                                               | :heavy_minus_sign:                                                                    | Określa, czy zwrócić tylko metadane faktur (plik _metadata.json bez faktur).          |
| `filters`                                                                             | [Operations\Filters](../../Models/Operations/Filters.md)                              | :heavy_check_mark:                                                                    | Zestaw filtrów do wyszukiwania faktur.                                                |
| `compressionType`                                                                     | [?Operations\ExportCompressionType](../../Models/Operations/ExportCompressionType.md) | :heavy_minus_sign:                                                                    | Typ kompresji. Obsługiwane typy: Zip oraz TarGz. Domyślna kompresja to Zip.           |