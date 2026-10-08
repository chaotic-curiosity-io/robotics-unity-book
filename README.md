# Teaching a Robot to Take Instructions

A zero-background workbook on the **vision-language-action → Unity sim2real loop**:
wiring a VLA model into a simulated robot, driving it, teaching it by hand, and
fine-tuning on your own demonstrations until they become a policy that drives the
robot back.

📖 **Read it:** <https://chaotic-curiosity-io.github.io/robotics-unity-book/>

Twenty chapters plus a methods & protocol reference, in eight parts — from "what
is a vision-language-action model?" to a fine-tuned policy served back to the
robot. The running thesis: *the model is the easy part; the pipeline is the
product, and one action format is what makes it possible.*

Built as a [Jekyll](https://jekyllrb.com/) site (the `jekyll-theme-cayman`
theme); chapters live in [`book/`](book/), the landing page is
[`index.md`](index.md). This is the companion book to the robotics-unity project
(the servers, Unity project, teleoperation prototypes, and training scripts it
describes live in the main project repository — private; available on request).
