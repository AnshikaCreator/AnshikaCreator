![Anishka Sharma — AI/ML Developer · Data Science · Deep Learning · Software Development](./banner.png)

[Projects](#selected-projects) ・ [AudioCloud](#building-audiocloud) ・ [Experiment notes](#experiment-notes) ・ [Toolkit](#toolkit) ・ [Email me](mailto:anshika040505@gmail.com)

I’m **Anishka**, a final-year B.Tech student in Computer Science and Engineering (AI & ML) at Shri Vishwakarma Skill University, graduating in 2027. I like following a problem from the first SQL query or model experiment through to the API and the interface people use.

**Open to internships and entry-level roles in Delhi NCR** across AI/ML, data science, analytics and software development.

## Selected projects

| Explore | Inside the repository |
| --- | --- |
| [Restaurant Intelligence](https://github.com/AnshikaCreator/Restaurant-Intelligence-ML) | **Data science** · Three projects from my Cognifyz internship covering rating prediction, recommendations and cuisine classification. |
| [MolecuNet](https://github.com/AnshikaCreator/MolecuNet) | **Graph learning** · I represent atoms and bonds as graphs with RDKit and explore molecular property prediction in PyTorch Geometric. |
| [CattleVision AI](https://github.com/AnshikaCreator/CattleVision-AI) | **Computer vision** · A Flask app displays seven MobileNetV2 scores by index because the original label order is unverified. |
| [SQL Practice](https://github.com/AnshikaCreator/SQL-Practice-and-Projects) | **Databases** · A collection of SQL queries, datasets and practice exercises. |

## Building AudioCloud

**Speech processing · Backend · Frontend** &nbsp; / &nbsp; In development

I’m building a workspace for reviewing recorded conversations. A React waveform stays in sync with a timestamped transcript. The FastAPI backend handles transcription and speaker diarization. Reviewers can rename speakers and export TXT or SRT files.

<details>
<summary><strong>Why did three seconds of speech take 17 seconds to play?</strong></summary>

In one test recording, the second speaker spoke for only three seconds. Muting the first speaker kept every timestamp intact but left 14 seconds of silence. I’m exploring two export modes so listeners can choose between preserving the original timeline and playing just the selected segments.

</details>

## Experiment notes

<details>
<summary><strong>Restaurant ratings · Why I questioned a lower prediction error</strong></summary>

A decision tree using location, price range and votes scored **0.365 stars RMSE** on 1,481 rated test listings. Adding rating colour and text brought the error down to **0.199**. Both fields revealed the rating band, so I kept the four-feature model for a fairer comparison against the mean baseline of 0.556.

[Read the evaluation code](https://github.com/AnshikaCreator/Restaurant-Intelligence-ML/blob/main/evaluate.py) · [Compare all six runs](https://github.com/AnshikaCreator/Restaurant-Intelligence-ML/blob/main/results/ratings.csv)

</details>

<details>
<summary><strong>CattleVision · Why the original app always returned “uncertain”</strong></summary>

The saved model already applied softmax. Applying it again capped the highest possible score at about 31%, below the app’s 55% threshold. The revised demo reads the model output directly. A smoke test checks the upload route and score shape. Measuring accuracy still requires labelled test images.

[View the smoke test](https://github.com/AnshikaCreator/CattleVision-AI/blob/main/smoke_test.py)

</details>

## Toolkit

- **Data & analytics** · Python, SQL, PostgreSQL, pandas, NumPy, Matplotlib, scikit-learn
- **Deep learning & audio** · PyTorch, TensorFlow, Keras, faster-whisper, pyannote.audio, FFmpeg
- **Software development** · FastAPI, Flask, React, TypeScript, Streamlit, Git

[Get in touch](mailto:anshika040505@gmail.com) · [All repositories](https://github.com/AnshikaCreator?tab=repositories)
