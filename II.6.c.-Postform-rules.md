To add custom post form rules, create `misc/rules/rules.txt` and/or `misc/rules/rules.<boardName>.txt`.

Each line in a file represents a single rule. The rules will be rendered as HTML (without doT.js, unlike [[II.6.b. Homepage, F.A.Q. page, header, footer|II.6.b. Homepage, F.A.Q. page, header, footer]]).

You may use `#include all` to include all rules from `misc/rules/rules.txt` into `misc/rules/rules.<boardName>.txt` and `#include N` (where N is a rule sequence number) to include a specific rule from `misc/rules/rules.txt` into `misc/rules/rules.<boardName>.txt`.

See `misc/rules/rules.txt.example` and `misc/rules/rules.b.txt.example` for examples.