<img src="assets/tux-trio.jpg" width="100%" alt="Three plush Tux penguins, the Linux mascot, sitting side by side on a dark woven outdoor sofa">

# Divij Bhoj

I'm an AI undergraduate interested in what neural networks learn when you train them on the natural world. Train one on small pendulum swings and it will predict small swings well. The interesting test is a big swing it has never seen: if it gets that right, it has probably learned some of the physics and not just the examples. I'd like to know how to check that for systems where we don't already know the physics.

## What I've been building

**[QuarkStream](https://github.com/Divij-Bhoj/QuarkStream)** watches a stream of simulated particle collisions and picks out the strange ones, in about 0.02 milliseconds each. My first model had learned from random noise and thought 97.6% of ordinary collisions were strange. The current one is down to 0.9%. The puzzle still open: it misses most events whose only oddity is how many jets or leptons they contain.

**[LHC Data Pipeline](https://github.com/Divij-Bhoj/LHC-data-pipeline)** is where those collisions come from: a simulated collider in C++ that you can watch running on a live dashboard.

**[Rattle Playground](https://github.com/Divij-Bhoj/rattle-playground)** lets you try Rattle, Anthropic's language whose compiler won't accept your code until it's proven correct. Swap two branches in the first example and watch it refuse to build. (Unofficial, and not affiliated with Anthropic.)

**[BranchBench](https://github.com/Divij-Bhoj/BranchBench)** asks what you pay for using a convenient data API instead of a hand-written loop. The answer was 22% at 500,000 events but only 4% at 20 million, which is good news if you like readable code.

**[The Pilgrim City](https://github.com/Divij-Bhoj/the-pilgrim-city)** is the one I made for fun: a free Windows game where you walk across a desert planet towards a black tower. You can slide down the dunes.

## Say hello

If you're working on something like this, or just curious about it, I'd love to hear from you: [divijbhoj@gmail.com](mailto:divijbhoj@gmail.com)
