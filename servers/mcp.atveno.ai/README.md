# mcp.atveno.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/mcp.atveno.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://mcp.atveno.ai/mcp` | 16 | [`04861bb9be1b`](1fad51dd3158fc5cbef7.json) | 2026-12-30 |

## Tools at `https://mcp.atveno.ai/mcp`

- `check_london`: `Check whether compiled contract code runs on Atveno, which has the London instruction set: finds PUSH0, MCOPY, TLOAD and other later opcode…`
- `get_address`: `Balance, nonce and type of one Atveno address, the tokens it holds and, for a contract, its name, size and creator.`
- `get_address_history`: `List what an Atveno address did, newest first: its transactions, its token transfers or the internal transfers of contracts.`
- `get_block`: `Details of one Atveno block: time, miner, difficulty, reward, gas and transactions.`
- `get_contract_source`: `Source files, compiler settings and ABI of a contract that is verified on the Atveno explorer. Without a file name it lists the files and t…`
- `get_events`: `Find events that Atveno contracts emitted, newest first. Searches backwards in steps of 5000 blocks, up to 125000 blocks per call, and says…`
- `get_mining_info`: `Current mining state of Atveno: difficulty, block reward, estimated network hashrate, block times and who mined the recent blocks.`
- `get_network_info`: `Connection details of the Atveno Testnet (chain ID, RPC, explorer, faucet, compiler target), the latest block and suggested transaction fee…`
- `get_token`: `Look up a token on Atveno by contract address, or search tokens by name or symbol: decimals, supply, holders and type.`
- `get_transaction`: `Status and details of one Atveno transaction: pending, successful or failed, how many confirmations it has, the fee paid, token transfers a…`
- `prepare_contract_call`: `Prepare an unsigned call of a contract function on the Atveno Testnet, such as a token approval, for the user to sign in their own wallet.…`
- `prepare_deployment`: `Prepare the unsigned transaction that deploys a compiled contract to the Atveno Testnet, after checking that the code fits its London instr…`
- `prepare_transfer`: `Prepare an unsigned transfer of ATV or of an ERC-20 token on the Atveno Testnet for the user to sign in their own wallet. This tool only pr…`
- `read_contract`: `Call a read-only function of an Atveno contract and decode the result. Costs nothing and changes nothing.`
- `read_doc`: `Read one page of the official Atveno documentation as Markdown. Take the path from search_docs.`
- `search_docs`: `Search the official Atveno documentation: network parameters, consensus (PoDW, TensynHash), mining, running a node, contract development an…`

## Changes

- None observed since we started watching.

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://mcp.atveno.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
