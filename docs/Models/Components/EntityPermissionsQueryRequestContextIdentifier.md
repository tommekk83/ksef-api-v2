# EntityPermissionsQueryRequestContextIdentifier

Identyfikator kontekstu podmiotu, który nadał uprawnienia do obsługi faktur.
| Type | Value |
| --- | --- |
| Nip | 10 cyfrowy numer NIP |
| InternalId | Dwuczłonowy identyfikator składający się z numeru NIP i 5 cyfr: `{nip}-{5_cyfr}` |


## Fields

| Field                                                                                                                  | Type                                                                                                                   | Required                                                                                                               | Description                                                                                                            |
| ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `type`                                                                                                                 | [Components\EntityPermissionsContextIdentifierType](../../Models/Components/EntityPermissionsContextIdentifierType.md) | :heavy_check_mark:                                                                                                     | Typ identyfikatora.                                                                                                    |
| `value`                                                                                                                | *string*                                                                                                               | :heavy_check_mark:                                                                                                     | Wartość identyfikatora.                                                                                                |