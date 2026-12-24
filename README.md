<img src="assets/tux-trio.jpg" width="100%" alt="Three plush Tux penguins, the Linux mascot, sitting side by side on a dark woven outdoor sofa">

I'm Divij, an AI undergraduate. I'm interested in what neural networks learn about the natural world. A model can predict a system well without having learned how it works, and a test score usually won't tell you which happened.

Some things I've built:

**[QuarkStream](https://github.com/Divij-Bhoj/QuarkStream)** flags unusual events in a stream of simulated particle collisions. The first version was trained on random noise and flagged 97.6% of ordinary events. Trained on simulated collisions, it flags 0.9%. It still misses most events whose only oddity is how many jets or leptons they contain.

**[LHC Data Pipeline](https://github.com/Divij-Bhoj/LHC-data-pipeline)** simulates those collisions in C++ and streams them through Kafka to a live dashboard.

**[Rattle Playground](https://github.com/Divij-Bhoj/rattle-playground)** is an unofficial way to try Rattle, Anthropic's language whose compiler rejects code it can't prove correct. Building that compiler takes about seven and a half hours on a free Codespace, so I split the build into stages that can resume. Not affiliated with Anthropic.

**[BranchBench](https://github.com/Divij-Bhoj/BranchBench)** measures what a high-level data API costs compared with a hand-written loop. At 500,000 events it was 22% slower, mostly from startup. At 20 million it was 4%.

I mostly write Python, C++ and Java. You can reach me at [divijbhoj@gmail.com](mailto:divijbhoj@gmail.com).
