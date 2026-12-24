# Hi, I’m Anishka Sharma

![Audio ML](https://img.shields.io/badge/Audio_ML-116975?style=flat-square) ![Computer Vision](https://img.shields.io/badge/Computer_Vision-6337A1?style=flat-square) ![Graph Learning](https://img.shields.io/badge/Graph_Learning-165B7E?style=flat-square)

I build tools for working with audio, images and molecular graphs. I’m a final-year B.Tech student in Computer Science and Engineering (AI & ML) at Shri Vishwakarma Skill University, graduating in 2027.

**Open to AI/ML and computer vision internships in Delhi NCR** · [Email me](mailto:anshika040505@gmail.com)

## Currently building · AudioCloud

I’m building a workspace for reviewing conversations. You can follow a timestamped transcript alongside the waveform, rename speakers and export the transcript as TXT or SRT.

One design problem I’m working on came from a 17-second recording. One speaker spoke for just three seconds. Muting everyone else preserved the timeline but left 14 seconds of silence. I’m exploring a compact export for listening while keeping the original timestamps for review.

**Tools** · React, FastAPI, faster-whisper, pyannote.audio and FFmpeg

## Public projects

| Repository | What you’ll find |
| --- | --- |
| [CattleVision AI](https://github.com/AnshikaCreator/CattleVision-AI) | A MobileNetV2 image classifier with a Flask demo. The demo shows seven output scores by index because the original label order is unverified. |
| [MolecuNet](https://github.com/AnshikaCreator/MolecuNet) | An exploration of molecular property prediction using RDKit to represent atoms and bonds as graphs and PyTorch Geometric to learn from them. |
| [Restaurant Intelligence ML](https://github.com/AnshikaCreator/Restaurant-Intelligence-ML) | Rating prediction, recommendations and cuisine classification from my Cognifyz internship, plus a follow-up experiment on data leakage. |
| [SQL Practice and Projects](https://github.com/AnshikaCreator/SQL-Practice-and-Projects) | My collection of SQL exercises, datasets and queries. |

## An experiment that changed how I evaluate models

How much could a decision tree learn about restaurant ratings from just four features? On 1,481 rated test listings, a tree using location, price range and votes reduced prediction error from **0.556 to 0.365 stars** compared with predicting the training mean.

Adding rating colour and text lowered the error again to **0.199 stars**. The catch was that those fields already revealed the rating band. I kept the four-feature model as the more useful comparison.

[See the experiment](https://github.com/AnshikaCreator/Restaurant-Intelligence-ML/blob/HEAD/evaluate.py) · [View the RMSE and R² results](https://github.com/AnshikaCreator/Restaurant-Intelligence-ML/blob/HEAD/results/ratings.csv)
