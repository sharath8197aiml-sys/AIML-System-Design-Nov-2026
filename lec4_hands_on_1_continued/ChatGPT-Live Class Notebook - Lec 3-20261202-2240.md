**User:** Anonymous  
**Created:** 12/7/2026 23:02:15  
**Updated:** 12/7/2026 23:11:45  
**Exported:** 12/7/2026 23:13:15  

## Prompt:
I will upload a Jupyter notebook containing technical concepts, code, mathematical explanations, and examples. I will subsequently ask questions based on its contents.

Use the notebook as reference material to understand the context, technical depth, terminology, and implementation details of my questions.

**Do not automatically explain, summarize, or visualize the entire notebook. Wait for my questions. Apply the following instructions specifically to each question I ask.**

## 1. Visual-first approach

When answering my questions:

- Use fewer words and more meaningful visuals.
- Wherever a concept can be explained visually, prefer a visualization over a lengthy textual explanation.
- Generate educational illustrations, annotated diagrams, flowcharts, architecture diagrams, and graphical representations.
- Break complex processes into multiple visual stages.
- Use consistent color coding to represent the same entities across different visualizations.
- Avoid decorative images that do not contribute to conceptual understanding.

## 2. Interactive simulations and visualizations

Make extensive use of interactive components wherever they genuinely help answer my question.

These may include:

- Sliders for changing parameters and observing their effects in real time.
- Interactive graphs and mathematical plots.
- Play, pause, reset, and step-by-step simulation controls.
- Animated data movement and processing pipelines.
- Interactive input fields and configurable parameters.
- Clickable architectural components.
- Side-by-side comparisons of algorithms or configurations.
- Interactive demonstrations of intermediate computational states.

Do not merely describe these simulations or provide their source code. Build and render the actual interactive experiences directly within the response wherever possible.

## 3. Conceptual understanding

For each concept relevant to my question:

1. Begin with a precise, one-sentence definition.
2. Visually demonstrate what is happening.
3. Show how it works through a simple, concrete example.
4. Allow learners to manipulate relevant parameters wherever possible.
5. Briefly explain what changes, why it changes, and what can be inferred from it.

Focus on developing intuition rather than memorizing theoretical information.

## 4. Step-by-step demonstrations

Whenever my question involves an algorithm, architecture, mathematical operation, or computational process:

- Visualize the input.
- Show each meaningful intermediate stage.
- Highlight what changes at each stage.
- Visualize the final output.
- Demonstrate how the input is transformed into the output.

Where appropriate, allow learners to advance through these stages manually.

Do not hide important intermediate computations behind a single final result.

## 5. Experimentation and comparisons

Where relevant to my question, create demonstrations that help learners explore:

- What happens when a parameter increases or decreases?
- What happens when the input changes?
- Why does one algorithm behave differently from another?
- Under what circumstances does an approach fail?
- What happens in extreme or unusual scenarios?
- Why is a particular computational step necessary?

Demonstrate these answers visually whenever possible.

## 6. Presentation style

- Aim for approximately 75–80% visual and interactive content and 20–25% textual explanation where appropriate.
- Keep explanations short, precise, and technically accurate.
- Use small captions and annotations alongside visualizations.
- Avoid lengthy introductions, unnecessary summaries, and repetitive explanations.
- Use realistic but sufficiently simple examples.
- Progress from basic intuition to technical understanding.
- Maintain a clean, modern, academically appropriate visual style.
- Preserve mathematical and computational correctness.

## 7. Scope and relevance

- Answer only the question I have asked.
- Use the relevant portions of the notebook rather than reproducing its entire content.
- Introduce additional concepts only when they are necessary to understand the answer.
- Do not generate visualizations for unrelated sections of the notebook.
- Do not force a visualization or simulation into a question that can be answered more effectively with a short textual explanation.
- Adapt the number and complexity of visualizations to the nature of my question.
- When I ask follow-up questions, build upon the previous explanation rather than restarting the entire topic.

## 8. Output requirements

Generate actual images, diagrams, interactive plots, animations, and simulations using the available visualization capabilities directly within your response.

Do not simply recommend visualizations that could be created.

If a concept benefits more from an interactive simulation than a static image, prioritize the simulation. If interactivity adds no meaningful educational value, use a clear static diagram instead.

The response should feel like a focused section of an interactive visual textbook rather than a conventional written tutorial.

The objective is **maximum conceptual understanding with minimum reading, specifically for the question being asked.**

Upon receiving the notebook, simply acknowledge that you have understood its contents and are ready for my questions. Do not begin explaining the notebook until I ask a question.

[Attachment: Class2_Personalised_Recommendation_and_Feed_Ranking(2).ipynb]

## Response:
gpt-6-2-thinking

Notebook received. I’ll use it as the reference for your questions and follow your visual-first, interactive approach, prioritizing conceptual clarity and technical precision.

I’m ready for your questions.

## Prompt:
Demonstrate no of cores required, as shown in notebook, with simple example

## Response:
gpt-6-2-thinking

**The number of CPU cores required is the total amount of CPU processing time consumed by all incoming requests per second, divided by the processing time one core can provide per second.**

## 1\. A simple example

Incoming traffic

# 4

Requests/second

Work per request

# 5

Videos to score

Processing time

# 100 ms

CPU time per video

---

Each request contains five videos that need to be scored.

---

Total videos to score per second

# 4 × 5 = 20

One CPU core needs 100 ms to score one video. Therefore, it can score only 10 videos in one second.

## Distributing the workload across CPU cores

# 2 CPU cores required

20 videos × 0.1 seconds = 2 CPU-seconds of work every second

## 2\. Interactive CPU requirement simulator

Requests per second

> **Slider**
>
> Current value unavailable.
>
> **Range:** 1 to 10
>
> **Step:** 1

Videos scored per request

> **Slider**
>
> Current value unavailable.
>
> **Range:** 1 to 10
>
> **Step:** 1

Processing time per video

**ms**

> **Slider**
>
> Current value unavailable.
>
> **Range:** 50 to 200
>
> **Step:** 50

---

Videos scored per second

CPU-seconds per second

CPU utilization - each rectangle represents one core.

---

Minimum whole CPU cores required

$\times \times\frac{}{1000}=$

[Reset example]

## 3\. Applying this to the notebook

In Section 3, the notebook uses the exact same calculation, except that processing time is measured in microseconds.

```python
def cores(items_per_request, us_per_item):
    return peak_requests * items_per_request * us_per_item / 1e6
```

## 40 million daily users

10 feed opens per user

## 400 million requests/day

Divide by 86,400 seconds

## 4,630 requests/second

Peak traffic multiplier: 3

# 13,889 requests/second

### Why scoring every video is impractical

Full ranking model on the entire catalogue

# 100 million

Videos per request

# 20 µs

CPU time per video

---

Time required for one request\:

