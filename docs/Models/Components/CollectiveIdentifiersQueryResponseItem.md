# CollectiveIdentifiersQueryResponseItem


## Fields

| Field                                                                         | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `collectiveIdentifierNumber`                                                  | *string*                                                                      | :heavy_check_mark:                                                            | Numer identyfikatora zbiorczego.                                              |
| `dateCreated`                                                                 | [\DateTime](https://www.php.net/manual/en/class.datetime.php)                 | :heavy_check_mark:                                                            | Data utworzenia identyfikatora zbiorczego.                                    |
| `invoiceCount`                                                                | *int*                                                                         | :heavy_check_mark:                                                            | Liczba faktura składająca się na identyfikator zbiorczy.                      |
| `createdInCurrentContext`                                                     | *bool*                                                                        | :heavy_check_mark:                                                            | Określa czy identyfikator zbiorczy został wygenerowany w bieżącym kontekście. |