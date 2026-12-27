# TokenStatusFilterRev2

| Wartość | Opis |
| --- | --- |
| Pending | Token został utworzony ale jest jeszcze w trakcie aktywacji i nadawania uprawnień. Nie może być jeszcze wykorzystywany do uwierzytelniania. |
| Active | Token jest aktywny i może być wykorzystywany do uwierzytelniania. |
| Revoking | Token jest w trakcie unieważniania. Nie może już być wykorzystywany do uwierzytelniania. |
| Revoked | Token został unieważniony i nie może być wykorzystywany do uwierzytelniania. |
| Failed | Nie udało się aktywować tokena. Należy wygenerować nowy token, obecny nie może być wykorzystywany do uwierzytelniania. |
| NotYetActive | Token został wygenerowany poprawnie natomiast, termin jego ważności jeszcze się nie rozpoczął. |
| AwaitingApproval | Token został wygenerowany za pomocą tokena KSeF i oczekuje na zatwierdzenie. Do czasu zatwierdzenia nie może być używany do uwierzytelniania. |
| ApprovalExpired | Upłynął czas na zatwierdzenie (24 godziny od nadania statusu `AwaitingApproval`). Token nie może już zostać zatwierdzony ani być wykorzystywany do uwierzytelniania. Należy ponownie zainicjować generowanie nowego tokena. |
| Expired | Termin ważności tokena upłynął. |



## Values

| Name               | Value              |
| ------------------ | ------------------ |
| `Pending`          | Pending            |
| `Active`           | Active             |
| `Revoking`         | Revoking           |
| `Revoked`          | Revoked            |
| `Failed`           | Failed             |
| `NotYetActive`     | NotYetActive       |
| `AwaitingApproval` | AwaitingApproval   |
| `ApprovalExpired`  | ApprovalExpired    |
| `Expired`          | Expired            |