<img src="assets/tux-trio.jpg" width="100%" alt="Three plush Tux penguins, the Linux mascot, sitting side by side on a dark woven outdoor sofa">

# Divij Bhoj

**AI student building real-time machine-learning and data systems for particle physics.**

I work on the path from raw events to a decision: generating and streaming the data, running a model on each event as it arrives, and measuring where the time goes.

## Focus

- **Real-time inference:** serving exported models inside streaming services with ONNX Runtime
- **Streaming data systems:** Kafka pipelines, from event generation to live monitoring
- **High-energy physics computing:** event analysis and I/O benchmarking in C++ with CERN's ROOT framework
- **Formal verification:** exploring languages in which the compiler checks a proof that the code is correct

## Selected projects

**[QuarkStream](https://github.com/Divij-Bhoj/QuarkStream)** · Java, Spring Boot, Kafka, ONNX Runtime<br>
Anomaly-detection service that reads simulated collision events from Kafka and scores each one with an Isolation Forest exported from scikit-learn to ONNX.

**[LHC Data Pipeline](https://github.com/Divij-Bhoj/LHC-data-pipeline)** · C++17, Python, Kafka, Flask<br>
Simulates proton–proton collisions, streams them through Kafka, applies trigger rules modelled on those at ATLAS and CMS, and plots the results on a live dashboard.

**[LHC Event Analysis](https://github.com/Divij-Bhoj/LHCEventAnalysis)** · C++17, ROOT, OpenMP<br>
Reconstructs Z boson and top-quark candidates from simulated events, with a benchmark of how the analysis scales across threads.

**[BranchBench](https://github.com/Divij-Bhoj/BranchBench)** · C++, ROOT<br>
Measures what ROOT's RDataFrame costs compared with a hand-written event loop: about 4% of throughput at 20 million events on a single thread.

**[Rattle Playground](https://github.com/Divij-Bhoj/rattle-playground)** · Shell, Dev Containers<br>
Unofficial playground for building Anthropic's Rattle language from source in a free GitHub Codespace and proving small programs. Not affiliated with Anthropic.

## Tools

- **Languages:** Python, C++, C, Java
- **Machine learning:** scikit-learn, ONNX Runtime
- **Data and services:** Kafka, Spring Boot, MySQL, SQLite
- **Infrastructure:** Docker, Kubernetes, Linux, CMake, Git, GitHub Actions
- **Physics:** ROOT

## Contact

[divijbhoj@gmail.com](mailto:divijbhoj@gmail.com)
