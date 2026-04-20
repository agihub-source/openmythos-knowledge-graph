# Graph Report - .  (2026-04-20)

## Corpus Check
- 12 files · ~0 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 328 nodes · 778 edges · 22 communities detected
- Extraction: 40% EXTRACTED · 60% INFERRED · 0% AMBIGUOUS · INFERRED: 464 edges (avg confidence: 0.5)
- Token cost: 0 input · 0 output

## God Nodes (most connected - your core abstractions)
1. `TransformerBlock` - 44 edges
2. `RecurrentBlock` - 43 edges
3. `MythosConfig` - 38 edges
4. `RMSNorm` - 37 edges
5. `Expert` - 35 edges
6. `LTIInjection` - 35 edges
7. `GQAttention` - 34 edges
8. `MLAttention` - 34 edges
9. `MoEFFN` - 34 edges
10. `LoRAAdapter` - 34 edges

## Surprising Connections (you probably didn't know these)
- `TestRMSNorm` --uses--> `MythosConfig`  [INFERRED]
  test_main.py → open_mythos/main.py
- `TestRMSNorm` --uses--> `OpenMythos`  [INFERRED]
  test_main.py → open_mythos/main.py
- `TestRMSNorm` --uses--> `RecurrentBlock`  [INFERRED]
  test_main.py → open_mythos/main.py
- `TestRMSNorm` --uses--> `TransformerBlock`  [INFERRED]
  test_main.py → open_mythos/main.py
- `TestRoPE` --uses--> `ACTHalting`  [INFERRED]
  test_main.py → open_mythos/main.py

## Communities

### Community 0 - "Community 0"
Cohesion: 0.04
Nodes (49): apply_rotary_emb(), DeepSeekExpert, DeepSeekGate, DeepSeekMoE, MoDAAttention, MoDABlock, MoDAConfig, MoDAModel (+41 more)

### Community 1 - "Community 1"
Cohesion: 0.09
Nodes (38): ACTHalting, Expert, GQAttention, LoRAAdapter, LTIInjection, MLAttention, MoEFFN, Grouped Query Attention (Ainslie et al., 2023).      Uses fewer KV heads than Q (+30 more)

### Community 2 - "Community 2"
Cohesion: 0.1
Nodes (26): FineWebEduDataset, get_lr(), _list_ckpts(), load_checkpoint(), main(), Linear warmup → half-cosine decay to `min_lr`.      Standard language-model pret, Return checkpoint paths in `ckpt_dir` sorted oldest → newest.      Relies on the, Gather full model + optimizer state, write atomically, prune old files.      Und (+18 more)

### Community 3 - "Community 3"
Cohesion: 0.11
Nodes (7): gqa_cfg(), mla_cfg(), TestAttnTypeSwap, TestGQAttention, TestMoEFFN, TestRecurrentBlock, TestTransformerBlock

### Community 4 - "Community 4"
Cohesion: 0.11
Nodes (17): MythosConfig, Hyperparameter configuration for OpenMythos.      Core:         vocab_size, TestOpenMythosMLА, mythos_100b(), mythos_10b(), mythos_1b(), mythos_1t(), mythos_3b() (+9 more)

### Community 5 - "Community 5"
Cohesion: 0.1
Nodes (15): apply_rope(), _causal_mask(), generate(), loop_index_embedding(), OpenMythos, precompute_rope_freqs(), Precompute complex-valued RoPE rotation matrices for positions 0..max_len-1., Apply rotary positional embeddings to query or key tensors.      Interprets each (+7 more)

### Community 6 - "Community 6"
Cohesion: 0.11
Nodes (9): Args:             cfg -- MythosConfig; uses dim, n_heads, n_kv_heads, Args:             cfg -- MythosConfig; uses dim, n_heads, kv_lora_rank, q_lora_r, Args:             dim        -- input and output feature dimension             e, Args:             cfg -- MythosConfig; uses n_experts, n_shared_experts, n_exper, Args:             dim       -- model hidden dimension (input and output size), Args:             dim -- hidden state dimension; one scalar per channel for A an, Args:             dim -- hidden state dimension; input to the halting scalar pre, Args:             cfg -- MythosConfig specifying all architecture hyperparameter (+1 more)

### Community 7 - "Community 7"
Cohesion: 0.18
Nodes (0): 

### Community 8 - "Community 8"
Cohesion: 0.2
Nodes (1): TestOpenMythosGQA

### Community 9 - "Community 9"
Cohesion: 0.21
Nodes (2): Args:             x -- input of shape (..., dim)         Returns:             Te, TestLTIInjection

