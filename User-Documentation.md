# Loopino – User Documentation

## 1. Overview

**Loopino** is a sample-based, polyphonic audio instrument designed for precise pitch handling, flexible looping, and low-latency playback. It is aimed at users who want technical control over samples while maintaining a musical, keyboard-oriented workflow.

Loopino focuses on:
- Accurate pitch detection and root-note handling
- Deterministic sample lengths across keys
- Efficient polyphonic playback
- A minimal but structured user interface

This document describes Loopino from a *user* perspective, with enough technical detail to understand what is happening under the hood.

---

## 2. Core Concepts

### 2.1 Samples and Keys

A **sample** in Loopino is a mono or multi-channel audio buffer that is mapped across musical keys.

Each sample has:
- A **root note** (fundamental pitch)
- A **root frequency** (in Hz)
- A defined **sample length**

When a key is played:
- The engine calculates the pitch offset relative to the root note
- The sample is pitch-shifted accordingly
- Playback speed and phase remain consistent across voices

---

### 2.2 Root Note and Pitch Detection

When a sample is loaded, Loopino analyzes it to determine its fundamental frequency.

This analysis is used to:
- Set the correct root note
- Align the sample to the internal pitch grid
- Avoid tuning drift when playing across the keyboard

Correct root-note detection is essential for:
- Accurate intervals
- Predictable transposition
- Stable polyphonic playback

---

### 2.3 Time-Stretch and Pitch-Shift

Loopino separates **pitch** from **time** conceptually.

Depending on configuration:
- Samples may be processed offline to achieve a unified length across keys
- Pitch-shifting is applied relative to the detected root frequency

For high-quality offline processing, Loopino may use **Rubber Band** (by Breakfast Quay), a well-known time-stretching library designed for phase-coherent, high-fidelity audio transformation.

In Loopino, Rubber Band is used primarily for **offline time-stretching** during machine processing, for example when generating a unified key cache.

**Pitch-shifting itself is not performed in the machine stage.** Instead, pitch adjustment is applied during playback as part of the voice and filter processing.

This design keeps offline processing focused on temporal normalization, while pitch remains a real-time, voice-related parameter.

During playback, Loopino favors predictable, low-latency processing paths.

---

## 2.4 Machines vs Filters

Loopino distinguishes clearly between **machines** and **filters**, based on when and how they operate.

### 2.4.1 Machines (Offline Processing)

Machines operate **offline**.

They are used to:
- Analyze samples
- Time-stretch audio
- Generate a **key cache** (preprocessed data per key)

Characteristics of machines:
- Not time-critical
- May use CPU-intensive algorithms
- Run outside the real-time audio callback
- Produce deterministic, reusable results

Machines are arranged in a **user-defined processing chain**.

The processing order of machines can be changed via **drag and drop** in the user interface.

Whenever the machine order or parameters change:
- The **key cache is rebuilt**
- All affected keys are regenerated offline

This ensures that playback always reflects the current machine configuration.

Once a machine chain has generated its output, the results are stored and reused during playback.

---

### 2.4.2 Filters (Real-Time Processing)

Filters operate **in real time**, per voice.

They are applied:
- During audio playback
- Inside the real-time processing path

Characteristics of filters:
- Must be fast and predictable
- Are evaluated per sample or per block
- Scale with polyphony

Filters are also arranged in a **user-defined processing chain**.

The processing order of filters can be changed via **drag and drop**.

Changes to filter order or parameters:
- Take effect immediately
- Do not require rebuilding the key cache

Typical examples include:
- Envelopes
- Gain stages
- Real-time modulation or shaping components

This separation allows Loopino to combine flexible signal routing with stable, low-latency real-time performance.

---

## 2.5 Signal Flow Overview

The following text-based diagram illustrates Loopino’s high-level signal flow:

```
[ Sample File / Generated Audio ]
              |
              v
        [ Machine Stage ]
   (analysis, time-stretch,
    key cache generation
    – offline)
              |
              v
        [ Key Cache ]
   (preprocessed, per-key
    sample data)
              |
              v
        [ Voice Allocation ]
   (note on / note off,
    polyphony management)
              |
              v
        [ Filter Stage ]
   (envelope, gain,
    real-time shaping – per voice)
              |
              v
          [ Mixdown ]
              |
              v
          [ Output ]
```

Key points:
- Time-stretching happens **offline** in the machine stage
- Pitch-shifting happens **during playback**, per voice
- Only the **filter stage** runs in real time
- Machines never execute inside the audio callback
- Polyphony affects filter processing, not machine processing
- Audio behavior remains deterministic and predictable

---

### 2.4.2 Filters (Real-Time Processing)

Filters operate **in real time**, per voice.

They are applied:
- During audio playback
- Inside the real-time processing path

