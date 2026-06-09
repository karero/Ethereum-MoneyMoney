# Ether extension — deploy & branch scheme

## What runs (single source of truth)
MoneyMoney loads the extension from its sandbox, NOT from this clone:

    ~/Library/Containers/com.moneymoney-app.retail/Data/Library/Application Support/MoneyMoney/Extensions/Ether.lua

The installed file is authoritative. This clone is for version control only.

## Branch roles
| Branch | Meaning | Rule |
|--------|---------|------|
| `master` | mirror of upstream `Jacubeit/Ethereum-MoneyMoney` | never commit personal changes here |
| `local-live` | **exactly what is installed** (CoinGecko build, v0.21) | the build of record; backed up on the `karero` fork |
| `fix/*` | PR branches off upstream `master` | what you submit |

Note: the live build is functionally identical to the `fix/coingecko-price-source`
PR (CryptoCompare -> CoinGecko); only the version string differs (live 0.21 vs PR 0.3).
There is no USD-style personalization here, so the mixing risk is low.

## Deploy (clone -> live)
    EXT="$HOME/Library/Containers/com.moneymoney-app.retail/Data/Library/Application Support/MoneyMoney/Extensions"
    git checkout local-live
    cp "$EXT/Ether.lua" "$EXT/Ether.lua.bak.$(date +%Y%m%d-%H%M%S)"   # back up current first
    cp Ether.lua "$EXT/Ether.lua"                                     # deploy
    # then refresh the Ethereum account in MoneyMoney to test

## Rollback
    cp "$EXT/"Ether.lua.bak.<newest-timestamp> "$EXT/Ether.lua"

## Backup / off-machine copy
`git push origin local-live:refs/heads/local-live`  (origin = git@github.com:karero/Ethereum-MoneyMoney.git)

## Gotcha
This clone has `push.default = upstream` — a plain `git push origin <branch>`
silently retargets onto the fork's `master`. Always push with an explicit
refspec: `git push origin <branch>:refs/heads/<branch>`.
