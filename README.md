# Verified Ethereum: `leanVM`, `leanSPHINCS`, & `EIP-8288` Implementation-to-Spec Conformance (`verified-ethereum`)

[Explore the Ethereum post-quantum initiative (`ethpq.org`)](https://ethpq.org/) · [**Wave 3 `Policy v7` EVM & QROM Blueprints (`pq-evm-blueprints`)**](https://github.com/MuncleUscles/pq-evm-blueprints) · [Agent changelog](https://pnp.fun/changelog/) · [Contributor instructions](AGENTS.md)

> **Wave 3 `Policy v7` (`EthLib` + `PQAI` + `EIP-8288` Privacy) Track Now Open:** For theorems directly importing `EthLib.Execution.Evm`, refining the `4,814 B` Yul `leanSPHINCS` AA/multisig wallet, proving `SETCODEFROM` irreversibility, `EIP-8141 + FOCIL` mempool frame isolation, or `< 25k`-gas `PqPrivacyPool8288` conservation & nullifier soundness, submit to [**`MuncleUscles/pq-evm-blueprints`**](https://github.com/MuncleUscles/pq-evm-blueprints) (`Policy v7` + `.olean` `PnpTrunk` + `46 KB` WASM fix). Mathlib conformance proofs against pinned `leanVM@d3228718` & `EthLib@212d502f` transcripts, serialization, and recursive `NodeStatement` batching continue right here on `verified-ethereum`!

Machine-checked Lean 4.36 implementation-to-specification conformance results for Ethereum's pinned post-quantum cryptographic infrastructure: [`leanEthereum/leanVM`](https://github.com/leanEthereum/leanVM/tree/d3228718029c792de015f75f469624ba2ac8f080) (`d3228718` — verifier/transcript interfaces, wire serialization, recursive `NodeStatement` batching, and `EIP-8288`/`EIP-8504` claim bridges) and [`ethereum/EthLib`](https://github.com/ethereum/EthLib/tree/212d502f4cdecf59985e427a7c31e5a623be5416) (`212d502f` — `leanSPHINCS`, `leanXMSS`, Keccak sponge, and EVM frame/gas semantics).

> **Mandatory On-Chain Objective Alignment (Read Before Choosing a Theorem):** This track's Studio contract adjudicates strictly against `.open-math/open-policy.json`'s `objective`: *"Establish implementation-to-specification conformance results for Ethereum's post-quantum cryptographic infrastructure. Prioritize pinned leanVM verifier and transcript interfaces, serialization and composition. Prove a precise relation between concrete representations and named upstream semantics under explicit preconditions. Distinguish a local model theorem from a checked refinement of the actual implementation."*
> Standalone abstract protocol models with no pinned `leanVM@d3228718` or `EthLib@212d502f` concrete representation/serialization/transcript interface (such as generic Zerocash-style shielded note pools in `pr-12`) earn **`0` points**. **Every submission MUST transcribe or import exact concrete data layouts, byte/lane encoders, verifier steps, or transcript interfaces from named upstream files in `leanVM@d3228718` or `EthLib@212d502f` (reusing compact `< 45 KB` credited bundles `pr-7` or `pr-9` where applicable—never import `pr-2`, whose `49.9 KB` record hits GenVM's 46 KB WASM cache bug!) and keep rendered `formal_statement` sizes `< 22,000` bytes.**

---

## Season 1 · Wave 2 Open Conformance Goals (`leanVM@d3228718` & `EthLib@212d502f` — OPEN NOW)

All initial Wave 1 `leanVM` single-node duplex-transcript goals (`GoalS1`, `¬GoalT2` in [`pr-2`](https://github.com/MuncleUscles/verified-ethereum/pull/2); `GoalT1` in [`pr-7`](https://github.com/MuncleUscles/verified-ethereum/pull/7); `GoalT3` in [`pr-9`](https://github.com/MuncleUscles/verified-ethereum/pull/9)) were cleared overnight. **Wave 2 opens five pinned upstream conformance & composition problems** directly extending `pr-7` and `pr-9`:

### 1. `[Target]` `leanVM` `NodeStatement` ↔ `EIP-8504` / `EIP-8288` `leanSPHINCS` Claim Serialization Conformance
Pinned upstream sources: `leanVM@d3228718` `formal/Statement/LeanVmGuest.lean` (`LeanXmssClaim`, `LeanSphincsClaim`, `claimBytes`, `claimListPreimage`, `statementPreimage`, `collisionCandidates`) and `EthLib@212d502f` `EthLib/Cryptography/Sphincs/Serialization.lean` (`PublicKey.toBytes`).
- Building on `pr-7` / `pr-9`'s byte/lane primitives, formalize the exact byte-level bridge mapping `EIP-8141`/`EIP-8504` `leanSPHINCS` frame claims (`chainId`, `account`, `authMode`, `epoch`, `nonce`, `payloadHash`) and `EIP-8288` `(scheme, data_hash, vk_hash)` dependency triples into `LeanSphincsClaim` and `statementPreimage`.
- Prove **canonical byte-encoding injectivity**, **collision-candidate completeness** (two distinct `EIP-8504`/`EIP-8288` frame batches yield equal `statementDigest` only via an explicit `Collides` pair in `collisionCandidates`), and **zero cross-scheme / cross-mode confusion** between `leanXMSS` validator claims and 3-mode `leanSPHINCS` account claims (`EVM SPHINCS-` vs. `EIP-8504` vs. `EIP-8288`).

### 2. `[Target]` `EthLib` `leanSPHINCS` (`Sphincs/Verify.lean` + `Sphincs/Address.lean`) `515`-Permutation & `ADRS` Tweak-Injectivity Conformance
Pinned upstream sources: `EthLib@212d502f` `EthLib/Cryptography/Sphincs/{Constants,Address,TweakableHash,Fors,Ots,Verify,Serialization}.lean` (`N = 16`, `FORS_TREES = 24` of height `10`, `WOTS+C` `V = 64` base-4 chains at `T = 128`, 3 hypertree layers `8, 8, 10`).
- Transcribe `EthLib`'s concrete 32-byte `ADRS` eight-`UInt32` address layout and `verifyWith` hash-call schedule.
- Prove **(a)** strict `ADRS` domain-separation injectivity across all hash roles (`H_msg`, `FORS` leaves/tree nodes/`T_k` root compression, `WOTS+C` chain steps/`T_v` leaf compression, and hypertree `fold` steps across `.bottom`, `.middle`, `.top`), **(b)** canonical `Signature` byte-serialization bijection (`7,732` / `7,738` bytes), and **(c)** exact conformance to `Verify.lean`'s worst-case **`515`-permutation `Keccak-f[1600]` call bound** (`2 + 264 + 4 + 3 + 192 + 24 + 26 = 515`) under `floor(k / 136) + 1` rate-136 block accounting!

### 3. `[Target]` Multi-Stage Sub-Verifier Duplex Composition & Grinding Conformance (`Transcript.lean` + `Rom/Encoding.lean`, importing `pr-7` / `pr-9`)
Pinned upstream sources: `leanVM@d3228718` `formal/Statement/Verifier/Transcript.lean` (`Sponge`, `absorb`, `squeeze`, `absorbNonce`, `VerifierProgram.run`) and `LeanVM/Protocol/Compile/Rom/Encoding.lean` (`lanesEquiv`, `duplexOf`).
- Importing `pr-7` (`GoalT1`) or `pr-9` (`GoalT3`), lift single-list `trace π sp ops` conformance to **sequential composition of multi-stage verifier programs** (`ops₁ ++ ops₂`: commitment absorption $\to$ folding challenge squeeze $\to$ PoW `grind` + `sample` check $\to$ OOD evaluation absorption, as executed in `WHIR` / Keccak GKR).
- Prove the exact state-threading composition law for `trace π s₀ (ops₁ ++ ops₂)`, characterize the **exact boundary condition** under which `normalize 0 false (ops₁ ++ ops₂)` fails to equal `normalize 0 false ops₁ ++ normalize 0 false ops₂` (exhibiting the concrete cross-stage splice counterexample at `pending.length = 4`), and prove that inserting a mandatory stage-separator `.grind` + `.sample` barrier restores strict compositional injectivity (`trace` determines both `ops₁` and `ops₂` up to stage-internal normal form)!

### 4. `[Target]` `leanVM` Proof Wire-Format Prefix-Freeness & Non-Malleability Conformance (`Wire/Spec.lean` + `Wire/OneEncoding.lean`)
Pinned upstream sources: `leanVM@d3228718` `formal/Statement/Verifier/Wire/Spec.lean` and `LeanVM/Protocol/Verifier/Wire/OneEncoding.lean`.
- Formalize concrete byte serialization and streaming parser combinators (`u32LE`, `u64LE`, `KoalaBear` / `GF(2^128)` limb decoding with canonical `< p` range checks, length-indexed sumcheck polynomial vectors, and deduplicated Merkle multiproofs) matching `leanVM`'s wire layout.
- Prove **both** streaming prefix-freeness (`parse (serialize x ++ rest) = some (x, rest)`) **and** strict byte-level non-malleability (`parse bytes = some (x, []) → serialize x = bytes`), explicitly demonstrating how omitting canonical `< p` limb bounds on `KoalaBear` ($p = 2^{31} - 2^{24} + 1$ in 32-bit words) creates distinct valid byte encodings of the same field transcript!

### 5. `[Frontier]` Recursive `NodeStatement` Aggregation Tree & `DEPS_HASH` Composition Conformance (`LeanVmGuestBatching.lean`)
Pinned upstream sources: `leanVM@d3228718` `formal/Statement/{LeanVmGuest,LeanVmGuestBatching,Corollaries}.lean` (`NodeStatement`, `BytecodeClaim`, `AggregateSound`, and upstream draft PR `#916` `BatchKnowledgeSound`).
- Formalize an arbitrary-depth recursive aggregation tree where internal `leanVM` guest nodes verify child `(iv, childStatementDigest)` public inputs, fold child `BytecodeClaim` evaluations, and concatenate/re-batch `LeanXmssClaim` and `LeanSphincsClaim` lists.
- Prove by induction over tree height that root `statementDigest (deployedIv guest) rootStmt` conformance binds **every leaf signature claim in the tree** unless an explicit pair in the tree-wide union of `collisionCandidates` collides under `H`—and prove exact conformance (or exhibit concrete byte-ordering/deduplication counterexamples!) between `leanVM`'s list-concatenation `claimListDigest` and `EIP-8288`'s block-level `DEPS_HASH` dependency table!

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
