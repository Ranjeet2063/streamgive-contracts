# Stellar CLI cheat sheet

Common `stellar contract invoke` commands for the `donation-vault` and
`ngo-registry` on Stellar testnet. These examples submit transactions; the CLI
simulates them first, then sends them unless you pass `--send=no`.

## Set up your shell

Install the [Stellar CLI](https://developers.stellar.org/docs/tools/cli) and
create or import funded testnet identities. Replace the contract IDs with
those for your deployment (the deploy script records them in
[`deployments.json`](../deployments.json)).

```sh
export NETWORK=testnet
export ADMIN=admin-testnet
export DONOR=donor-testnet
export NGO=ngo-testnet
export TREASURY=treasury-testnet
export APPROVER=approver-testnet
export NEW_ADMIN=new-admin-testnet
export VAULT_ID="REPLACE_WITH_DONATION_VAULT_CONTRACT_ID"
export REGISTRY_ID="REPLACE_WITH_NGO_REGISTRY_CONTRACT_ID"
export TOKEN_ID="REPLACE_WITH_TOKEN_CONTRACT_ID"
export NEW_WASM_HASH="REPLACE_WITH_NEW_WASM_HASH"

export ADMIN_ADDRESS="$(stellar keys address "$ADMIN")"
export DONOR_ADDRESS="$(stellar keys address "$DONOR")"
export NGO_ADDRESS="$(stellar keys address "$NGO")"
export TREASURY_ADDRESS="$(stellar keys address "$TREASURY")"
export APPROVER_ADDRESS="$(stellar keys address "$APPROVER")"
export NEW_ADMIN_ADDRESS="$(stellar keys address "$NEW_ADMIN")"
```

`--source` names a local Stellar CLI identity that can sign the required
authorization. Address arguments such as `--admin`, `--donor`, and `--ngo`
should be explicit `G...` addresses. Contract arguments such as `--registry`
and `--token` use `C...` contract IDs. Replace the `REPLACE_WITH_...` values
above with the contract IDs from your testnet deployment before running the
commands.

`NEW_WASM_HASH` is the 64-character hex Wasm hash of a replacement contract
build, as returned by `stellar contract upload` or computed from the release
`.wasm` file.

## Initialize

Normally the deploy script initializes both contracts atomically during
deployment with `__constructor`. Use `init` only for a contract deployed
without a constructor and not yet initialized. The address passed as `--admin`
must match the signing identity:

```sh
stellar contract invoke --id "$VAULT_ID" --source "$ADMIN" --network "$NETWORK" \
  -- init --admin "$ADMIN_ADDRESS"

stellar contract invoke --id "$REGISTRY_ID" --source "$ADMIN" --network "$NETWORK" \
  -- init --admin "$ADMIN_ADDRESS"
```

## Register an NGO

The NGO owner must sign both commands: set `--source` to the owner's identity
and pass the same address as `--owner`. A fresh entry starts unverified. Names
must be at most 200 bytes, contain at least one visible character, contain no
control characters, and remain unique after trimming and ignoring case.
`update_name` follows the same rules and is rejected once the NGO is verified.

```sh
stellar contract invoke --id "$REGISTRY_ID" --source "$NGO" --network "$NETWORK" \
  -- register --owner "$NGO_ADDRESS" --name "Example NGO"

stellar contract invoke --id "$REGISTRY_ID" --source "$NGO" --network "$NETWORK" \
  -- update_name --owner "$NGO_ADDRESS" --name "Example NGO Updated"
```

## Manage registry approvers

Only the registry admin can add or remove an approver, so the admin identity
signs `add_approver` and `remove_approver`. `list_approvers` is a read-only view
and requires no signature; `--send=no` only simulates the call. The admin can
always approve NGOs even when it is not in the approver list.

```sh
stellar contract invoke --id "$REGISTRY_ID" --source "$ADMIN" --network "$NETWORK" \
  -- add_approver --approver "$APPROVER_ADDRESS"

stellar contract invoke --id "$REGISTRY_ID" --source "$ADMIN" --network "$NETWORK" \
  -- remove_approver --approver "$APPROVER_ADDRESS"

stellar contract invoke --id "$REGISTRY_ID" --source "$ADMIN" --network "$NETWORK" --send=no \
  -- list_approvers
```

## Approve a registered NGO

The NGO must already be registered. The admin or an authorized registry
approver signs the request; set `--source` to that approver's identity and
`--approver` to its address:

```sh
stellar contract invoke --id "$REGISTRY_ID" --source "$ADMIN" --network "$NETWORK" \
  -- approve_ngo --approver "$ADMIN_ADDRESS" --ngo_owner "$NGO_ADDRESS"
```

## Reject or revoke an NGO

The admin or a listed registry approver signs. Set `--source` to that
approver's identity and pass the same address to `--approver`.

`reject_ngo` declines an unverified application, removes its registry entry so
the NGO can apply again, and records the opaque `--reason_code` in the emitted
event. `revoke_ngo` reverses an approval, leaving the entry registered but
unverified:

```sh
stellar contract invoke --id "$REGISTRY_ID" --source "$ADMIN" --network "$NETWORK" \
  -- reject_ngo --approver "$ADMIN_ADDRESS" --ngo_owner "$NGO_ADDRESS" --reason_code 3

stellar contract invoke --id "$REGISTRY_ID" --source "$ADMIN" --network "$NETWORK" \
  -- revoke_ngo --approver "$ADMIN_ADDRESS" --ngo_owner "$NGO_ADDRESS"
```

## Set and renew verification expiry

Only the registry admin can set the verification period or renew an entry, so
both commands are signed by the admin. `seconds` is added to the current ledger
timestamp when an NGO is approved or renewed; `0` disables expiry for future
approvals. Changing the period does not update existing expiry timestamps until
those entries are renewed. `renew_ngo` extends an already approved NGO
(including an expired one) by the configured period, but fails if no period is
set or the NGO is not verified.

```sh
stellar contract invoke --id "$REGISTRY_ID" --source "$ADMIN" --network "$NETWORK" \
  -- set_verify_period --seconds 31536000

stellar contract invoke --id "$REGISTRY_ID" --source "$ADMIN" --network "$NETWORK" \
  -- renew_ngo --ngo_owner "$NGO_ADDRESS"
```

## List registered NGOs

Read the total count or paginate registered NGO owner addresses from `ngo-registry` (read-only simulations; no transaction fee required):

```bash
# Total registered NGOs
stellar contract invoke --id "$REGISTRY_ID" --network "$NETWORK" \
  -- ngo_count

# Paginated list of NGO owner addresses (start, limit)
stellar contract invoke --id "$REGISTRY_ID" --network "$NETWORK" \
  -- list_ngos --start 0 --limit 20

# Paginated response including page metadata
stellar contract invoke --id "$REGISTRY_ID" --network "$NETWORK" \
  -- list_ngos_page --start 0 --limit 20
```

## Create a stream

The donor identity signs and funds the stream. `deposit` is in the token's
smallest units; `rate` is smallest units per second. Use a testnet token
contract ID for `TOKEN_ID`.

```sh
stellar contract invoke --id "$VAULT_ID" --source "$DONOR" --network "$NETWORK" \
  -- create_stream --donor "$DONOR_ADDRESS" --ngo "$NGO_ADDRESS" \
     --token "$TOKEN_ID" --deposit 100000000 --rate 1000
```

The call returns the new stream ID. Use that ID to withdraw from the stream.

## Read stream state

`get_stream` returns the full stream record, `pending_accrual` returns the gross
amount accrued so far, and `depletion_time` returns the ledger timestamp when
the balance reaches zero, or no timestamp if the stream will never deplete.
Replace `0` with the stream ID returned by `create_stream`.

These are read-only views: none requires authorization, so no account must
sign. The `--source` identity only provides the transaction source for
simulation, and `--send=no` prevents the CLI from submitting a transaction.

```sh
stellar contract invoke --id "$VAULT_ID" --source "$DONOR" --network "$NETWORK" --send=no \
  -- get_stream --stream_id 0

stellar contract invoke --id "$VAULT_ID" --source "$DONOR" --network "$NETWORK" --send=no \
  -- pending_accrual --stream_id 0

stellar contract invoke --id "$VAULT_ID" --source "$DONOR" --network "$NETWORK" --send=no \
  -- depletion_time --stream_id 0
```

## Withdraw accrued funds

The NGO identity associated with the stream must sign:

```sh
stellar contract invoke --id "$VAULT_ID" --source "$NGO" --network "$NETWORK" \
  -- withdraw --stream_id 0
```

## Manage a donor's stream

The stream's donor must sign each of these calls; the NGO cannot top up,
change the rate, or cancel a stream. Replace `0` with the stream ID returned
by `create_stream`.

`top_up` adds funds to the stream. `amount` is in the token's smallest units
and must meet the vault's minimum deposit; anything already accrued settles
to the NGO first:

```sh
stellar contract invoke --id "$VAULT_ID" --source "$DONOR" --network "$NETWORK" \
  -- top_up --stream_id 0 --amount 50000000
```

`modify_rate` changes the per-second rate. Accrued funds settle at the old
rate first, and `new_rate` is in the token's smallest units per second. A
rate increase also requires the stream's NGO to still be verified when a
registry is configured:

```sh
stellar contract invoke --id "$VAULT_ID" --source "$DONOR" --network "$NETWORK" \
  -- modify_rate --stream_id 0 --new_rate 2000
```

`cancel_stream` settles accrued funds to the NGO, refunds the unspent balance
to the donor, and closes the stream permanently:

```sh
stellar contract invoke --id "$VAULT_ID" --source "$DONOR" --network "$NETWORK" \
  -- cancel_stream --stream_id 0
```

## Keep storage alive

`bump_stream_ttl` bumps a stream's persistent-storage TTL in `donation-vault`,
and `bump_ngo_ttl` bumps a registered NGO entry's storage TTL in `ngo-registry`.
Neither call changes contract state or requires contract authorization, so
anyone can submit them: `--source` only needs to be any funded identity to
sign and pay the transaction fee (here `$DONOR` is used as an example).
Replace `0` with the stream ID to extend.

```sh
stellar contract invoke --id "$VAULT_ID" --source "$DONOR" --network "$NETWORK" \
  -- bump_stream_ttl --stream_id 0

stellar contract invoke --id "$REGISTRY_ID" --source "$DONOR" --network "$NETWORK" \
  -- bump_ngo_ttl --owner "$NGO_ADDRESS"
```

## Pause or resume the vault

Only the vault admin can pause or unpause it:

```sh
stellar contract invoke --id "$VAULT_ID" --source "$ADMIN" --network "$NETWORK" \
  -- pause

stellar contract invoke --id "$VAULT_ID" --source "$ADMIN" --network "$NETWORK" \
  -- unpause
```

## Change vault configuration

Configuration changes require the vault admin. Set a treasury before setting a
non-zero fee; fees are in basis points (100 bps = 1% and the maximum is
1,000 bps).

```sh
stellar contract invoke --id "$VAULT_ID" --source "$ADMIN" --network "$NETWORK" \
  -- set_treasury --treasury "$TREASURY_ADDRESS"

stellar contract invoke --id "$VAULT_ID" --source "$ADMIN" --network "$NETWORK" \
  -- set_fee_bps --fee_bps 100

stellar contract invoke --id "$VAULT_ID" --source "$ADMIN" --network "$NETWORK" \
  -- set_min_deposit --min_deposit 1000000

stellar contract invoke --id "$VAULT_ID" --source "$ADMIN" --network "$NETWORK" \
  -- set_registry --registry "$REGISTRY_ID"
```

## Transfer the admin role

Both the vault and registry use the same two-step handshake. The current admin
must sign `propose_admin` and `cancel_admin_proposal`; the proposed admin must
sign `accept_admin`. The current admin remains in control until the proposed
admin accepts, and proposing the current admin fails. The examples below target
the registry; use `--id "$VAULT_ID"` for the vault.

Propose the change as the current admin:

```sh
stellar contract invoke --id "$REGISTRY_ID" --source "$ADMIN" --network "$NETWORK" \
  -- propose_admin --new_admin "$NEW_ADMIN_ADDRESS"
```

Accept it as the proposed admin:

```sh
stellar contract invoke --id "$REGISTRY_ID" --source "$NEW_ADMIN" --network "$NETWORK" \
  -- accept_admin
```

Or cancel the pending proposal as the current admin:

```sh
stellar contract invoke --id "$REGISTRY_ID" --source "$ADMIN" --network "$NETWORK" \
  -- cancel_admin_proposal
```

`set_min_deposit` is in the token's smallest units. To check a function's
argument names for your installed CLI version, append `--help` after its name,
for example `-- set_fee_bps --help`. For simulation without submitting, add
`--send=no` before `--`.

## Timelocked contract upgrades

Only the contract admin can propose, execute, or cancel an upgrade. Set
`--source` to the admin identity. `propose_upgrade` records the replacement
Wasm hash as pending; `execute_upgrade` succeeds once the configured
`upgrade_delay` has elapsed, and `cancel_upgrade` withdraws a pending proposal
without upgrading.

Both contracts expose the same upgrade flow. Use `$VAULT_ID` for
`donation-vault` or `$REGISTRY_ID` for `ngo-registry`:

```sh
stellar contract invoke --id "$VAULT_ID" --source "$ADMIN" --network "$NETWORK" \
  -- propose_upgrade --new_wasm_hash "$NEW_WASM_HASH"

stellar contract invoke --id "$VAULT_ID" --source "$ADMIN" --network "$NETWORK" \
  -- execute_upgrade

stellar contract invoke --id "$VAULT_ID" --source "$ADMIN" --network "$NETWORK" \
  -- cancel_upgrade

stellar contract invoke --id "$REGISTRY_ID" --source "$ADMIN" --network "$NETWORK" \
  -- propose_upgrade --new_wasm_hash "$NEW_WASM_HASH"

stellar contract invoke --id "$REGISTRY_ID" --source "$ADMIN" --network "$NETWORK" \
  -- execute_upgrade

stellar contract invoke --id "$REGISTRY_ID" --source "$ADMIN" --network "$NETWORK" \
  -- cancel_upgrade
```

## Transfer an NGO to a new owner

Moving a registered NGO to a new owner address is a two-step handshake on
`ngo-registry` that preserves the NGO's verification status:

1. **Propose the transfer** — the current NGO owner must sign (`--source "$NGO"`).
2. **Accept the transfer** — the proposed new owner must sign (`--source "$NEW_NGO"`).

```sh
export NEW_NGO=new-ngo-testnet
export NEW_NGO_ADDRESS="$(stellar keys address "$NEW_NGO")"

# Step 1: Current NGO owner proposes the transfer
stellar contract invoke --id "$REGISTRY_ID" --source "$NGO" --network "$NETWORK" \
  -- propose_owner_transfer --current_owner "$NGO_ADDRESS" --new_owner "$NEW_NGO_ADDRESS"

# Step 2: Proposed new owner accepts the transfer
stellar contract invoke --id "$REGISTRY_ID" --source "$NEW_NGO" --network "$NETWORK" \
  -- accept_owner_transfer --old_owner "$NGO_ADDRESS" --new_owner "$NEW_NGO_ADDRESS"
```

## Renounce the vault admin role

> **Warning:** `renounce_admin` is **permanent and cannot be undone**. Once
> confirmed, the admin key and any pending admin proposal are removed and every
> admin-gated operation on `donation-vault` (pausing, fee and limit changes,
> registry updates, surplus sweeps, and contract upgrades) is permanently
> disabled.

The current vault admin must sign (`--source "$ADMIN"`):

```sh
stellar contract invoke --id "$VAULT_ID" --source "$ADMIN" --network "$NETWORK" \
  -- renounce_admin
```