### Community 10 - "Community 10"
Cohesion: 0.33
Nodes (1): TestMLAttention

### Community 11 - "Community 11"
Cohesion: 0.4
Nodes (1): Standalone RoPE debug test — logs tensor outputs and intermediate calculations s

### Community 12 - "Community 12"
Cohesion: 0.4
Nodes (1): TestRoPE

### Community 13 - "Community 13"
Cohesion: 0.5
Nodes (2): Compute the discretized diagonal state matrix A_discrete.          Returns:, Compute h_{t+1} = A·h_t + B·e + transformer_out.          Args:             h

### Community 14 - "Community 14"
Cohesion: 1.0
Nodes (1): Args:             x -- input of shape (B, T, dim)         Returns:             T

### Community 15 - "Community 15"
Cohesion: 1.0
Nodes (1): Args:             x -- input tensor of shape (..., dim)         Returns:

### Community 16 - "Community 16"
Cohesion: 1.0
Nodes (0): 

### Community 17 - "Community 17"
Cohesion: 1.0
Nodes (0): 

### Community 18 - "Community 18"
Cohesion: 1.0
Nodes (0): 

### Community 19 - "Community 19"
Cohesion: 1.0
Nodes (1): Return the size of the tokenizer vocabulary.          Returns:             int:

### Community 20 - "Community 20"
Cohesion: 1.0
Nodes (1): Build an additive causal mask: 0 on and below the diagonal, -inf above.

### Community 21 - "Community 21"
Cohesion: 1.0
Nodes (1): Autoregressive token generation with KV caching.          On step 0 the full pro

## Knowledge Gaps
- **84 isolated node(s):** `Standalone RoPE debug test — logs tensor outputs and intermediate calculations s`, `HuggingFace tokenizer wrapper for OpenMythos.      Args:         model_id (str):`, `Initialize the MythosTokenizer.          Args:             model_id (str): Huggi`, `Return the size of the tokenizer vocabulary.          Returns:             int:`, `Encode input text into a list of token IDs.          Args:             text (str` (+79 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **Thin community `Community 14`** (2 nodes): `.forward()`, `Args:             x -- input of shape (B, T, dim)         Returns:             T`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Community 15`** (2 nodes): `Args:             x -- input tensor of shape (..., dim)         Returns:`, `.forward()`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Community 16`** (1 nodes): `example.py`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Community 17`** (1 nodes): `variants_example.py`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Community 18`** (1 nodes): `__init__.py`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Community 19`** (1 nodes): `Return the size of the tokenizer vocabulary.          Returns:             int:`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Community 20`** (1 nodes): `Build an additive causal mask: 0 on and below the diagonal, -inf above.`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Community 21`** (1 nodes): `Autoregressive token generation with KV caching.          On step 0 the full pro`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `TransformerBlock` connect `Community 2` to `Community 1`, `Community 3`, `Community 4`, `Community 5`, `Community 6`, `Community 8`, `Community 9`, `Community 10`, `Community 12`?**
  _High betweenness centrality (0.077) - this node is a cross-community bridge._
- **Why does `RecurrentBlock` connect `Community 2` to `Community 1`, `Community 3`, `Community 4`, `Community 5`, `Community 6`, `Community 8`, `Community 9`, `Community 10`, `Community 12`?**
  _High betweenness centrality (0.076) - this node is a cross-community bridge._
- **Why does `MythosConfig` connect `Community 4` to `Community 1`, `Community 3`, `Community 5`, `Community 8`, `Community 9`, `Community 10`, `Community 12`?**
  _High betweenness centrality (0.074) - this node is a cross-community bridge._
- **Are the 40 inferred relationships involving `TransformerBlock` (e.g. with `.__init__()` and `.__init__()`) actually correct?**
  _`TransformerBlock` has 40 INFERRED edges - model-reasoned connections that need verification._
- **Are the 39 inferred relationships involving `RecurrentBlock` (e.g. with `.__init__()` and `TestRMSNorm`) actually correct?**
  _`RecurrentBlock` has 39 INFERRED edges - model-reasoned connections that need verification._
- **Are the 36 inferred relationships involving `MythosConfig` (e.g. with `TestRMSNorm` and `TestRoPE`) actually correct?**
  _`MythosConfig` has 36 INFERRED edges - model-reasoned connections that need verification._
- **Are the 33 inferred relationships involving `RMSNorm` (e.g. with `.__init__()` and `.__init__()`) actually correct?**
  _`RMSNorm` has 33 INFERRED edges - model-reasoned connections that need verification._