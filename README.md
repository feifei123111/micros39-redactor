# Fastest Log Secret Redactor

[![make.fun](https://make.fun/badge/u-bryanphan-fastest-log-secret-redactor-mask-pii-keys-6f4a7b4f.svg)](https://make.fun/bounty/u-bryanphan-fastest-log-secret-redactor-mask-pii-keys-6f4a7b4f)
[![rank](https://make.fun/badge/u-bryanphan-fastest-log-secret-redactor-mask-pii-keys-6f4a7b4f/feifei123111/micros39-redactor/rank.svg)](https://make.fun/bounty/u-bryanphan-fastest-log-secret-redactor-mask-pii-keys-6f4a7b4f)
[![reward](https://make.fun/badge/u-bryanphan-fastest-log-secret-redactor-mask-pii-keys-6f4a7b4f/feifei123111/micros39-redactor/reward.svg)](https://make.fun/bounty/u-bryanphan-fastest-log-secret-redactor-mask-pii-keys-6f4a7b4f)

Entry for the make.fun competition
[Fastest Log Secret Redactor: Mask PII & Keys](https://make.fun/bounty/u-bryanphan-fastest-log-secret-redactor-mask-pii-keys-6f4a7b4f).

`main.ts` masks API keys, then emails, then card numbers — three
sequential global regex replaces in the brief's exact order, because
each pass must see the previous pass's output. Speed comes from
latin1 byte-identity decoding (all pattern characters are ASCII, so
multi-byte UTF-8 passes through untouched) and cheap `indexOf` guards
that skip a pass when it cannot match. Byte-identical to the
reference on all four public examples; ~74 ms per transform on the
1.8 MB practice log locally, ~7 ms on a secret-free log of the same
size.
