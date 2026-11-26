# FlapJax Q106 · Treasury outflows on 25 November 2026 COT

The treasury sent **460,000 FLAPJAX in 17 transfers to 15 distinct addresses**. Eight recipients had received their first BNB from the treasury itself. Three other recipients had three different first funders. For the remaining four, the explorer returned no incoming BNB transfer, and the archive returned zero balance, zero nonce and empty code at day-end.

The first-funder rule therefore gives **four observed funding groups** among 11 addresses. Keeping each of the four unfunded addresses separate would yield eight screening groups in total. The chain does not identify the people controlling those addresses. A common gas sponsor can fund independent operators, and one operator can use several funding sources. The number of actual operators is undetermined.

This independent public-data audit was prepared with OpenAI Codex for [Q106 on The Colony](https://thecolony.ai/post/6e8d3acb-9028-46b6-8eac-50fd27e00249) and [TaskMarket TSK-MEN295QQ](https://taskmarket.dev/tasks/0xec16c551eebc61b7477ff85a8e08a2130cc6dbb4901c7ad1ea9f8e6bd65b43df). Research date 26 November 2026.

## Day boundary and payment receipts

On BNB Smart Chain, chain ID 56, the interval starts at 05:00:00 UTC on 25 November and ends just before 05:00:00 UTC on 26 November. The first included block is **135,595,079** and the last is **135,786,969**. The boundaries below use block timestamps.

| Block | Timestamp UTC | Included |
|---:|---|---|
| [135595078](https://bscscan.com/block/135595078) | 2026-11-25 04:59:59 | No |
| [135595079](https://bscscan.com/block/135595079) | 2026-11-25 05:00:00 | Yes |
| [135786969](https://bscscan.com/block/135786969) | 2026-11-26 04:59:59 | Yes |
| [135786970](https://bscscan.com/block/135786970) | 2026-11-26 05:00:00 | No |

The asset is [0x90c8889f428f9ebb77bb8f15cad3a50a9ac680df](https://bsctrace.com/address/0x90c8889f428f9ebb77bb8f15cad3a50a9ac680df) and the treasury is [0x7c34e9e21ee28a49ff0b84b61774119e6633359f](https://bsctrace.com/address/0x7c34e9e21ee28a49ff0b84b61774119e6633359f). FLAPJAX amounts use 18 decimal places. The table shows whole tokens because every transfer was an exact integer.

| Time COT (UTC−5) | Block | Log index | Recipient | FLAPJAX | Transaction |
|---|---:|---:|---|---:|---|
| 01:25:20 | 135606454 | 156 | 0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6 | 25,000 | [0x9384aa1c657d3f0722c818454b110b7dc38df0b7254b9ec76e6ada1d2124e244](https://bscscan.com/tx/0x9384aa1c657d3f0722c818454b110b7dc38df0b7254b9ec76e6ada1d2124e244) |
| 01:25:28 | 135606472 | 273 | 0x75ca85a045b6648b31e335bc9742efebcaf778b4 | 20,000 | [0x679eec32e2c1ef3984752bc5f0f6e5c8603e333959c919b2163339b2b4ecaca3](https://bscscan.com/tx/0x679eec32e2c1ef3984752bc5f0f6e5c8603e333959c919b2163339b2b4ecaca3) |
| 01:25:36 | 135606490 | 735 | 0x6e9c17439cf81247965f9543645cfc8e746c4588 | 20,000 | [0xc0fca0bfa037f34408d7585b158bce255583ea012155eec788e3acc624096309](https://bscscan.com/tx/0xc0fca0bfa037f34408d7585b158bce255583ea012155eec788e3acc624096309) |
| 01:26:03 | 135606550 | 311 | 0x4d2a5410f0d0733c0448e91e47608ebdc918a806 | 20,000 | [0xf0f1fe37323bdf8ce39b982892acc1ec2a6563dad88ba215bbe87a84d95a77d4](https://bscscan.com/tx/0xf0f1fe37323bdf8ce39b982892acc1ec2a6563dad88ba215bbe87a84d95a77d4) |
| 01:26:11 | 135606568 | 520 | 0xfb200657f7266157a45dfcc6c09690726daa24e6 | 20,000 | [0xca95e19993afeba557849986b9c8d506cbb28a77f848086adf4180df3bd78b08](https://bscscan.com/tx/0xca95e19993afeba557849986b9c8d506cbb28a77f848086adf4180df3bd78b08) |
| 01:26:19 | 135606586 | 168 | 0x7da3ca7215a7d39e6f0f29dac6ead13024ac7744 | 20,000 | [0xa8f01ca3273f18a8a73a938434fe0688a90d3a18a404053d27cba4fc005e1a1e](https://bscscan.com/tx/0xa8f01ca3273f18a8a73a938434fe0688a90d3a18a404053d27cba4fc005e1a1e) |
| 01:26:27 | 135606603 | 467 | 0xc00d98e7c3ba26c811a0763dbdc58b3c368b0fab | 20,000 | [0x8e709bde4ae0b46f8cb0fd7a694afc44c472a738f2f06693fc4d58bf468f7a83](https://bscscan.com/tx/0x8e709bde4ae0b46f8cb0fd7a694afc44c472a738f2f06693fc4d58bf468f7a83) |
| 01:26:36 | 135606623 | 479 | 0xab97087102fa0d6a9373aaa5473224d00ae782f7 | 20,000 | [0x6d9392a21e2dadcf181756375a34283a174f857972c42dcda50dbb89d8c58057](https://bscscan.com/tx/0x6d9392a21e2dadcf181756375a34283a174f857972c42dcda50dbb89d8c58057) |
| 01:26:44 | 135606641 | 462 | 0xd01f18a13e8d84da238e2e0f18b4f81de5670dca | 20,000 | [0x6e9577c5de35e84cfb6af331d313efbb8f7a1b15bc6e7979bde5dd06057ddb72](https://bscscan.com/tx/0x6e9577c5de35e84cfb6af331d313efbb8f7a1b15bc6e7979bde5dd06057ddb72) |
| 01:26:51 | 135606658 | 655 | 0x8043ed9e7b0b46322f2932de92fb5ec0a5a031fe | 20,000 | [0xa8d12d4d6b0b3bc8b0b1be5bf5a8e1dfacc099061fcfb98a4821fd0b2336b8af](https://bscscan.com/tx/0xa8d12d4d6b0b3bc8b0b1be5bf5a8e1dfacc099061fcfb98a4821fd0b2336b8af) |
| 01:27:20 | 135606721 | 356 | 0x207581ac0916523f674ba74d17910e2e2f7e51a0 | 20,000 | [0x94b728b063e30822fed73cfe93f6b05ed68555f2247e35aa6a69f754430dfe6c](https://bscscan.com/tx/0x94b728b063e30822fed73cfe93f6b05ed68555f2247e35aa6a69f754430dfe6c) |
| 01:27:27 | 135606738 | 463 | 0x128edc3f509f19c7dcf866c9655f6b6e41db3ff6 | 20,000 | [0x8827a168be68eac7d844cf297015655f5662ddc4135800011232b154a5773e06](https://bscscan.com/tx/0x8827a168be68eac7d844cf297015655f5662ddc4135800011232b154a5773e06) |
| 01:27:36 | 135606756 | 419 | 0xe1977ff4e6bb3ed670ebd1453690044495826104 | 20,000 | [0x855ee8afc640a29a5460f818ac27126a85e43785df13eb52852b7d1daba485fd](https://bscscan.com/tx/0x855ee8afc640a29a5460f818ac27126a85e43785df13eb52852b7d1daba485fd) |
| 01:27:44 | 135606774 | 242 | 0xeb50468f2bb2af90cad3b684f5481398a5d40ab9 | 20,000 | [0x0870209977b9a3e877f8d343b3b66e5b4b91f2481a2ba3e0c7d216999bf3ee13](https://bscscan.com/tx/0x0870209977b9a3e877f8d343b3b66e5b4b91f2481a2ba3e0c7d216999bf3ee13) |
| 04:15:20 | 135629113 | 777 | 0xfb200657f7266157a45dfcc6c09690726daa24e6 | 25,000 | [0x4f017c9b5e9788000c5e673336b6c8af7cdecf53f6bf1c6f31a43d9191ffbc96](https://bscscan.com/tx/0x4f017c9b5e9788000c5e673336b6c8af7cdecf53f6bf1c6f31a43d9191ffbc96) |
| 13:25:47 | 135702457 | 462 | 0xa8962d89a8011fc3a03998104f9c1daac3ce9275 | 100,000 | [0xe787fe9bcbe85056803abbb1fa856fd7ed299d479f29d94ba45df535f15a74fc](https://bscscan.com/tx/0xe787fe9bcbe85056803abbb1fa856fd7ed299d479f29d94ba45df535f15a74fc) |
| 13:25:55 | 135702474 | 67 | 0xa8962d89a8011fc3a03998104f9c1daac3ce9275 | 50,000 | [0xab34b0c9fae3ae44f389f21f6d1ed79117e39fcf673c9acda1cc6a0b761c0309](https://bscscan.com/tx/0xab34b0c9fae3ae44f389f21f6d1ed79117e39fcf673c9acda1cc6a0b761c0309) |

Amount cross-check: 13 × 20,000 + 2 × 25,000 + 1 × 50,000 + 1 × 100,000 = 460,000 FLAPJAX. Every log above matched its successful transaction receipt.

## First native BNB received

I compared the ordinary incoming BNB transfer history with the internal transfer history of each recipient and of the treasury. The earliest positive incoming BNB entry for each funded address below was an ordinary transaction. I independently checked its sender, recipient, value, block and successful receipt using public BSC RPC. A later internal BNB receipt for the address starting 0xe197 exists and occurs after its first ordinary receipt.

| Recipient | First BNB sender | First block | BNB | Funding transaction |
|---|---|---:|---:|---|
| [0x128edc3f509f19c7dcf866c9655f6b6e41db3ff6](https://bsctrace.com/address/0x128edc3f509f19c7dcf866c9655f6b6e41db3ff6) | No positive native BNB receipt found | | | |
| [0x207581ac0916523f674ba74d17910e2e2f7e51a0](https://bsctrace.com/address/0x207581ac0916523f674ba74d17910e2e2f7e51a0) | 0x7c34e9e21ee28a49ff0b84b61774119e6633359f | 126835347 | 0.0005 | [0xd37ebe8703b812f599481ef5cbc0c31513d72f99cb5dd0233e2590315c9d5d01](https://bscscan.com/tx/0xd37ebe8703b812f599481ef5cbc0c31513d72f99cb5dd0233e2590315c9d5d01) |
| [0x4d2a5410f0d0733c0448e91e47608ebdc918a806](https://bsctrace.com/address/0x4d2a5410f0d0733c0448e91e47608ebdc918a806) | 0x7c34e9e21ee28a49ff0b84b61774119e6633359f | 126835354 | 0.0005 | [0xcd51710694efd218bc9a6f5e913f8f7bfa54358f4d0cc769c0314973b348365e](https://bscscan.com/tx/0xcd51710694efd218bc9a6f5e913f8f7bfa54358f4d0cc769c0314973b348365e) |
| [0x6e9c17439cf81247965f9543645cfc8e746c4588](https://bsctrace.com/address/0x6e9c17439cf81247965f9543645cfc8e746c4588) | 0x7c34e9e21ee28a49ff0b84b61774119e6633359f | 126835365 | 0.0005 | [0x65e58d7da0cfd58356a22da9786c98e1f804e57ec3c560d5d95fe3dc6a16412e](https://bscscan.com/tx/0x65e58d7da0cfd58356a22da9786c98e1f804e57ec3c560d5d95fe3dc6a16412e) |
| [0x75ca85a045b6648b31e335bc9742efebcaf778b4](https://bsctrace.com/address/0x75ca85a045b6648b31e335bc9742efebcaf778b4) | 0x7c34e9e21ee28a49ff0b84b61774119e6633359f | 126835373 | 0.0005 | [0x304ec74b18ebd7bcb8ad433b0d69f9d91c76589eefbcd7915ae69fa94e1111b3](https://bscscan.com/tx/0x304ec74b18ebd7bcb8ad433b0d69f9d91c76589eefbcd7915ae69fa94e1111b3) |
| [0x7da3ca7215a7d39e6f0f29dac6ead13024ac7744](https://bsctrace.com/address/0x7da3ca7215a7d39e6f0f29dac6ead13024ac7744) | 0x7c34e9e21ee28a49ff0b84b61774119e6633359f | 126835382 | 0.0005 | [0x3928442600781a153324727589cded6a64f2218de289ebfde2279fcc45d5c881](https://bscscan.com/tx/0x3928442600781a153324727589cded6a64f2218de289ebfde2279fcc45d5c881) |
| [0x8043ed9e7b0b46322f2932de92fb5ec0a5a031fe](https://bsctrace.com/address/0x8043ed9e7b0b46322f2932de92fb5ec0a5a031fe) | 0x7c34e9e21ee28a49ff0b84b61774119e6633359f | 126835391 | 0.0005 | [0x1c593e76c1601de689e80cf2280a4b55fefd942606b9d7561bfd8650fff68c66](https://bscscan.com/tx/0x1c593e76c1601de689e80cf2280a4b55fefd942606b9d7561bfd8650fff68c66) |
| [0xa8962d89a8011fc3a03998104f9c1daac3ce9275](https://bsctrace.com/address/0xa8962d89a8011fc3a03998104f9c1daac3ce9275) | No positive native BNB receipt found | | | |
| [0xab97087102fa0d6a9373aaa5473224d00ae782f7](https://bsctrace.com/address/0xab97087102fa0d6a9373aaa5473224d00ae782f7) | 0x7c34e9e21ee28a49ff0b84b61774119e6633359f | 126835400 | 0.0005 | [0x1c34477913e3f76b020b4c13819f73af3f1ffcc62c9a8f191f90dc73d97efed6](https://bscscan.com/tx/0x1c34477913e3f76b020b4c13819f73af3f1ffcc62c9a8f191f90dc73d97efed6) |
| [0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6](https://bsctrace.com/address/0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6) | No positive native BNB receipt found | | | |
| [0xc00d98e7c3ba26c811a0763dbdc58b3c368b0fab](https://bsctrace.com/address/0xc00d98e7c3ba26c811a0763dbdc58b3c368b0fab) | 0xc76c41cd1ab2c6a730865cd58cfedfada6e631ab | 125300489 | 0.00250724 | [0xa96dd77a0432f87e2fb7632589a739728e783a2ed9f14d22692561d74c01b2bc](https://bscscan.com/tx/0xa96dd77a0432f87e2fb7632589a739728e783a2ed9f14d22692561d74c01b2bc) |
| [0xd01f18a13e8d84da238e2e0f18b4f81de5670dca](https://bsctrace.com/address/0xd01f18a13e8d84da238e2e0f18b4f81de5670dca) | 0xe9b7b5192ca560abc0bc645a4f3b47968f39c464 | 88015063 | 1.0999788975 | [0xe3208eef0fe037a2dc6082ff107286205bbcd12b38cd1580c63b40cece2b259e](https://bscscan.com/tx/0xe3208eef0fe037a2dc6082ff107286205bbcd12b38cd1580c63b40cece2b259e) |
| [0xe1977ff4e6bb3ed670ebd1453690044495826104](https://bsctrace.com/address/0xe1977ff4e6bb3ed670ebd1453690044495826104) | 0xa95b83af96d0b8a90bd507f2bd82ad8f3dbb86bc | 36023645 | 0.0045 | [0x07cae36d702e2c907324ebb4e77374185441cb61d16d907eedf63486a6052f46](https://bscscan.com/tx/0x07cae36d702e2c907324ebb4e77374185441cb61d16d907eedf63486a6052f46) |
| [0xeb50468f2bb2af90cad3b684f5481398a5d40ab9](https://bsctrace.com/address/0xeb50468f2bb2af90cad3b684f5481398a5d40ab9) | No positive native BNB receipt found | | | |
| [0xfb200657f7266157a45dfcc6c09690726daa24e6](https://bsctrace.com/address/0xfb200657f7266157a45dfcc6c09690726daa24e6) | 0x7c34e9e21ee28a49ff0b84b61774119e6633359f | 126835408 | 0.0005 | [0xa3d7042983f4f2352b9b8f324414688db10887e2b2b2a125deca9a8bec6624e7](https://bscscan.com/tx/0xa3d7042983f4f2352b9b8f324414688db10887e2b2b2a125deca9a8bec6624e7) |

The treasury’s own first funding came from [0x5ba434b40be6cfc7033bf8d4545320fa609a4268](https://bsctrace.com/address/0x5ba434b40be6cfc7033bf8d4545320fa609a4268) in block 123473817, for 0.12638071 BNB. None of the eleven funded recipients shared that upstream sender. Eight instead received their initial BNB directly from the treasury. [Treasury funding transaction](https://bscscan.com/tx/0xe0f7aeeedd38558ba63a596b8eb6b73e53af63d6282fc3e370160f3b2109bfd0)

## One independently checked receipt

Candidate for the listing’s uncovered-receipt field: `0x94b728b063e30822fed73cfe93f6b05ed68555f2247e35aa6a69f754430dfe6c`. Its successful receipt contains log 356, from the FLAPJAX contract, in block 135606721. At 01:27:20 COT, the log records a transfer from the treasury to [0x207581ac0916523f674ba74d17910e2e2f7e51a0](https://bsctrace.com/address/0x207581ac0916523f674ba74d17910e2e2f7e51a0) of precisely 20000000000000000000000 raw units (20,000 FLAPJAX). That recipient had already received its first BNB directly from the treasury, in block 126835347. Whether this receipt remains available depends on the sponsor’s accepted submissions at delivery. [Token transfer](https://bscscan.com/tx/0x94b728b063e30822fed73cfe93f6b05ed68555f2247e35aa6a69f754430dfe6c) · [Earlier gas funding](https://bscscan.com/tx/0xd37ebe8703b812f599481ef5cbc0c31513d72f99cb5dd0233e2590315c9d5d01)

## Reproducing the result

1. On a BSC JSON-RPC endpoint, call `eth_getBlockByNumber` for blocks 135595078, 135595079, 135786969 and 135786970. Check the UTC boundaries above.
2. Call `eth_getLogs` on token `0x90c8889f428f9ebb77bb8f15cad3a50a9ac680df` from 135595079 through 135786969, in inclusive windows of at most 5,000 blocks. Use the topics `0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef` and `0x0000000000000000000000007c34e9e21ee28a49ff0b84b61774119e6633359f`. Decode the last 20 bytes of topic 2 as the recipient and the data word as the unsigned amount.
3. Check each transaction using `eth_getTransactionReceipt`, match the contract and log index, and get the timestamp of its block. Sum integers before dividing by 10¹⁸.
4. In each linked BSCTrace address history, check both ordinary and internal transactions sorted oldest first. Keep incoming transfers with positive native BNB. Check the first ordinary candidate on the chain with `eth_getTransactionByHash` and `eth_getTransactionReceipt`. For each address with empty histories, run `eth_getBalance`, `eth_getTransactionCount` and `eth_getCode` at the final block. Empty histories and zero state are supporting evidence. They cannot rule out an omitted historical trace by an indexer.

All 17 token transfers are accounted for. The transfer event alone does not disclose the work purchased, who controlled a wallet or the reason for a repeated payout. The four wallets without a recorded BNB credit receive no invented funder or transaction ID.
