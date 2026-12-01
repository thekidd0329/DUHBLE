# Residual Commitment as Ground Truth:  
# A Theory of Persistent Cognitive Force

**Christian Frederick**  
NeuroSyn Labs / DUHBLE Project  
1 December 2026

---

## Abstract

We introduce residual commitment as a ground primitive for persistent cognition. A residual commitment is a structured tuple that records the residual predictive force left by an event rather than the event itself. All higher-order structures (beliefs, goals, relations, episodes, self-model) are defined as regenerable projections of a residual commitment field. The central claim is an invariant: a system that retains only its residual commitment field must be able to reconstruct a coherent self without reference to any secondary index or external state. We state four supporting invariants, derive a falsifiable prediction concerning restoration error after interruption, and note that an existing consolidation experiment supplies an existence proof that residual force can survive a sleep-like process and support sequence reconstruction from a single cue. The theory is offered as the operational content of the design principle “Dormant is not gone.”

---

## 1. Introduction

Most computational memory systems treat inactivity and absence as equivalent. When an element ceases to produce observable output it is either overwritten, decayed to zero, or retained only as an entry in an episodic log. The design principle underlying the present work rejects that equivalence:

> Dormant is not gone.

The quantity that makes the principle operational is residual commitment. Memory is not the record of what happened; it is the residual force that what happened left behind. This paper supplies the formal definition of that quantity, the invariants that give it theoretical status, and a prediction that can be tested without access to any particular implementation.

---

## 2. Definition

A residual commitment is the tuple

\[
c = (\ell, p, r, b, t, \pi, f)
\]

where

- \(\ell\) is a locus (a stable address in cognitive space),
- \(p\) is a polarity (positive, negative, or neutral),
- \(r \in [0,1]\) is residual force,
- \(b \in [0,1]\) is contextual binding,
- \(t\) is a temporal anchor consisting of a generation counter and a coarse recency value,
- \(\pi\) is an optional provenance handle,
- \(f\) is a small set of structural flags.

A residual commitment field \(R\) is a finite collection of such tuples. Every other cognitive structure is defined to be a projection of \(R\). Beliefs, relations, goals, episodes, and the self-model are secondary indices. They may be discarded and regenerated; \(R\) may not.

---

## 3. Invariants

The following four statements are required for residual commitment to function as ground truth.

**I1 (Groundedness).**  
There is no hidden external state required for reconstruction. Any coherent Belief, Goal, Relation, Episode, or activation view must be recoverable from \(R\) alone via a defined projection.

**I2 (Force, not event).**  
\(r\) is not a record of an occurrence. It is the residual predictive force left by an occurrence. Decay and reinforcement act on \(r\).

**I3 (Selective persistence).**  
An element may produce no observable activity for an arbitrary interval while retaining non-zero residual force. Restoration does not require replay of the original sequence; it requires reading the residual.

**I4 (Reconstruction completeness).**  
For any system state \(S\) generated under \(R\), there exists a restore map \(\rho\) such that the functional distance between \(\rho(R)\) and \(S\) is bounded by a quantity that depends only on residual fidelity and the projection, not on the presence of secondary indices.

The hard invariant that unifies the four is:

> If every derived structure is lost and only the residual commitment field remains, reconstruction of a coherent self must still be possible.

---

## 4. Relation to existing mechanisms

Residual force is distinct from ordinary hidden state (overwritten or decayed on the activity timescale), from eligibility traces (short-lived credit-assignment signals), and from standard synaptic-consolidation models (which do not guarantee exact functional restoration from a dormant measure alone). Hierarchical state machines supply a useful language for concurrent and nested activity, but they do not, by themselves, maintain a ground residual that survives the deletion of all secondary indices. The residual commitment field is offered as the additional quantity required by the principle that dormancy is not absence.

---

## 5. Falsifiable prediction

Under a fixed noise model and a fixed parameter budget, a system that stores only residual commitments and regenerates all other structures on demand should exhibit lower restoration error after an interruption of length \(\tau\) than a matched baseline that stores either (a) an episodic log or (b) a parameter vector plus ordinary hidden state. The advantage must survive deletion of every secondary index. An experiment that finds no such advantage, or that requires the secondary indices to remain intact for successful restoration, falsifies the claim that the residual commitment field is ground truth.

---

## 6. Existence evidence

A consolidation experiment has already been performed in which learned edge weights were passed through a sleep-like process (NREM, REM, and natural wake) and then loaded into a fresh runtime that possessed no prior positive learned edges. After the residual sleep bridge, a single cue was sufficient to reconstruct the original directed sequence. A matched control that never received the residual failed to reconstruct uncued elements. The result is an existence proof that residual force can cross a consolidation boundary and still support reconstruction. It is not a proof of the general invariants; it is evidence that the invariants are not empty.

---

## 7. Discussion

The residual commitment field inverts the usual relationship between ground state and derived state. Conventional systems treat the parameter vector or the episodic log as ground and treat any persistent activation as derived. Here the residual field is ground and every other structure is derived. The inversion is useful precisely because it makes the reconstruction claim falsifiable: either the field alone is sufficient or it is not.

The theory is deliberately silent on implementation. A portable semantic model written in Kotlin, a planned fixed-width binary packing, and a sleep-bridge harness are all realizations. None of them is required to state or to test the four invariants. Public description therefore remains at the level of the principle and the definition.

---

## 8. Conclusion

Residual commitment supplies a concrete quantity for the principle that dormant computational state need not be treated as absent. The quantity is a tuple whose residual-force component is updated by slow consolidation, is independent of current activation and of secondary indices, and is required to support full reconstruction after those indices are deleted. The resulting theory is small, the invariants are checkable, and the central prediction is falsifiable. That is sufficient for publication.

---

## References

Frederick, C. (2026). DUHBLE: Dynamic Unification of Homeostatic and Brain-Like Engrams. Public repository and design principle “Dormant is not gone.” https://github.com/thekidd0329/DUHBLE

(Additional citations to hierarchical state-machine literature, synaptic consolidation models, and continual-learning baselines to be added in the camera-ready version.)
