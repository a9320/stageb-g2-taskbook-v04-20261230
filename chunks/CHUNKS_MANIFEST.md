# CHUNKS_MANIFEST · givegpt.rar · base64 分块（3 块）

**目标文件**：`givegpt.rar`，12624 字节，SHA-256 `5cc9fccd1092ac438bccf5c0001db0086aef7b1ae5f028ea0decb15dca644fb1`。
**拼法**：按 part01 → part03 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 16832 个字符的 base64 串；`base64.b64decode(...)` 后应为 12624 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `d876c287959c58b5bae79bf3f34141b0b325ea2335e020ec11bcb6015707d2b8` | 6000 | `394d5131ca13639841364df98f39eb0d0478d993b4478c427ab4f407ee58e3ff` |
| `part02.txt` | 8000 | `ca0449f36e0fe6a65fb47211bc1c0c3251af718b75f7dc9c66e424a65410e4a2` | 6000 | `d65b97b5afb4ef0dca5d1c17509b5212e7688b0b2d08d9bddc6097abcd30c356` |
| `part03.txt` | 832 | `3c0fc66213a8ccbe25d4b25c27f4d255491c9a09f2891010dab3f05379ea742a` | 624 | `51f3836dae4ac82b60136177e5ff4ace8545f5f1108a59f73625f7fe5a24e723` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "d876c287959c58b5bae79bf3f34141b0b325ea2335e020ec11bcb6015707d2b8", "decoded_bytes": 6000, "decoded_sha256": "394d5131ca13639841364df98f39eb0d0478d993b4478c427ab4f407ee58e3ff"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "ca0449f36e0fe6a65fb47211bc1c0c3251af718b75f7dc9c66e424a65410e4a2", "decoded_bytes": 6000, "decoded_sha256": "d65b97b5afb4ef0dca5d1c17509b5212e7688b0b2d08d9bddc6097abcd30c356"}, {"part": "part03.txt", "chars": 832, "text_sha256": "3c0fc66213a8ccbe25d4b25c27f4d255491c9a09f2891010dab3f05379ea742a", "decoded_bytes": 624, "decoded_sha256": "51f3836dae4ac82b60136177e5ff4ace8545f5f1108a59f73625f7fe5a24e723"}]
```

