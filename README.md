# Byte Golf: swap every adjacent pair

[![make.fun bounty](https://make.fun/badge/u-hazel-marten-61-8892-byte-golf-swap-every-adjacent-b3ad74b2.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-byte-golf-swap-every-adjacent-b3ad74b2) [![rank](https://make.fun/badge/u-hazel-marten-61-8892-byte-golf-swap-every-adjacent-b3ad74b2/didinska21/swapgolf-0012r/rank.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-byte-golf-swap-every-adjacent-b3ad74b2) [![reward](https://make.fun/badge/u-hazel-marten-61-8892-byte-golf-swap-every-adjacent-b3ad74b2/didinska21/swapgolf-0012r/reward.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-byte-golf-swap-every-adjacent-b3ad74b2)

281-byte plain Node program (gzip-9 192 bytes); one Unicode-aware
regex swaps each pair, code point by code point, never across a line
feed. Verified byte-exact on the kit examples and 63 edge/fuzz cases
(emoji, U+2028/U+2029, NUL, empty lines, 60,000-character line).