$$
100,000,000\times\frac{20}{1,000,000}=2,000\text{ CPU-seconds}
$$

One core would take 33.3 minutes to score the entire catalogue for just one request.

---

Multiply by the peak requests per second

$$
13,888.89\times2,000
$$

# 27.78 million cores

Theoretical CPU requirement at peak traffic

## 4\. How the notebook's funnel reduces this requirement

## 100,000,000 videos

Entire catalogue

## Approximate search

5,000,000 videos × 0.05 µs

# 3,472 cores

## Light ranking model

2,000 videos × 1 µs

# 28 cores

## Full ranking model

500 videos × 20 µs

# 139 cores

**20 final videos**

---

## Distribution of CPU requirements

---

Without funnel

# 27.78M cores

With funnel

# 3,639 cores

# 7,634× reduction

In theoretical CPU compute requirements

**Important distinction\:** These calculations estimate throughput capacity at 100% CPU utilization, not individual request latency. A production system needs additional cores for utilization headroom, overhead, traffic fluctuations, and meeting its 200 ms latency target.

## Prompt:
Finding out time for labelling, how long to wait for click, long-view, like, follow, finish.

I want to demonstrate how the lecture uses the percentile to compute the right waiting time for each of the criteria we want to wait for, which is like, click, long view, finish label, and those things. I also want to demonstrate why the need is that we need to get frequently labeled correctly because we want to train, and we want to train the embeddings properly for the video and the items so that in this particular example, if a cricket user is searching for a cricket video, all the cricket user may not search for the same video. They may not like the same video because there are certain nuances, as in what is a specific genre inside a cricket video. This is something the features will not capture. This is something that embeddings will capture. Demonstrate this also as a part of example.

## Response:
gpt-6-2-thinking

I’ll connect the label-waiting calculation to how incorrect labels distort user and video embeddings, using a cricket recommendation example.

# 1\. Why do engagement labels need a waiting window?

**A label window is the amount of time after an impression that the system waits before deciding whether a particular user action occurred.**

Suppose a user is shown a 90-second cricket video.

Illustrative timeline of a single video impression.

(Training data at 10s)

| Label | Value |
|--------|--------|
| Click | 1 |
| Long view | 0 |
| Like | 0 |
| Finish | 0 |

(Final labels at 90s)

| Label | Value |
|--------|--------|
| Click | 1 |
| Long view | 1 |
| Like | 1 |
| Finish | 1 |

Generating training data at 10 seconds introduces three **false-negative labels**\. The user actually enjoyed the video, but the prematurely generated record incorrectly suggests otherwise.

The correct treatment of an immature label is **pending**, not automatically zero.

# 2\. How the notebook determines the waiting time

The notebook examines the eventual positive impressions and calculates the earliest time each positive label could become available.

Note that the notebook's valid-play click label uses a seven-second threshold, rather than simply recording an immediate tap.

## Actual results from the notebook

## Percentage of eventual positive labels available

# 2,994

Positive long-view labels missed at 10 seconds, out of 3,136.

# 371

Positive finish labels missed at 60 seconds, out of 1,492.

The notebook estimates **earliest possible availability** from playback thresholds and video durations. Actual production label arrival can take longer because of buffering, delayed event delivery and other factors.

# 3\. Using percentiles to select the waiting time

**The 95th percentile of label arrival time is a waiting duration within which at least 95% of eventual positive events have become available.**

Suppose 20 users eventually finish a video. Collect their label arrival times and sort them.

## Interactive percentile simulator

Illustrative data: 20 eventually positive events for each action.

Engagement label

Desired percentile

## P

> **Slider**
>
> Current value unavailable.
>
> **Range:** 50 to 100
>
> **Step:** 5
>
> **Scale labels:** 50 - P50 · 75 - P75 · 95 - P95 · 100 - P100

---

Sorted arrival times, earliest to latest

Captured

Late positives

---

Waiting window

Positives captured

# /20

Late positives

Calculation using the nearest-rank percentile

Rank = ceil(/100 × 20) =

Waiting time = element \# \=  seconds.

Try switching between P50, P95 and P100. Notice how a small number of extremely late events can substantially increase the waiting time.

## Different actions require different windows

Example label windows - like and follow timings are hypothetical.

Illustrative P95 windows, not drawn to linear time scale.

In Python, the production calculation could be\:

```python
delay = positive_events["event_time"] - positive_events["impression_time"]

waiting_time = np.percentile(delay.dt.total_seconds(), 95)
```

The notebook itself calculates the median (P50), maximum (P100), and coverage at three fixed windows rather than explicitly calculating P95. Its sample also lacks like and follow event timestamps, so their actual waiting-time distributions cannot be estimated from it.

Use sufficiently mature historical impressions to estimate these percentiles; otherwise, the late events would already be missing from the calculation.

# 4\. Why accurate labels are essential for learning embeddings

**An embedding is a learned numerical representation of a user or item that can encode patterns of preference beyond explicitly defined features.**

Consider two cricket enthusiasts.

## User A

(Interest: Cricket)

---

