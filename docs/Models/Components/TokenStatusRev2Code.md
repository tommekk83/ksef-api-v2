# TokenStatusRev2Code

| Code | DisplayName | Opis |
| --- | --- | --- |
| Pending | Token w trakcie aktywacji | Token został utworzony, ale trwa jego aktywacja i nadawanie uprawnień.            Nie może być jeszcze wykorzystywany do uwierzytelniania. |
| Active | Token aktywny | Token jest aktywny i może być wykorzystywany do uwierzytelniania. |
| Revoking | Token w trakcie unieważniania | Token jest w trakcie unieważniania.            Nie może już być wykorzystywany do uwierzytelniania. |
| Revoked | Token unieważniony | Token został unieważniony i nie może być wykorzystywany do uwierzytelniania. |
| Failed | Aktywacja tokenu zakończona niepowodzeniem | Nie udało się aktywować tokenu. Należy wygenerować nowy token.            Obecny token nie może być wykorzystywany do uwierzytelniania. |
| NotYetActive | Token jeszcze nieaktywny | Token został wygenerowany poprawnie, ale okres jego ważności            jeszcze się nie rozpoczął. |
| AwaitingApproval | Token oczekuje na zatwierdzenie | Token został wygenerowany za pomocą tokena KSeF i oczekuje na zatwierdzenie. Do czasu zatwierdzenia nie może być używany do uwierzytelniania. |
| ApprovalExpired | Upłynął termin zatwierdzenia tokena | Upłynął czas na zatwierdzenie (24 godziny od nadania statusu `AwaitingApproval`). Token nie może już zostać zatwierdzony ani być wykorzystywany do uwierzytelniania. Należy ponownie zainicjować generowanie nowego tokena. |
| Expired | Token wygasł | Termin ważności tokenu upłynął. |
| FutureValue |  | Status tokenu nieznany w momencie wydania bieżącej wersji modelu.            Rzeczywisty kod statusu jest dostępny w polu `rawCode`,            a jego nazwa w polu `displayName`. |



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
| `FutureValue`      | FutureValue        |