Characteristics of filters:
- Must be fast and predictable
- Are evaluated per sample or per block
- Scale with polyphony

Typical examples include:
- Envelopes
- Gain stages
- Real-time modulation or shaping components

This separation allows Loopino to combine high-quality offline processing with stable, low-latency real-time performance.

---

## 2.6 Sample Loading and Editing

### 2.6.1 Loading Samples

Samples can be loaded into Loopino in two ways:
- Using the integrated **file browser**
- Via **drag and drop** from the operating system

Once loaded, the sample becomes the source material for further processing and key mapping.

---

### 2.6.2 Wave View and Trimming

After loading, the sample is displayed in the **wave view** window.

In this view, the user can:
- Define clip start and end points
- Trim the sample to the desired region

A small, dedicated **preview player** allows playback of the *original, untrimmed sample*.

This preview player is intended to:
- Audition the material
- Verify clip points before trimming

---

### 2.6.3 Destructive Editing

Sample trimming in Loopino is **destructive**.

This means:
- Once the sample is trimmed, the discarded audio data is permanently removed
- The operation cannot be undone

This design keeps the internal data model simple and ensures that all subsequent processing stages operate on a clearly defined, final sample buffer.

---

## 3. Polyphony and Voices

### 3.1 Voice Model

Each played note creates a **voice**.

A voice contains:
- A reference to the sample buffer
- Playback position and phase
- Pitch and gain state
- Envelope state (e.g. ADSR)

Voices are processed independently but mixed into a shared output buffer.

---

### 3.2 Voice Allocation

Loopino dynamically allocates voices based on:
- Maximum polyphony setting (48)
- Note-on / note-off events

If the maximum number of voices is reached:
- Older or inactive voices may be released
- Voice stealing follows deterministic rules to avoid clicks

---

## 4. Looping Behavior

### 4.1 Loop Modes

Samples can be:
- Played once (one-shot)
- Looping

When looping is enabled:
- Loop start and end points are respected
- Playback wraps seamlessly at the loop boundary

Loop points are sample-accurate.

---

### 4.2 Phase Consistency

Loopino maintains phase consistency across:
- Multiple voices
- Repeated key presses

This is important for:
- Layering
- Unison-like effects
- Avoiding random phase cancellation

---

## 5. Envelopes and Modulation

### 5.1 ADSR Envelope

Each voice is shaped by an **ADSR envelope**:
- Attack
- Decay
- Sustain
- Release

The envelope is evaluated per-sample for smooth, click-free transitions.

Envelope timing is independent of pitch, ensuring consistent articulation across the keyboard.

---

### 5.2 Parameter Control

Most parameters are:
- Updated in real time
- Smoothed internally to avoid zipper noise

This allows expressive control without introducing artifacts.

---

## 6. User Interface Model

### 6.1 Widget Hierarchy

The Loopino UI is composed of:
- A main parent container
- Grouped frames for functional sections (e.g. ADSR, sample settings)
- Individual controls inside each frame

Frames are positioned by layout logic rather than absolute placement, ensuring a consistent UI structure.

---

### 6.2 Event Handling

Loopino uses a single, global event loop for:
- Keyboard input
- Mouse interaction
- Parameter changes

Widgets do not run their own loops. All interaction is processed centrally to ensure predictable behavior.

---

## 7. Audio Engine and Performance

### 7.1 Sample Rate Handling

Loopino operates at the system-defined sample rate.

At startup:
- Internal buffers are sized according to the selected sample rate
- DSP components are initialized accordingly

This guarantees:
- Accurate pitch calculations
- Stable timing

---

### 7.2 CPU Optimization

Loopino does **not** enable or disable CPU features dynamically at runtime.

Instead:
- CPU capabilities are evaluated at **build time**
- Appropriate compiler flags are selected based on the target system
- The resulting binary contains a fixed, deterministic DSP code path

This design choice ensures:
- Fully predictable performance characteristics
- No runtime branching based on CPU feature detection
- Identical audio behavior for a given build

As a result, performance optimizations depend on how Loopino was compiled rather than on runtime detection.

---

## 8. Practical Workflow

1. Load or generate a sample
2. Verify or adjust the detected root note
3. Enable looping if needed
4. Shape the sound using the envelope
5. Play polyphonically across the keyboard

The engine ensures consistent timing and tuning across all keys.

---

## 9. Known Characteristics

- Designed for precision rather than randomness
- Emphasis on deterministic playback
- Minimal hidden behavior

Loopino favors explicit control and predictable results.

---

## 10. Summary

Loopino is a technically oriented sample instrument that combines:
- Accurate pitch handling
- Flexible looping
- Clean polyphonic playback

It is suitable for users who want a clear relationship between musical input and DSP behavior, without sacrificing performance or stability.