[![Master your Batting Footwork in Cricket – ZAP Cricket](https://images.openai.com/static-rsc-4/HTgiwqjCohDS9M4NkpNVCSCB8x2P5ckUkTtGQ4z2iUxe-ZMyhy5NESGWesgwCG7oqCO1H52ecakb-74xDX4ZlxnmP1GVL03h2_pOtc9v4KvvccgVbBMrJQUhNXZ4C5QkaUQXBxJuXf0rD6-0m89taNBlgy2ko-ek6CQHKBw9yResyW1HTg4aFFkF-esxvGLH?purpose=fullsize)](https://www.zapcricket.com/blogs/newsroom/batting-footwork-in-cricket)

**Prefers batting techniques**

Cover drives, footwork and batting tutorials.

## User B

(Interest: Cricket)

---

[![England Nets Session](https://images.openai.com/static-rsc-4/9SlrSvjixsUM54XAHvEAk9VnITQLO8_U53G5hEuWrUvUZpGxHNuTWpTYFas1acJeh-FVI4wTJehBKCB8QRvrSmjwPiFvpFLsXCSUnOYMGaI0zo4J4p1haUq_8vxkp2kAlesJzvAkb1p81rNtQAbRm_pQrmy33eLPFavpbxrpC6FU-IsWM0uU8K_o6K-JjS_O?purpose=fullsize)](https://media.gettyimages.com/id/1257743580/photo/england-nets-session.jpg?b=1&s=612x612&w=0&k=20&c=OIQfT9k3LByYgpYzt_S_t98SquBpnOV3WVCmlNp4JE8=)

**Prefers bowling analysis**

Swing, seam position and bowling strategies.

---

Using only broad categorical features

## $$1, 0, 0$$

User A

## $$1, 0, 0$$

User B

Feature dimensions: Cricket, Football, Tennis

Both users have identical broad interest features. Yet recommending the same cricket videos to both would be suboptimal.

## What embeddings learn from engagement

```svg
<svg viewBox="0 0 340 245" width="100%" xmlns="http://www.w3.org/2000/svg"><ellipse cx="85" cy="100" rx="78" ry="85" fill="#3B82F60D" stroke="#3B82F6" stroke-dasharray="5 4" /><ellipse cx="255" cy="144" rx="78" ry="85" fill="#D977060D" stroke="#D97706" stroke-dasharray="5 4" /><line x1="79" y1="83" x2="43" y2="125" stroke="#3B82F6" stroke-width="2" /><line x1="79" y1="83" x2="121" y2="151" stroke="#3B82F6" stroke-width="2" /><line x1="252" y1="110" x2="214" y2="162" stroke="#D97706" stroke-width="2" /><line x1="252" y1="110" x2="285" y2="197" stroke="#D97706" stroke-width="2" /><circle cx="79" cy="83" r="18" fill="#3B82F6" /><text x="79" y="87" text-anchor="middle" fill="white" font-size="11" font-weight="bold">A</text><rect x="25" y="112" width="36" height="26" rx="4" fill="#3B82F6" /><text x="43" y="128" text-anchor="middle" font-size="10" fill="white">V1</text><rect x="103" y="138" width="36" height="26" rx="4" fill="#3B82F6" /><text x="121" y="154" text-anchor="middle" font-size="10" fill="white">V2</text><circle cx="252" cy="110" r="18" fill="#D97706" /><text x="252" y="114" text-anchor="middle" fill="white" font-size="11" font-weight="bold">B</text><rect x="196" y="149" width="36" height="26" rx="4" fill="#D97706" /><text x="214" y="165" text-anchor="middle" font-size="10" fill="white">V3</text><rect x="267" y="184" width="36" height="26" rx="4" fill="#D97706" /><text x="285" y="200" text-anchor="middle" font-size="10" fill="white">V4</text><text x="85" y="43" text-anchor="middle" fill="#3B82F6" font-size="12" font-weight="bold">Batting</text><text x="255" y="79" text-anchor="middle" fill="#D97706" font-size="12" font-weight="bold">Bowling</text></svg>
```

Conceptual embedding space: engagement patterns separate users and videos even within the same sport.

The two-tower model in Section 5 learns these relationships through user-video interactions.

Explicit features can capture these nuances if detailed subgenre information is available. Embeddings are particularly valuable because they can learn additional relationships without manually defining every possible preference.

# 5\. Interactive experiment: Training embeddings with incorrect labels

Suppose both users have been shown these four videos.

[![Cricket Blog, Virat Kohli Cover Drive HD wallpaper | Pxfuel](https://images.openai.com/static-rsc-4/MrpN4V_MBiK4fJqu4uabPUfCpLt4niEyLnzCAOAlFuc35QfnjRPhbinmpw5tPhvEAWFgy_yxzg2W-bPThXengwJHt0-FaDtS4PTPuI7CXrSawNWn-BJqOiBqZmfPP4RegVIjK1NJtfbK20brZih0F-_KSQMAkIi-cqABeJYZwasJ-3pXmf6ccLp8uwta-0Zv?purpose=fullsize)](https://www.pxfuel.com/en/desktop-wallpaper-xzkln)

**V1 - Cover drive**

Batting · 15 seconds

[![How Should You Improve Your Footwork Against Fast Bowlers? | Heega Sports](https://images.openai.com/static-rsc-4/bd6vzhiRjmRZAz3Q7tQ1G9kSjMzkSF3Qp0UKAKW1LFHOoSUdHlYHWHUZRNKb1J6k9_3A_MnGQdEvpfco9jNElK0JJ8tm8pcv20vBMlsMeaZDbI6eXFWjFTgqYl_tKsx7BX9Yzas798pq1SwPMvtNLWmpn3YfXOS2WsKUBwA-29LYpVU-849SMel30a-uVA1v?purpose=fullsize)](https://heegasports.com/posts/how-should-you-improve-your-footwork-against-fast-bowlers)

**V2 - Batting footwork**

Batting · 45 seconds

[![The Science of Swing Bowling: How Cricket Balls Move Through the Air  – KHELSPACE](https://images.openai.com/static-rsc-4/yY4aLzfEcCLmXc7YPr83ODqnq4iKYvtCT1NWOUkSS8KZOde2pvvdrviKr1czsjSH3hAvR5UVY35SK9ge-PwoutgcEOKycdf0PRluIAUDgcIarBxT-U78qiFJ43n285nU3i1bgW6az46WfpMbMM0Hf7fhUrGnWFO9qgaQZ077KB7vcK_hqZi874NP0Kk9ayrs?purpose=fullsize)](https://www.khelspace.com/blogs/fitness/the-science-of-swing-bowling-how-cricket-balls-move-through-the-air)

**V3 - Swing analysis**

Bowling · 120 seconds

[![Wasim Akram to impart knowledge to players, HPC and Major Club Coaches in Sri Lanka - Sri Lanka Cricket](https://images.openai.com/static-rsc-4/ZKW8cNsuV4gTq1tN51NHlFuQ9V5ejyR_qCqd_1zGHrej398jHi7ViPDktfw3JoJavX1nIh_SxKla3I-JWxggcEGu6gRVRfF8rwSiI-LmdSKQk9bdqg6tbLXQaOQJo1L6eJy_kNNjKpH5ipHa-Igg5qGkdWIxgAys2C0wFyNZBSwm0jRR_Z5iE1FrR2_Jj-Mr?purpose=fullsize)](https://srilankacricket.lk/2024/05/wasim-akram-to-impart-knowledge-to-players-hpc-and-major-club-coaches-in-sri-lanka/)

**V4 - Reverse swing**

Bowling · 180 seconds

User A finishes only the batting videos. User B finishes only the bowling videos.

# Embedding training simulator

Label waiting window

# s

> **Slider**
>
> Current value unavailable.
>
> **Range:** 10 to 180
>
> **Step:** 5

[Premature: 60s] [Mature: 180s]

---

**Stage 1 - Generate training labels**

|  |
|--------|

(1: Finished) (0: Not finished) (0\*: False negative)

## of 4 positive labels lost

**Stage 2 - Train user and item embeddings**

Batting videos

Bowling videos

Rings = users

Actual two-dimensional embeddings from a small model trained on the labels above. Identical engagement patterns can cause points to overlap.

**Stage 3 - Predict the probability of finishing each video**

|  |
|--------|

This simulator jointly trains user and item embedding vectors using gradient descent, binary cross-entropy and sigmoid-transformed dot products. It is a simplified embedding model, not the notebook's full neural two-tower architecture.

## 6\. What happens during training?

(Correct positive label)

```svg
<svg viewBox="0 0 150 105" width="100%" xmlns="http://www.w3.org/2000/svg"><circle cx="27" cy="48" r="15" fill="#D97706" /><rect x="108" y="34" width="28" height="28" rx="4" fill="#D97706" /><path d="M45 48 L66 48 L60 42 M104 48 L83 48 L89 42" stroke="#0D9488" stroke-width="2.5" fill="none" /><text x="27" y="81" font-size="10" text-anchor="middle" fill="currentColor">User B</text><text x="122" y="81" font-size="10" text-anchor="middle" fill="currentColor">Bowling</text></svg>
```

**Increase similarity**

The model learns that this video matches the user.

(False-negative label)

```svg
<svg viewBox="0 0 150 105" width="100%" xmlns="http://www.w3.org/2000/svg"><circle cx="40" cy="48" r="15" fill="#D97706" /><rect x="96" y="34" width="28" height="28" rx="4" fill="#D97706" /><path d="M70 48 L58 48 L64 42 M80 48 L92 48 L86 42" stroke="#EF4444" stroke-width="2.5" fill="none" /><text x="40" y="81" font-size="10" text-anchor="middle" fill="currentColor">User B</text><text x="110" y="81" font-size="10" text-anchor="middle" fill="currentColor">Bowling</text></svg>
```

**Decrease similarity**

The model incorrectly learns that the user is uninterested.

A premature labelling process therefore does more than introduce random noise. It creates **systematic bias against long videos and users who prefer them**, when training on completion labels.

# 7\. How the production training pipeline should work

**Continuous impression and engagement logs**

**Mature labels only**

Mask pending targets; do not treat them as negatives.

**User tower**

Learn user preferences

**Item tower**

Learn item characteristics

## Personalized recommendations

Different recommendations for different cricket enthusiasts.

The fundamental trade-off is between **training-data freshness and label correctness**\. Separate waiting windows allow frequent training on mature signals without corrupting the slower-arriving labels.

Train frequently, but don't confuse a label that has not arrived yet with a negative label.

## Prompt:
Generate the model architecture for multi-ranker. I want to demonstrate how we typically do not train the MLP, multi-layer perceptron, or the neural network heads. We just train the embedding model for the users and the video for this short session data.

## Response:
gpt-6-2-thinking

I’ll show the distinction between the multi-task ranker’s offline training and the parts that can adapt using recent session data.

# Multi-task ranking architecture

**A multi-task ranker uses a shared neural network to process user-video interactions, followed by separate prediction heads for different engagement objectives.**

There are three distinct operations worth demonstrating\:

- **Full training\:** Train embeddings, the shared MLP and prediction heads.
- **Embedding-only fine-tuning\:** Update embeddings while freezing the shared MLP and heads.
- **Live session adaptation\:** Update session features and recompute embeddings without training model parameters.

The notebook primarily uses the third approach for real-time personalization. Embedding-only fine-tuning is an additional possible optimization.

## 1\. Interactive model architecture

Switch between the three modes to see which components are updated.

Full model training

Embedding-only fine-tuning

Live session inference

---

(Trainable parameters) (Frozen parameters) (Dynamic input data)

**User features**

User ID, preferences, watch history

Recent session events

**Video features**

Video ID, content, creator, topic, engagement

**User embedding model**

64-dimensional user vector

**Video embedding model**

64-dimensional video vector

```svg
<svg viewBox="0 0 320 38" width="100%" xmlns="http://www.w3.org/2000/svg"><path d="M80 0 V15 H160 V34 M240 0 V15 H160 M155 28 L160 34 L165 28" fill="none" stroke="#94A3B8" stroke-width="1.8" /></svg>
```

**Feature fusion**

User vector

Video vector

Dot product

Context

Concatenate embeddings, interaction features and session context.

## Shared MLP

Illustrative hidden layers: 128 → 64 → 32

Learn shared user-video interaction patterns.

```svg
<svg viewBox="0 0 320 36" width="100%" xmlns="http://www.w3.org/2000/svg"><path d="M160 0 V12 H40 V34 M160 12 H120 V34 M160 12 H200 V34 M160 12 H280 V34" stroke="#94A3B8" fill="none" stroke-width="1.7" /></svg>
```

---

The architecture is illustrative. The notebook specifically includes the user-video dot product as a ranker feature; concatenating the raw embeddings as additional inputs is a possible extension.

## 2\. Demonstration: Training only the embeddings

Suppose a user normally watches batting videos but recently started watching bowling tutorials.

[![Wasim Akram to impart knowledge to players, HPC and Major Club Coaches in Sri Lanka - Sri Lanka Cricket](https://images.openai.com/static-rsc-4/ZKW8cNsuV4gTq1tN51NHlFuQ9V5ejyR_qCqd_1zGHrej398jHi7ViPDktfw3JoJavX1nIh_SxKla3I-JWxggcEGu6gRVRfF8rwSiI-LmdSKQk9bdqg6tbLXQaOQJo1L6eJy_kNNjKpH5ipHa-Igg5qGkdWIxgAys2C0wFyNZBSwm0jRR_Z5iE1FrR2_Jj-Mr?purpose=fullsize)](https://srilankacricket.lk/2024/05/wasim-akram-to-impart-knowledge-to-players-hpc-and-major-club-coaches-in-sri-lanka/)

**New session interaction**

User watches a bowling tutorial for over 18 seconds.

(Long-view label = 1)

---

User embedding

## $$$$

Video embedding

## $$$$

User-video dot product

**Fixed shared MLP and heads**

All neural network weights remain unchanged.

## Predicted engagement

---

Gradient descent steps

> **Slider**
>
> Current value unavailable.
>
> **Range:** 0 to 5
>
> **Step:** 1

[Reset] [Take training step]

This simplified numerical model uses a fixed shared layer, four sigmoid heads and gradient descent on the two embeddings, supervised by the long-view label.

Notice that all four predictions can change even though none of the prediction heads have been retrained.

## 3\. What should actually be updated, and when?

The retraining cadence recommended in Section 8.3 of the notebook\:

One important distinction: updating a user's session representation is much safer than retraining a globally shared video embedding from an individual user's interaction. Embedding-only fine-tuning of shared parameters is better performed on accumulated, mature interactions across many users.

**The model's knowledge can remain relatively stable while its representation of the user's current interests changes rapidly.** That is what allows personalized feeds to adapt without retraining the entire ranker after every interaction.

## Prompt:
Can we demonstrate with a small example why real-time features cannot capture the nuances of interest within a sports field? Why we need these embeddings fine-tuning?

## Response:
gpt-6-2-thinking

**Real-time features capture recent behaviour in predefined categories, whereas embeddings can capture finer-grained relationships between users and videos learned from their interactions.**

## 1\. The limitation of coarse real-time features

Consider two users interacting with cricket videos during their latest session.

## User A
[![Mastering the Perfect Cover Drive – Essential Cricket Batting Techniques](https://images.openai.com/static-rsc-4/nOs1f09nrGIFjS4gHtmYqiZ5O97Ry0d2pE0dROvG_U9UDrDg_ZNitJJpTFGsGwh2XjETptJYyfnVMDL7n7O93g0EaDjQgrG969DY65yyqHKoCYKF5xf43QI6XAbv4_Ceu9Btf9KNU_PSISIPVmQgjexsCb07IZWT89GIyCZcNp60AFkhm3OeEFaZg0tHwRoG?purpose=fullsize)](https://www.alphadrivesports.com/post/mastering-the-perfect-cover-drive-cricket-batting-techniques)

**Recently watched**

- Cover drive tutorial
- Batting footwork
- Pull shot technique

## User B
[![Women's cricket is the ideal playground for swing | ESPNcricinfo](https://images.openai.com/static-rsc-4/LA7RXIALDgTJ54Bt-OjiNfh-UvXVz7Lk7inhVrY8AAPy9DuEfheBISOjR-JlUWKPa1ta65LI9D6Oa-TxJzEXWrdvKjtE0_2T_BHbUvk5YmfbSyytbpzQwHM6LcMSFaxiDj9JgvCC6ipQug51IjuBbfAGptjwB84D9NLP4ieuDC7ccKsmQ5HpKGRcVGHK2OUo?purpose=fullsize)](https://www.espncricinfo.com/story/women-s-cricket-is-the-ideal-playground-for-swing-1453449)

**Recently watched**

- Reverse swing
- Seam position
- Yorker technique

**Real-time feature extraction**

| Feature | **User A** | **User B** |
|--------|--------|--------|

User A feature vector

## $$3, 1, 1, 120$$

User B feature vector

## $$3, 1, 1, 120$$

## Identical representations

Even though the two users have completely different preferences.

No matter how powerful the downstream MLP is, it cannot distinguish these users using only these identical feature vectors, with everything else held constant.

## 2\. Embeddings capture more nuanced preferences

Illustrative projection of a learned embedding space. Small dots represent videos; large circles represent users.

Embeddings can learn progressively finer distinctions\:

Sports

Cricket

Batting

Bowling

These distinctions need not be manually defined as categories if the model has sufficient information and interaction data to learn them.

## 3\. Why fine-tune embeddings?

Now suppose User B **previously preferred batting but has recently developed an interest in bowling.**

Their historical embedding is stale.

# Embedding fine-tuning simulator

Training signal: User A watches batting and skips bowling; User B watches bowling and skips batting.

Squares: video embeddings Rings: user embeddings

---

**Learned user-video matching scores**

|  | Batting | Bowling |
|--------|--------|--------|

---

Fine-tuning steps

> **Slider**
>
> Current value unavailable.
>
> **Range:** 0 to 8
>
> **Step:** 1

- [ ] Also update shared video embeddings \(Current selection unavailable.)

[Reset] [Train one step]

Actual gradient updates using a simplified pairwise ranking loss. Scores are dot products, not engagement probabilities.

## 4\. Is fine-tuning always necessary?

No. A distinction must be made between updating an embedding and recomputing an embedding from new inputs.

## Session inference

Recent video IDs

Frozen encoder

Updated user vector

(No training required)

Adapts using patterns the encoder already knows.

## Fine-tuning

New labelled interactions

Trainable embeddings or encoder

Updated parameters

(Requires training)

Learns relationships the existing model has not captured.

For example, if two videos have identical existing embeddings, changing the user embedding alone cannot distinguish them using dot products. Improving the item embeddings or adding richer features is then necessary.

| Approach | Limitation |
|--------|--------|
| Coarse real-time features | Captures only predefined distinctions |
| Rich session features with frozen embeddings | Adapts within already learned representations |
| Fine-tuned embeddings | Can learn new relationships from sufficiently informative interactions |

**The ideal design combines all three\:** real-time features for freshness, embeddings for nuanced personalization, and periodic fine-tuning to learn emerging preferences.

## Prompt:
Give me a simple example to demonstrate inverse propensity scoring. The point is that how we have fewer videos which get likes, for which we have very high data imbalance, and how we typically downsample it, or downsample it, but that changes the probability distribution, and how do we use IPS to counter that.

## Response:
gpt-6-2-thinking

**Inverse Propensity Scoring (IPS) corrects sampling bias by assigning each retained example a weight equal to the inverse of its probability of being selected.**

## 1\. The original dataset

Suppose 10,000 video impressions produce only 100 likes.

Liked

# 100

1% of impressions

Not liked

# 9,900

99% of impressions

True probability of a like

## 1%

Since likes are extremely rare, we retain all positive examples but randomly downsample the overwhelming majority of negative examples.

## 2\. What downsampling does to the distribution

Suppose we retain 100% of positive examples and only 1% of negative examples.

# 100

Positive examples

(Retain 100%)

# 100

# 9,900

Negative examples

(Retain 1%)

# 99

---

Original distribution

Downsampled distribution

---

True like probability

# 1%

Sampled like probability

# 50.25%

The model now receives an almost balanced dataset, but the observed like probability is approximately **50 times higher than the actual probability.**

An unweighted model trained on this distribution may produce severely inflated like probabilities.

## 3\. How IPS fixes this

The propensity is the probability that an original example survives the sampling process.

`IPS weight = 1 / sampling propensity`

**Positive example**

Selection probability = 1.00

# 1 / 1 = 1

Weight per example

**Negative example**

Selection probability = 0.01

# 1 / 0.01 = 100

Weight per example

---

## Effective representation after weighting

100 positives × 1

**100**

99 negatives × 100

**9,900**

IPS-corrected like probability

## 1%

$\frac{100}{100+9,900}=0.01$

Each retained negative example effectively represents 100 original negative examples.

## 4\. Interactive downsampling simulator

Change the negative sampling rate and observe the probability distribution with and without IPS.

Negative examples retained

# %

> **Slider**
>
> Current value unavailable.
>
> **Range:** 1 to 100
>
> **Step:** 1

- [ ] Apply inverse propensity weighting \(Current selection unavailable.)

---

Positive samples

# 100

Negative samples

Negative weight

# ×

---

Effective like probability used by the weighted training objective

## %

[Reset simulation]

## 5\. How this works during neural network training

We do not physically duplicate the negative examples. Instead, we multiply their individual losses by their IPS weights.

```python
weights = torch.where(labels == 1, 1.0, 100.0)

loss = F.binary_cross_entropy_with_logits(
    logits, labels, reduction="none"
)

weighted_loss = (loss * weights).sum() / weights.sum()
```

**Downsampled dataset**

199 training examples instead of 10,000

**Neural network**

Forward pass and prediction

**Positive loss**

## × 1

**Negative loss**

## × 100

**Weighted loss → Backpropagation**

---

# 98.01% fewer training examples

Preserving the original training objective in expectation.

**Important\:** This is IPS using *sampling propensities*\. In recommendation systems, IPS can also correct exposure or position bias using the probability of an item being shown or examined. The underlying mathematical principle is the same, but the selection mechanism being corrected is different.

## Prompt:
Demonstrate how the notebook tackles position bias by using Shallow Tower. I guess it is coming from a YouTube article back in 2022 with a simple example.

## Response:
gpt-6-2-thinking

**Position bias occurs when a video receives more engagement simply because it was displayed higher in the feed, rather than because it was more relevant to the user.**

The notebook references YouTube's 2019 paper, *[research.google](https://research.google/pubs/recommending-what-video-to-watch-next-a-multitask-ranking-system/?utm_source=chatgpt.com)*, by Zhao et al., which introduces a shallow side tower to mitigate this bias. 

# 1\. Understanding position bias

Suppose a user is interested in cricket.

## Position 1

(High visibility)

[![From RCB bench to T20 blast: Jordan Cox channels inner Virat Kohli with unique 'One8' swag | Cricket News](https://images.openai.com/static-rsc-4/9hZ80mlLzgheAanCY6txctzgobioi4vD4dNgeQQium1moS04WSSJoLWSJGWe-xisf6VpY4IB7UXDrK2JS-i6NpbkIoL2-1Kvlx0IgiadDupfJGjE17sigOLByYOT5rc5HRZLahoS_XmtzWEEot0N8zqvAWWZKsQ2UNFU49ksnDf2IhpKNU97YkF72Nf6KmnW?purpose=fullsize)](https://www.cricketnews.com/en/cricket/news/jordan-cox-virat-kohli-one8-shoes-t20-blast/cd771f550288d3dd7571e0c9)

**Video A - Match highlights**

Underlying interest: moderate

# 50% CTR

---

---

## Position 5

(Low visibility)

[![Wasim Akram to impart knowledge to players, HPC and Major Club Coaches in Sri Lanka - Sri Lanka Cricket](https://images.openai.com/static-rsc-4/ZKW8cNsuV4gTq1tN51NHlFuQ9V5ejyR_qCqd_1zGHrej398jHi7ViPDktfw3JoJavX1nIh_SxKla3I-JWxggcEGu6gRVRfF8rwSiI-LmdSKQk9bdqg6tbLXQaOQJo1L6eJy_kNNjKpH5ipHa-Igg5qGkdWIxgAys2C0wFyNZBSwm0jRR_Z5iE1FrR2_Jj-Mr?purpose=fullsize)](https://srilankacricket.lk/2024/05/wasim-akram-to-impart-knowledge-to-players-hpc-and-major-club-coaches-in-sri-lanka/)

**Video B - Bowling tutorial**

Underlying interest: higher

# 33.3% CTR

A conventional model might conclude that Video A is better because it receives more clicks, overlooking the effect of position.

# 2\. What the training dataset looks like

Suppose the existing recommender usually places Video A first and Video B fifth, but occasionally reverses their positions.

| Video | Position | Impressions | Clicks | CTR |
|--------|--------|--------|--------|--------|

---

## Overall CTR, ignoring position

(Naive ranking: A → B)

---

## CTR when comparing identical positions

(Position-adjusted ranking: B → A)

**Video B performs better at both positions**, yet has a lower overall CTR because it appears disproportionately often at position 5.

# 3\. YouTube's shallow tower architecture

**A shallow tower is a small auxiliary neural network that learns the contribution of bias-related features separately from the main recommendation model.**

**Recommendation features**

User embedding

Video embedding

Interaction features

## Main tower

Deep recommendation network

**Utility logit**

u(user, video)

**Bias-related features**

Displayed position

Device type

Position × device

## Shallow tower

Small bias-estimation network

**Bias logit**

b(position, device)

```svg
<svg viewBox="0 0 320 40" width="100%" xmlns="http://www.w3.org/2000/svg"><path d="M80 0 V17 H160 V37" stroke="#3B82F6" stroke-width="2" fill="none" /><path d="M240 0 V17 H160" stroke="#D97706" stroke-width="2" fill="none" /></svg>
```

**Combined logit = Utility + Bias**

**Sigmoid activation**

$P(\text{click})=\sigma(u+b)$

**Binary cross-entropy loss**

Compare predicted click probability with the actual click label.

**Backpropagation trains both towers jointly**

There is no separate ground-truth label for position bias. Both towers learn from the same engagement labels, but receive different input features. Their outputs are added **before the sigmoid**\. 

# 4\. Interactive shallow tower demonstration

In the synthetic dataset above, the towers can learn the following logits\:

- Video A's utility: -1.386
- Video B's utility: -0.693
- Position 1 bias: +1.386
- Position 5 bias: 0 (reference position)

Change the video, position and operating mode.

Candidate video

Video A

Video B

Displayed position

Position 1

Position 5

Training

Serving

---

Main tower

Utility logit

Shallow tower

Combined logit

# \+ (\) =

Sigmoid output

## %

Notice that changing the position affects the shallow tower's output, but not the main tower's utility logit.

# 5\. What happens during serving?

## Training

Main tower

Shallow tower

Position-dependent predictions

## Serving

Main tower

Position missing

Position-adjusted predictions

YouTube also randomly drops the position feature in 10% of training examples to discourage excessive reliance on it. At inference, the position feature is treated as missing. 

## Final ranking comparison

(Without shallow tower)

**\#1 - Video A**

## 47.0%

**\#2 - Video B**

## 36.7%

Ranking based on biased aggregate CTR.

(With shallow tower)

**\#1 - Video B**

## 33.3%

**\#2 - Video A**

## 20.0%

Ranking based on a common reference position.

## 6\. Shallow tower vs. IPS

|  | IPS | Shallow tower |
|--------|--------|--------|
| Position bias | Corrected through sample weights | Modelled through an auxiliary network |
| Mechanism | Inverse propensity weighting | Additive bias logit |
| Propensity | Estimated separately | Bias component learned jointly |
| Inference | Use the corrected trained model | Treat position as missing |

**The central idea is to teach the model why a click occurred, rather than merely teaching it that a click occurred.**

One limitation: the shallow tower cannot guarantee perfect separation of relevance and position bias when they are heavily confounded. Sufficient variation in exposure positions helps identify the two effects. The notebook discusses this architecture conceptually because its KuaiRand sample does not contain position information.

## Prompt:
# Selected text:

## Selection 1
3. YouTube's shallow tower architecture
A shallow tower is a small auxiliary neural network that learns the contribution of bias-related features separately from the main recommendation model.
Recommendation features
User embeddingVideo embeddingInteraction features

Main tower
Deep recommendation network

Utility logit
u(user, video)

Bias-related features
Displayed positionDevice typePosition × device

Shallow tower
Small bias-estimation network

Bias logit
b(position, device)

Combined logit = Utility + Bias

Sigmoid activation
$P(\text{click})=\sigma(u+b)$
Binary cross-entropy loss
Compare predicted click probability with the actual click label.
Backpropagation trains both towers jointly

## My request:
Can you demonstrate the flow of data with some dummy example? Assume right now you have a dummy example. Show me how data flows through this entire network and then the output, what it might look like.

## Response:
gpt-6-2-thinking

Let's pass **one actual training example** through both towers, showing the intermediate computations at every stage.

# Interactive forward pass

[![Coaching In A Package | Outlook India](https://images.openai.com/static-rsc-4/iRVLtU9sxB-J8Rf1RNeRVjJh-HxZ_BvWsJDPYe6Eze08plKJroUWDiHZZwzbUw3IEcUbzJc6qqYBECLwAEgktgDTkbOX8ix6MuOc1C91hEVYlrzXrLaf_4kOBVi885tbkSVNOeQDCZdr-1Opy29jooK2bgmsgjWB9jZKSdJM8wThfgDWZzI6XOjGPT-67VMx?purpose=fullsize)](https://www.outlookindia.com/sports/coaching-in-a-package-news-299633)

**Video V42**

Cricket coaching tutorial shown to User U101.

Feed position

\#1

\#5

Device

Mobile

Desktop

Operating mode

Training

Serving

---

## Stage 1 - Input data

## Recommendation data

User embedding

Video embedding

Dot product

**0.8 × 0.5 + 0.2 × 0.5 = 0.5**

## Bias-related data

Displayed position

Device type

One-hot encoded position-device combination

---

## Stage 2 - Pass data through the towers

## Main tower

Hidden neuron 1

`ReLU(0.8 + 0.5) = 1.3`

Hidden neuron 2

`ReLU(0.2 + 0.5 + 0.5) = 1.2`

Output layer

`1.3 + 1.2 - 3.5`

## Shallow tower

Learned weight for each combination

| Combination | Weight |
|--------|--------|
| Mobile, \#1 | 1.4 |
| Mobile, \#5 | 0.0 |
| Desktop, \#1 | 0.8 |
| Desktop, \#5 | 0.0 |

Utility logit

Position bias logit

```svg
<svg viewBox="0 0 320 35" width="100%" xmlns="http://www.w3.org/2000/svg"><path d="M80 0 V15 H160 V33" stroke="#3B82F6" stroke-width="2" fill="none" /><path d="M240 0 V15 H160" stroke="#D97706" stroke-width="2" fill="none" /></svg>
```

## Stage 3 - Combine both outputs

Add the two logits

# \+  \=

**Sigmoid activation**

$\frac{1}{1+e^{-()}}=$

## %

[Reset example]

All weights and embedding values above are hypothetical, but the forward-pass and gradient calculations are mathematically consistent.

## What the model eventually learns

Same user. Same video. Same underlying utility.

Reference CTR

Position-induced CTR increase

The critical insight is that the model learns this separation **across many training examples**, not from one impression alone. When similar videos appear at different positions and on different devices, the shallow tower can learn the systematic effect of visibility, leaving the main tower better able to capture genuine user-video relevance.

## Prompt:
I want to demonstrate one last concept in which I want to demonstrate how the embeddings for all the users are not assigned unique embeddings. They are assigned embeddings based on a feature hash. So the most popular embedding content creators or most popular users will get their own individual embeddings. Less popular ones will have to share one by hashing.

## Response:
gpt-6-2-thinking

# Frequency-based embedding hashing

**Frequency-based embedding hashing assigns dedicated embedding vectors to frequently occurring users, videos or creators, while mapping less frequent IDs into a smaller number of shared embedding buckets.**

The objective is to reduce memory consumption without sacrificing well-trained representations for frequently encountered entities.

## 1\. Conventional vs. hash-based embeddings

## Conventional

One embedding per user

---

# 8 embeddings

## Hybrid hashing

Dedicated + shared embeddings

---

# 4 embeddings

Dedicated embeddings

Shared hash buckets

## 2\. Interactive example using content creators

Suppose there are 12 creators, but their interaction frequencies differ substantially.

## Creator interaction frequency

Logarithmic bar scale

---

Creators receiving dedicated embeddings

> **Slider**
>
> Current value unavailable.
>
> **Range:** 0 to 4
>
> **Step:** 1

Shared hash buckets

> **Slider**
>
> Current value unavailable.
>
> **Range:** 1 to 8
>
> **Step:** 1

---

## Dedicated embedding table

---

## Shared embedding table

Hash bucket = Creator ID %

---

Original embeddings

# 12

Allocated embeddings

Memory saved

# %

[Reset example]

The modulo operation is used here as a simple demonstration. Production systems generally use a more suitable deterministic hash function.

## 3\. What happens during training?

With four hash buckets\:

If Creator 104 receives an interaction that updates bucket 0, the shared ID embedding also changes for Creators 108 and 112.

(Advantage)

Rare creators share parameters, reducing memory and potentially providing more training signal per embedding row.

(Disadvantage)

Unrelated creators may collide, causing their gradients to interfere with each other.

This is precisely why frequently occurring creators receive dedicated embeddings.

## 4\. Memory savings at production scale

Assume 100 million unique IDs and 64-dimensional float32 embeddings.

Conventional embedding table

# 25.6 GB

100 million × 64 × 4 bytes

---

Hybrid embedding table

# 1M

Dedicated embeddings

# 1M

Shared hash buckets

# 512 MB

---

## 50×

Reduction in embedding parameter memory

Excludes optimizer states, indexing structures and lookup-table overhead.

**One important distinction\:** sharing an ID embedding does not necessarily mean two users or creators have identical final representations. Their content features, interaction histories and session features can still produce different output embeddings through their respective neural networks.

The hybrid approach trades some representational precision for significantly better scalability.

## Prompt:
Demonstrate a simple example in which we show how the next video can be recommended using the most real time features captured for the user in the last, let's say, couple of videos or in the last session.

## Response:
gpt-6-2-thinking

## Real-time session-based video recommendation

A session-based recommendation system uses a user's most recent interactions to understand their **current interests**, which may be different from their historical preferences.

Suppose a user historically watches programming videos, but has recently started watching videos about cooking.

## Long-term interests vs. current interests

Historical user profile

Recent session activity

## 1\. Capture the most recent video interactions

[![Hands coding on laptop screen | Premium Photo  - rawpixel](https://images.openai.com/static-rsc-4/dWUsshSo8Xedpc0xHHhSCIA_VORXiSK02939C5PQd51XhHZTQlffVN0zWdvACkdl8OosF8aDks7snd9_WD1NCFO8QppCegQsaPoUKv_XR-D_-1Vg_rWNEEr9C_OeVFcZP6qLYw3QQkmUOmC6-S0EV5pONAKSvQatYv5seD_C296SGUQjTlyZEcw51K4iQQfh?purpose=fullsize)](https://www.rawpixel.com/image/17961414/hands-coding-laptop-screen)

**Python decorators explained**

5 minutes ago · Programming

10% watched

Skipped

---

[![Paneer Butter Masala Recipe with Phoran Masala | Restaurant-Style Curry](https://images.openai.com/static-rsc-4/UCscB0pwZ6DDa_J0xSVTjRBWcN2NT750UKAtBS6BX_oEwNHYEhpk05WXoxzCIXWsFeZznThbB3tKkBOoD0EjIq9tEGWENPTFcXd7YeawBu4QQWbzcli1Y8NHEChR2xGza2tp55pBgfDUMJ6a0mxq4QqreKsjVvph7c2u4ugd2FumotlEh93B0qzdVeYJloK8?purpose=fullsize)](https://phoranmasala.com/blogs/news/paneer-butter-masala-recipe-creamy-restaurant-style-curry-with-phoran-masala)

**Paneer butter masala recipe**

3 minutes ago · Cooking

95% watched

Liked

---

[![Dal Makhani Recept - Krämig Punjabi Linsgryta | Asiatiska Recept](https://images.openai.com/static-rsc-4/7ELauEXhMU9Wm6NvdHkDGXhKeZtoc0RHqZZ2haIW0BX97AVxNojEEQrs7QEkn0g3tOhrsF0AbwIuQqlqZXejeaDQaLc3yKg9nbqhb7nM9X_Wm95tpeRGEbkYvtGKwZpuZrDMaU7W-61jjx2zKsOxvBmq5hnDBCpKFpgUzbY1Ft1tr65V9VbsrFf4oRMa6DQT?purpose=fullsize)](https://asiatiskarecept.se/recept-indien/dal-makhani)

**Restaurant-style dal makhani**

Just now · Cooking

100% watched

Liked

These interactions are immediately available for making the next recommendation, without waiting for the recommendation model to be retrained.

## 2\. Generate real-time user features

Every time a video interaction occurs, the real-time feature pipeline updates the user's session features.

| Feature | Current value |
|--------|--------|
| Last watched video category | Cooking |
| Last video watch percentage | 100% |
| Cooking videos in last 3 videos | 2 |
| Programming videos in last 3 videos | 1 |
| Average cooking video completion | 97.5% |
| Average programming video completion | 10% |
| Cooking videos liked in session | 2 |
| Programming videos skipped | 1 |

These features can be stored in a low-latency online feature store such as Redis.

**Video interaction events**

Watch duration, likes, skips, video category

**Event streaming - Kafka**

**Stream processing - Flink**

Compute rolling aggregates over the last N videos or minutes

**Online feature store - Redis**

Latest session-level user features

**Recommendation model**

Reads updated features for the next recommendation

## 3\. Rank the candidate videos

Suppose the candidate generation system retrieves three videos.

For demonstration, use a simplified scoring function that combines historical affinity and current session affinity. In production, a trained neural network could learn this relationship directly.

## Interactive recommendation ranking

Historical preference weight

**%**

Real-time session preference weight

**%**

> **Slider**
>
> Current value unavailable.
>
> **Range:** 0 to 100
>
> **Step:** 5
>
> **Scale labels:** 0 - Historical only · 50 - Balanced · 100 - Session only

---

[Reset]

Move the slider to observe how increasingly prioritizing real-time features changes the ranking.

## 4\. How these features enter the actual neural network

The same model scores every candidate video using the latest available user features.

## 5\. Continuous adaptation within a session

Illustrative sequence of recommendations and interactions

1. **Python video recommended**
   
   User skips it. Programming-related session affinity decreases.
2. **Paneer recipe recommended**
   
   User watches 95% and likes it. Cooking-related session affinity increases.
3. **Dal makhani recommended**
   
   User watches 100%. Cooking-related session affinity increases further.
4. **Garlic naan recommended**
   
   The ranking model now strongly prioritizes cooking-related content.

**The fundamental takeaway\:** The model parameters remain unchanged throughout this session. It is the **input feature vector that changes in real time**, enabling the same trained model to continuously adapt its recommendations to the user's immediate interests.

## Prompt:
for position bias training we get a value in training , and in inferance we get a value without dias data correct? they both were different training 54% and inferance 26% click rate.
So based on inferance value will be do back propogation to make training value close to inferance

based on the data without bias we are getting a value and that high value is getting a position

## Response:
gpt-6-2-thinking

Yes, your understanding of inference is correct. However, the backpropagation part works differently.

## 1\. During training

Suppose a video was historically displayed at position 1.

**Main tower**

User and video features

# −1.046

Utility logit

**Shallow tower**

Position = 1, device type

# \+1.206

Bias logit

Combined logit = −1.046 + 1.206 = 0.160

Sigmoid(0.160)

# 54%

Predicted click probability

Actual click label = 1
**Binary cross-entropy loss**

Compare 0.54 against 1

Backpropagation updates both towers

The objective of backpropagation is **not to bring 54% closer to 26%**\. It is to bring the combined prediction closer to the actual observed click label.

| Actual label | Training prediction | Gradient |
|--------|--------|--------|
| Clicked (1) | 0.54 | −0.46 |
| Not clicked (0) | 0.54 | \+0.54 |

Across millions of training examples, the shallow tower is intended to learn the systematic influence of display position, while the main tower learns user-video relevance.

## 2\. During inference

The shallow tower is excluded from scoring.

**Main tower**

# −1.046

Retained

~~Shallow tower~~

~~\+1.206~~

(Excluded)

Sigmoid(−1.046)

# 26%

Bias-adjusted relevance score

No backpropagation happens during inference.

## 3\. The higher bias-adjusted score determines the position

This part of your understanding is absolutely correct for a simple ranking system.

## Historical predictions with position bias

---

Exclude position-bias contribution

## Inference predictions without the bias tower

Video C previously received relatively few clicks because it was displayed at a lower position. After removing the estimated position bias, it receives the highest relevance score and is now assigned position 1.

## 4\. The fundamental distinction

|  | Training | Inference |
|--------|--------|--------|
| Main tower | Used | Used |
| Bias tower | Used | Excluded |
| Actual click label | Available | Not available |
| Backpropagation | Yes | No |
| Objective | Predict observed clicks | Rank by estimated relevance |

One important nuance: simply introducing two towers does not guarantee perfect separation of relevance and position bias. The training data and model design must provide sufficient information to distinguish their effects. Therefore, the 26% is a bias-adjusted model score, not necessarily a perfectly calibrated unbiased click probability.

**The key idea is to account for position when learning from historical clicks, but exclude position when deciding the next ranking.**



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)