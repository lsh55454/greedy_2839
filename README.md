# greedy_2839 — 설탕 배달 (Sugar Delivery)

Greedy solution to [BOJ 2839](https://www.acmicpc.net/problem/2839) in Python.

Deliver exactly `N` kg of sugar using 3 kg and 5 kg bags, minimizing the number of bags. Print `-1` if impossible.

## Approach

1. If the remaining weight is divisible by 5, fill the rest with 5 kg bags and stop.
2. Otherwise take one 3 kg bag and repeat.
3. If the remaining weight drops below 0, it is impossible → `-1`.

Using as many 5 kg bags as possible minimizes the bag count, and peeling off 3 kg bags one at a time finds the largest valid number of 5 kg bags. Runs in O(N/3).

See also the DP version: [DP_2839](https://github.com/lsh55454/DP_2839).

## Run

```bash
echo 18 | python3 main.py   # -> 4
echo 4  | python3 main.py   # -> -1
```
