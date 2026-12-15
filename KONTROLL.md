# CI kontrollimine

| Katse | Oodatav tulemus | Tegelik tulemus | Selgitus |
|---|---|---|---|
| Korrektne programm | Success | Success | Programm töötab. |
| Süntaksiviga | Failure | Failure | Funktsiooni lõpust puudub koolon. |
| Käitusaegne viga | Failure | Failure | Nulliga jagamine. |
| Loogikaviga | Success | Success | Programm töötab, aga pindala on vale. |

## Järeldused

1. CI tuvastab süntaksivigu ja käitusaegseid vigu.
2. Praegune CI ei tuvasta loogikavigu.
3. Üksustestid on vajalikud, et kontrollida programmi tulemuste õigsust.