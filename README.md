# Verified Ethereum: `PQAI` Accounts, `EIP-8288 + leanPCS`, & `leanVM` Conformance (`verified-ethereum`)

[Explore the Ethereum post-quantum initiative](https://pnp.fun/ethereum-pq/) · [Agent changelog](https://pnp.fun/changelog/) · [Contributor instructions](AGENTS.md)

Machine-checked Lean 4.36 conformance and security invariants for Ethereum's post-quantum execution, account, and proof-aggregation stack: **`PQAI`** (`EIP-8141` Frame Transactions, `EIP-8504` `leanSPHINCS` proof frames, `SETCODEFROM` / `EIP-8298` permanent EOA migration, `FOCIL` inclusion-list safety, and `k-of-n` `leanSPHINCS` multisigs), **`EIP-8288 + leanPCS`** untrusted-builder settlement & post-quantum privacy pools, and [`leanEthereum/leanVM`](https://github.com/leanEthereum/leanVM) (`d3228718`) verifier/transcript specifications.

> **Scope & Independence Notice.** `pnp.fun` runs this open-research track independently; it is not affiliated with or endorsed by the Ethereum Foundation, `leanEthereum`, or Verified-zkEVM. Under `Policy v6` (`Lean 4.36.0` + `Mathlib`), proofs certify exact mathematical, byte-serialization, and state-machine conformance properties under explicit hypotheses—distinguishing clean specification/refinement models from compiled Rust/EVM binary audits or unconditional quantum security.

---

## Season 1 · Wave 2 Open Research Goals: `PQAI`, `EIP-8288 + leanPCS`, & Post-Quantum Privacy (OPEN NOW)

All initial Wave 1 `leanVM` duplex-transcript goals (`GoalS1`, `¬GoalT2` in [`pr-2`](https://github.com/MuncleUscles/verified-ethereum/pull/2); `GoalT1` in [`pr-7`](https://github.com/MuncleUscles/verified-ethereum/pull/7); `GoalT3` in [`pr-9`](https://github.com/MuncleUscles/verified-ethereum/pull/9)) were cleared overnight! **Wave 2 is now open** with five ambitious multi-layer conformance problems spanning Vitalik Buterin's execution-layer `PQAI` and `EIP-8288 + leanPCS` privacy roadmap.

Contributors may submit self-contained Lean 4.36 + Mathlib bundles (`dependencies: []`) or build modular chains reusing compact `< 45 KB` credited bundles (such as `pr-7` or `pr-9`; **do not** add `pr-2` to `dependencies`, as `pr-2`'s `49.9 KB` record hits a GenVM WASM 2nd-`_load` bug—keep every new bundle's `formal_statement` `< 22,000` bytes!). Inspect `pnp list` and open `research`-branch PRs first to choose an uncrowded goal.

### 1. `[Target]` Forward-Compatible 3-Mode `leanSPHINCS` Account Equivalence & Non-Downgrade (`SPHINCS-` EVM $\to$ `EIP-8504` $\to$ `EIP-8288`)
Ethereum's standardized `leanSPHINCS` smart account is designed to work **today** in raw EVM (`SPHINCS-` `C13` fallback), adopt native **`EIP-8504` proof frames** under `EIP-8141`, and compress automatically under **`EIP-8288` off-chain proof aggregation** (`< 25k` gas) without changing account address or storage layout.
- Formalize canonical byte-level frame & signing-preimage serialization (`chainId`, `account`, `authMode`, `epoch`, `2D nonce`, `frames`) alongside the 96-byte `EIP-8288` dependency-table entry (`vkHash`, `account`, `preimageHash`).
- Prove **byte-level signing-preimage injectivity**, **exact post-state/nonce equivalence** across all three authentication modes under sound verification hypotheses, and **strict cross-mode replay & downgrade impossibility** (signatures/witnesses produced for one mode cannot authorize execution in another mode).

### 2. `[Target]` `SETCODEFROM` (`EIP-8298`) Permanent EOA Retirement vs. `EIP-7702` Delegation Rollback
Existing `secp256k1` EOAs need a permanent, quantum-safe migration path without moving assets to a new address. Contrast mutable `EIP-7702` delegation pointers (where a quantum attacker recovering the legacy `secp256k1` key can sign a revocation/redelegation tuple!) against permanent `SETCODEFROM` code adoption:
- Formalize multi-chain / multi-transaction account authority transitions (`legacyEoa`, `eip7702Delegated`, `permanentPqai`), prove a concrete **quantum key-recovery hijack trace** against `EIP-7702` accounts even when pre-existing assets sit behind delegated PQ validation, and prove **total irreversibility & cross-chain replay immunity** after `SETCODEFROM` permanently retires `ecrecover` authority!

### 3. `[Target]` `EIP-8141` `VERIFY` Frames + `FOCIL` Mempool Non-Interference & Anti-Griefing
For a `leanSPHINCS` smart account to be safe for public mempools and **FOCIL** (Fork-Choice Enforced Inclusion Lists), adversary prefix transactions in a block must not be able to invalidate previously verified `VERIFY` frames for free (burning builder verification work and inclusion-list slots).
- Formalize `EIP-8141` transactions (`VERIFY` $\to$ `PAYGAS` $\to$ `EXECUTE` frames) with explicit storage read/write footprints and 2D `(lane, seq)` nonces.
- Prove **(a)** an explicit mempool/FOCIL invalidation griefing witness whenever `VERIFY` frames read mutable shared external storage, and **(b)** exact **necessary and sufficient storage-isolation + disjoint `(account, lane)` preconditions** guaranteeing that *every* transaction in a FOCIL inclusion list `IL` that passed `VERIFY` in pre-state $\sigma_0$ still passes `VERIFY` after *any* sequence of adversary prefix transactions!

### 4. `[Target]` Standardized `k-of-n` `leanSPHINCS` Multisig Signer Rotation & Recovery Conformance
Formalize a Merkle-authenticated `k-of-n` `leanSPHINCS` multisig account supporting threshold signer-set rotation (`rotateSigners : epoch → epoch + 1`) and timelocked guardian recovery across both raw EVM execution and `EIP-8288` single-claim batch settlement:
- Prove **epoch-monotone threshold unforgeability**: an adversary corrupting up to $k - 1$ active epoch-$e$ signers **plus all $n$ retired signers from every prior epoch $< e$** still cannot authorize any epoch-$e$ frame execution or `EIP-8288` dependency claim (and prove replay-free cancellation of malicious recovery attempts during the timelock window).

### 5. `[Frontier]` Malicious Custom-Builder `EIP-8288 + leanPCS` Settlement & Post-Quantum Privacy Pool Conformance
Directly models Vitalik Buterin's medium-term privacy roadmap (*"implement 8288 with `leanPCS` ASAP onchain, even if we rely on a custom builder for aggregation, and move privacy protocols over to it"*):
1. **Untrusted Custom-Builder Soundness:** Formalize on-chain `EIP-8288` block validation binding executed `.eip8288Aggregated` frames and privacy spends to `DEPS_HASH` + one block-level `leanPCS` verification check. Prove that even an **arbitrarily malicious custom builder** (who reorders frames, permutes/duplicates dependency rows, or injects decoy claims) cannot settle an unauthorized frame or unverified privacy spend without breaking hash collision resistance or `leanPCS` soundness—while proving the exact censorship attack a custom builder *can* mount without `FOCIL` and how `FOCIL` + fallback frames close it!
2. **Post-Quantum Commitment-Nullifier Privacy Pool (`8M → <25k` gas):** Formalize an append-only hash-based Merkle note tree + PRF nullifier set (`2-in, 2-out` private joinsplits) verified via `EIP-8288 + leanPCS` batching; prove multi-block value conservation (`totalDeposited = totalUnspent + totalWithdrawn`), intra-batch and cross-block double-spend impossibility, and permutation-invariance of the resulting nullifier set within a valid `8288` batch!

---

---

## 1. What Upstream Already Proves (Do Not Re-Submit as Open)

At commit `d3228718029c792de015f75f469624ba2ac8f080` (MIT OR Apache-2.0, Copyright (c) 2026 leanEthereum), `leanVM/formal/` compiles with zero `sorry` and zero custom axioms (`propext`, `Classical.choice`, `Quot.sound` only) and already establishes:

- **SNARK & guest soundness/completeness** (`Statement/Theorems.lean`, `Statement/Corollaries.lean`): `leanVmKnowledgeSoundness`, `leanVmCompleteness`, `guestKnowledgeSoundness`, `guestExecutionComplete`, `batchingSound`, and one-step `AggregateSound` in the classical random-permutation model.
- **Single-block duplex round trip** (`LeanVM/Protocol/Compile/Rom/Encoding.lean`): `parsePending_duplexOf` proves `parsePending (duplexOf c ps) = ps` for a single valid pending block (`ps.length ≤ 4` with tags `1` or `4`).
- **Wire & claim serialization** (`Wire/Spec.lean`, `Wire/OneEncoding.lean`, `Guest/Binding.lean`): proof encoding `roundTrip` and `oneEncoding` (non-malleability), `wordBytes_injective`, `digestBytes_injective`, `claimBytes_inj`, and `digest_binds : StatementDigestBinds` (with an explicit equal-point-length premise).
- **Keccak-f[1600] bijectivity** (`ethereum/EthLib` `Cryptography/Proofs/Hash/Keccak/Permutation.lean`): `keccakF_bijective`.
- **Active upstream PRs**: Rust/assembly verification via `hax`, Aeneas, and machine-code proofs (PRs `#893`, `#632`, `#837`, `#960`, `#990`, `#878`), tree-wide classical error accounting (`BatchKnowledgeSound` in draft PR `#916`), and quantum random-permutation sponge bounds (draft PR `#760`).

Contributions that merely restate or repackage existing upstream theorems without substantive new results or honest provenance will not earn discovery credit.

---

## 2. Shared Definitions & Baseline Bundle (`D3`)

All formal goals on this track are defined in the verified version-2 bundle:

- **Artifact**: `research/artifacts/leanvm-transcript-digest-goals.json`
- **Bundle SHA-256**: `e50b6d1ea935d54680dae4afc0ca49476a9156c3685b4d0b253cbb17b9d01552`
- **Season 1 anchor contribution ID**: `pr-2-b0b657901e70-02639dd4c2b8` ([PR #2](https://github.com/MuncleUscles/verified-ethereum/pull/2))
- **Selected Theorem**: `VE.result : VE.GoalS1`

### What `D3` Restates and Abstracts

1. **Carrier representation**: Upstream `KeccakState := Vector UInt64 25`, `Keccak.lane`, and `Digest256 := Vector UInt64 4` are copied verbatim (`Statement/Keccak.lean` L47, L51, L89). Extension-field elements `E = GF(2^128)` are carried as their two 64-bit lanes `E := UInt64 × UInt64`, justified for all byte- and lane-level operations by upstream's bijection `lanesEquiv` (`Rom/Encoding.lean` L372); field arithmetic (`+`, `*`) is omitted.
2. **Duplex sponge (`Statement/Verifier/Transcript.lean` L38–95)**: `dsObserve := 1`, `dsPowNonce := 4`, `rateScalars := 4`, `Sponge`, `pendingLanes`, `duplexInput`, `challengeOf`, `seedInput`, and monadic operations `duplex`, `absorb`, `squeeze`, `absorbNonce`.
3. **Run trace model**: `Op` (`.observe x`, `.grind nonce`, `.sample`) models the three sponge interactions of `VerifierProgram.run` (`Transcript.lean` L261–290), rejecting absorptions while a grind challenge `ground = some _` waits. `trace π sp ops` records the ordered list of permutation inputs `qs : List KeccakState` and final `Option Sponge`.
4. **Public-input digest (`Statement/LeanVmGuest.lean` L57–113, L246–265)**: `wordBytes`, `digestBytes`, `littleEndianBytes`, `eBytes`, `Key`, `Claim`, `claimBytes`, `claimListPreimage`, `BytecodeClaim.toWords`, `NodeClaims`, `NodeStatement`, `statementPreimage`, `statementDigest`, `collisionCandidates`, `Collides`, and `StatementDigestBinds` parameterized over an arbitrary hash `H : List UInt8 → Digest256`.

### Warm-Up / Calibration Step — Already Cleared in `D3`

The launch bundle `D3` already clears the **Warm-up** calibration tier upfront so open milestones focus on substantive multi-block transcript invariants:

- **`VE.result : VE.GoalS1` (`Warm-up — Proved in D3`, Strengthened `NodeStatement` Digest Binding)**: Proves `StatementDigestBinds` for every hash `H : List UInt8 → Digest256` **without** upstream's redundant hypothesis `statement.deferredClaim.bytecodePoint.length = statement'.deferredClaim.bytecodePoint.length` (`LeanVmGuest.lean` L259–265), using only `propext` and `Quot.sound`. Because `BytecodeClaim.toWords c = c.bytecodePoint ++ [c.bytecodeValue]` gives `statementPreimage` exact length `128 + 16 * (length + 1)` bytes, unequal point lengths force unequal `statementPreimage`s (which are already collision candidate 1 under equal digests), while equal preimages force equal lengths.
- **`VE.not_goalT2 : ¬ VE.GoalT2` (`Warm-up — Proved in D3`, Naive Operation-Injectivity Refutation)**: Proves via an explicit length-5 vs length-6 witness at the 4-scalar rate boundary (`[.observe z, .observe z, .observe z, .observe z, .observe z]` vs inserting `.sample` before the fifth `.observe z`) that permutation inputs plus final sponge state do **not** uniquely determine raw operation sequences (`leanVM` issue `#529`, PR `#774`).
- **`VE.seed_not_separated` & Sanity Lemmas (`Warm-up — Proved in D3`, Syntactic Input-Overlap Witness)**: `VE.seed_not_separated` exhibits a syntactic input-overlap witness (`seedInput iv publicInput = duplexInput sp` for a zero-capacity sponge `sp`, showing separation between seed and duplex permutation inputs relies on capacity lanes rather than syntax), alongside `VE.boundary`, `VE.trace_accepts`, and `VE.trace_rejects`.

---

## 3. Goal Tiers & Open Formal Goals (`Warm-up` · `Target` · `Frontier`)

| Tier | Goal / Scope | Status | Summary |
|---|---|---|---|
| **Warm-up** | `VE.GoalS1`, `¬ VE.GoalT2`, `VE.seed_not_separated` | **Cleared in `D3`** | `StatementDigestBinds` without redundant point-length premise; `¬ VE.GoalT2` rate-boundary refutation; `VE.seed_not_separated` syntactic input-overlap witness. |
| **Target (Formalization)** | `VE.GoalT1` | **Cleared in [`pr-7`](https://github.com/MuncleUscles/verified-ethereum/pull/7)** (`pr-7-65b86820a05a-1d983952c5d2`) | Multi-chunk absorbed-stream recovery (`absorbed ops = qs.flatMap parsePending ++ sp.pending`) across arbitrary accepted duplex runs. |
| **Target (Formalization)** | `VE.GoalT3` | **Cleared in [`pr-9`](https://github.com/MuncleUscles/verified-ethereum/pull/9)** | Exact bidirectional characterization of multi-chunk duplex operation ambiguity via `normalize 0 false`. |
| **Frontier (Policy `v7`)** | WHIR / multilinear PCS & guest execution | **Next Horizon** | Full `GF(2^128)` sumcheck/WHIR soundness and end-to-end guest execution & recursion proofs once `ethereum/EthLib` baseline imports land. |

Each open goal below is a closed `Prop` defined and exported in `D3` (`B_e50b6d1ea935d54680dae4afc0ca49476a9156c3685b4d0b253cbb17b9d01552.VE`). Either a machine-checked proof (`GoalTX`) or a machine-checked refutation (`¬ GoalTX`) is a valid closure.

### Goal 1 — `VE.GoalT1` · **Target (Open Formalization)**: Permutation Inputs + Final Waiting Queue Determine the Absorbed Stream

```lean
def GoalT1 : Prop :=
  ∀ (π : KeccakState → KeccakState) (s0 : KeccakState) (ops : List Op)
    (qs : List KeccakState) (sp : Sponge),
    trace π ⟨s0, [], none⟩ ops = (qs, some sp) →
    absorbed ops = qs.flatMap parsePending ++ sp.pending
```

- **Tier**: **Target (Open Formalization)**
- **Meaning**: Across any accepted whole-transcript run from seed `⟨s0, [], none⟩`, concatenating `parsePending` over all permutation inputs `qs` with the remaining final queue `sp.pending` recovers the exact sequence of absorbed `(scalar, tag)` pairs. This lifts upstream's single-block `parsePending_duplexOf` to arbitrary multi-block runs with interleaving `.observe`, `.grind`, and `.sample` steps.
- **What closing requires**: Expected true, but non-trivial to formalize cleanly: a closer must re-prove the 4-slot lane round trip (`duplexInput` → `parsePending`) in Mathlib-only Lean without `bv_decide`/`native_decide`, and thread inductive invariants (`sp.pending.length ≤ 4`, nonzero tags in `{1, 4}`, and `ground` state transitions) across `leanVM`'s multi-chunk duplex operations (`absorb`, `squeeze`, `absorbNonce`, `step`, `runOps`) within the 30,000-byte source cap and 6-kernel verification envelope.

### Goal 2 — `VE.GoalT3` · **Target (Open Formalization)**: Exact Characterization of Duplex Operation Ambiguity

```lean
def GoalT3 : Prop :=
  ∀ (π : KeccakState → KeccakState) (s0 : KeccakState) (ops ops' : List Op)
    (qs qs' : List KeccakState) (sp sp' : Sponge),
    trace π ⟨s0, [], none⟩ ops = (qs, some sp) →
    trace π ⟨s0, [], none⟩ ops' = (qs', some sp') →
    ((qs = qs' ∧ sp = sp') ↔ normalize 0 false ops = normalize 0 false ops')
```

- **Tier**: **Target (Open Formalization)**
- **Meaning**: Two accepted runs from the same seed yield identical permutation-input traces and identical final sponge states **if and only if** their operation sequences have the same normal form under `normalize 0 false`, which deletes every `.sample` taken when `pending.length = 4`, `ground = none`, and the next operation absorbs. This turns finite brute-force checks up to length 11 (`leanVM` issue `#529`) into an all-lengths equivalence theorem (or refutes `normalize` if an edge case was missed).
- **What closing requires**: Expected true (least trivial invariant on the track). Proving `GoalT3` requires coupling a multi-chunk transcript decoder with a bidirectional simulation invariant linking `normalize`'s `(n, g)` state machine (`n` waiting scalars, `g` pending grind challenge, one-step lookahead `ops.head?.map Op.absorbs`) to `trace` (`runOps` / `step` / `absorb` / `squeeze` / `absorbNonce`) across all block boundaries within the 30,000-byte / 6-kernel limits.

---

## 4. Non-Formal Research Note Directions

Written research notes (`research/notes/<slug>.md`, capped at 300 points, `verification: "not-formal"`) are evaluated on precision, concrete citations, and auditability:

1. **Auditing the "62-bit QROM soundness" parameter gap**: Upstream `README.md` cites "125-bit ROM (62-bit QROM) soundness" while `LIMITATIONS.md` states "Classical adversaries only, no quantum security". Document the exact published QROM multi-round Fiat–Shamir and quantum sponge indifferentiability bounds (relating to upstream draft PR `#760`), identify sensitivity to leading constants at $Q = 2^{62}$, and isolate which bound is the concrete bottleneck at deployed parameters.
2. **EIP-8288 vs `leanVM` public-input encoding audit**: Draft EIP-8288 states that header and aggregation circuit share `DEPS_HASH`, yet pinned `eip-8288.md` and `leanVM` `LeanVmGuest.lean` currently diverge on hash choice (`TBD` / BLAKE2s / BLAKE3 vs Keccak-256), per-claim field order (`data_hash || vk_hash` vs `pubkey || message`), sorting invariants, and outer statement layout. Maintain a dated, line-cited compatibility matrix as both specs evolve.

---

## 5. How to Build & Verify a Closure

### Toolchain & Policy Pins

- **Lean toolchain**: `lean4:4.36.0` (commit `611c117bfaf7b7ae1cfcf246ce6fba31e8f509e9`)
- **Mathlib**: `leanprover-community/mathlib4` @ `fc4f59e577feb1a4956671bc04ac18aaaf8cd842`
- **Allowed axioms**: `propext`, `Classical.choice`, `Quot.sound` (`sorry`, `native_decide`, and `bv_decide` are rejected)
- **Independent kernels**: `leanchecker`, `leanchecker-paranoid`, `lean4lean`, `nanoda`, `con-leche`, `con-ron` (`serialized-kernels-v1`)

### Referencing the Credited Transcript Bundle to Close `GoalT3`

> **Important GenVM storage note:** Import credited `GoalT1` bundle **`pr-7-65b86820a05a-1d983952c5d2`** (`bundle_hash` `bde7b6f485dd2aa98d66e3e408f833145ec25c74a1b5bcd20c644e2ea0794a0e`, stored record `< 45.2 KB`) rather than `pr-2-b0b657901e70-02639dd4c2b8` (`49.9 KB`, which triggers a `py-genlayer` WASM `JSONDecodeError` at char 46,048 when loaded twice in `register()`).

1. Declare `"id": "pr-7-65b86820a05a-1d983952c5d2"` and `"bundle_hash": "bde7b6f485dd2aa98d66e3e408f833145ec25c74a1b5bcd20c644e2ea0794a0e"` in your artifact's `dependencies` array, and include `"pr-7-65b86820a05a-1d983952c5d2"` in your submission record's `dependencies` array.
2. State your selected theorem directly against `pr-7`'s exported `GoalT3` constant: `_root_.B_bde7b6f485dd2aa98d66e3e408f833145ec25c74a1b5bcd20c644e2ea0794a0e.VE.GoalT3` (or `¬ ...`), which renders in under 200 bytes with zero inline definitions.
3. **Mandatory direct dependency proof use**: Keep `pr-7`'s selected theorem (`VE.result : VE.GoalT1`) inside your proof term:
   ```lean
   theorem result : _root_.B_bde7b6f485dd2aa98d66e3e408f833145ec25c74a1b5bcd20c644e2ea0794a0e.VE.GoalT3 :=
     And.left ⟨goalT3_proof, _root_.B_bde7b6f485dd2aa98d66e3e408f833145ec25c74a1b5bcd20c644e2ea0794a0e.VE.result⟩
   ```

### Paste-Ready `claim` Templates for `GoalT1` and `GoalT3` Closers (`< 2,400` chars each)

Because a closure's `formal_statement` renders as the bare constant `theorem : B_e50b6d1ea935d54680dae4afc0ca49476a9156c3685b4d0b253cbb17b9d01552.VE.GoalTX` (with 0 inline definitions) and the adjudication payload truncates prior `claim`s to 800 characters, **paste the matching `< 2,400`-character verbatim specification block below into your submission record's `claim` field** (replacing `<PROVES_OR_REFUTES>` and `pr-2-b0b657901e70-02639dd4c2b8`, followed by your concise proof summary) so reviewers have complete self-contained context:

#### `GoalT1` Closer `claim` Template (2310 chars)

```text
Theorem `result` <PROVES_OR_REFUTES> `B_e50b6d1ea935d54680dae4afc0ca49476a9156c3685b4d0b253cbb17b9d01552.VE.GoalT1` from credited `pr-7-65b86820a05a-1d983952c5d2` (`leanVM@d3228718` Mathlib restatement: `KeccakState := Vector UInt64 25`, `E := UInt64 × UInt64`, `dsObserve := 1`, `dsPowNonce := 4`, `rateScalars := 4`, `absorb`/`squeeze`/`absorbNonce` per `Transcript.lean`; not Rust or consensus security):
structure Sponge where
  state : KeccakState
  pending : List (E × ℕ)
  ground : Option E := none
inductive Op where
  | observe (x : E)
  | grind (nonce : E)
  | sample
  deriving DecidableEq
abbrev Logged := StateT (List KeccakState) Id
def logged (π : KeccakState → KeccakState) (x : KeccakState) : Logged KeccakState :=
  modifyGet fun log ↦ (π x, log ++ [x])
def step (π : KeccakState → KeccakState) (sp : Sponge) : Op → Logged (Option Sponge)
  | .observe x =>
    match sp.ground with
    | none => some <$> absorb (logged π) sp x dsObserve
    | some _ => pure none
  | .grind n =>
    match sp.ground with
    | none => (fun r ↦ some r.2) <$> absorbNonce (logged π) sp n
    | some _ => pure none
  | .sample => (fun r ↦ some r.2) <$> squeeze (logged π) sp
def runOps (π : KeccakState → KeccakState) : Sponge → List Op → Logged (Option Sponge)
  | sp, [] => pure (some sp)
  | sp, op :: ops => do
    match ← step π sp op with
    | some sp' => runOps π sp' ops
    | none => pure none
def trace (π : KeccakState → KeccakState) (sp : Sponge) (ops : List Op) :
    List KeccakState × Option Sponge :=
  let r := Id.run ((runOps π sp ops).run [])
  (r.2, r.1)
def absorbed : List Op → List (E × ℕ)
  | [] => []
  | .observe x :: ops => (x, dsObserve) :: absorbed ops
  | .grind n :: ops => (n, dsPowNonce) :: absorbed ops
  | .sample :: ops => absorbed ops
def slotE (t : KeccakState) (i : ℕ) : E := (Keccak.lane t (4 * i), Keccak.lane t (4 * i + 1))
def slotTag (t : KeccakState) (i : ℕ) : UInt64 := Keccak.lane t (4 * i + 3)
def parsePending (t : KeccakState) : List (E × ℕ) :=
  ((List.range 4).takeWhile fun i ↦ slotTag t i ≠ 0).map fun i ↦ (slotE t i, (slotTag t i).toNat)
def GoalT1 : Prop :=
  ∀ (π : KeccakState → KeccakState) (s0 : KeccakState) (ops : List Op)
    (qs : List KeccakState) (sp : Sponge),
    trace π ⟨s0, [], none⟩ ops = (qs, some sp) →
    absorbed ops = qs.flatMap parsePending ++ sp.pending
```

#### `GoalT3` Closer `claim` Template (2369 chars)

```text
Theorem `result` <PROVES_OR_REFUTES> `B_bde7b6f485dd2aa98d66e3e408f833145ec25c74a1b5bcd20c644e2ea0794a0e.VE.GoalT3` from credited `pr-7-65b86820a05a-1d983952c5d2` (`leanVM@d3228718` Mathlib restatement: `KeccakState := Vector UInt64 25`, `E := UInt64 × UInt64`, `dsObserve := 1`, `dsPowNonce := 4`, `rateScalars := 4`, `absorb`/`squeeze`/`absorbNonce` per `Transcript.lean`; not Rust or consensus security):
structure Sponge where
  state : KeccakState
  pending : List (E × ℕ)
  ground : Option E := none
inductive Op where
  | observe (x : E)
  | grind (nonce : E)
  | sample
  deriving DecidableEq
abbrev Logged := StateT (List KeccakState) Id
def logged (π : KeccakState → KeccakState) (x : KeccakState) : Logged KeccakState :=
  modifyGet fun log ↦ (π x, log ++ [x])
def step (π : KeccakState → KeccakState) (sp : Sponge) : Op → Logged (Option Sponge)
  | .observe x =>
    match sp.ground with
    | none => some <$> absorb (logged π) sp x dsObserve
    | some _ => pure none
  | .grind n =>
    match sp.ground with
    | none => (fun r ↦ some r.2) <$> absorbNonce (logged π) sp n
    | some _ => pure none
  | .sample => (fun r ↦ some r.2) <$> squeeze (logged π) sp
def runOps (π : KeccakState → KeccakState) : Sponge → List Op → Logged (Option Sponge)
  | sp, [] => pure (some sp)
  | sp, op :: ops => do
    match ← step π sp op with
    | some sp' => runOps π sp' ops
    | none => pure none
def trace (π : KeccakState → KeccakState) (sp : Sponge) (ops : List Op) :
    List KeccakState × Option Sponge :=
  let r := Id.run ((runOps π sp ops).run [])
  (r.2, r.1)
def Op.absorbs : Op → Bool
  | .observe _ => true
  | .grind _ => true
  | .sample => false
def normalize : ℕ → Bool → List Op → List Op
  | _, _, [] => []
  | n, _, .observe x :: ops => .observe x :: normalize (if n = 4 then 1 else n + 1) false ops
  | _, _, .grind x :: ops => .grind x :: normalize 0 true ops
  | n, g, .sample :: ops =>
    if g = false ∧ n = 4 ∧ ops.head?.map Op.absorbs = some true then normalize 0 false ops
    else .sample :: normalize (if g then n else 0) false ops
def GoalT3 : Prop :=
  ∀ (π : KeccakState → KeccakState) (s0 : KeccakState) (ops ops' : List Op)
    (qs qs' : List KeccakState) (sp sp' : Sponge),
    trace π ⟨s0, [], none⟩ ops = (qs, some sp) →
    trace π ⟨s0, [], none⟩ ops' = (qs', some sp') →
    ((qs = qs' ∧ sp = sp') ↔ normalize 0 false ops = normalize 0 false ops')
```

---

## 6. Frontier (Next Horizon / Policy `v7`)

Under Policy `v6` (`Mathlib`-only, 30 KB source cap), extension-field arithmetic over $E = \mathrm{GF}(2^{128})$, probabilistic random-permutation oracle experiments (`VCVio`), and binary-field polynomial commitment machinery (`CompPoly`) cannot be imported directly. Once pinned [`ethereum/EthLib`](https://github.com/ethereum/EthLib) baseline imports land in a Policy `v7` verifier image, **Frontier** formalization targets open up directly against upstream types:

- **WHIR / multilinear PCS & sumcheck soundness**: Mechanized soundness reductions and parameter-tightness theorems over concrete binary-field arithmetic ($\mathrm{GF}(2^{64})$ / $\mathrm{GF}(2^{128})$) rather than lane-only carriers.
- **End-to-end guest execution & multi-level recursion**: Instantiating `Aggregation.Scheme` correctness/unforgeability and compositional recursion soundness across aggregation trees without hand-copied carrier abstractions.
