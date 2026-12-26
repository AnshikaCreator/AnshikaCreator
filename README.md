![Anishka Sharma — AI/ML Developer · Data Science · Deep Learning · Software Development](./banner.png)

[Projects](#selected-projects) · [AudioCloud](#inside-audiocloud) · [Experiment notes](#experiment-notes) · [Toolkit](#toolkit) · [Email me](mailto:anshika040505@gmail.com)

I’m **Anishka Sharma**, a final-year B.Tech student in Computer Science and Engineering (AI & ML) at Shri Vishwakarma Skill University, graduating in 2027. I enjoy taking a question from a SQL query or a model experiment all the way to a working application.

**Open to internships and entry-level roles in Delhi NCR** in AI/ML, data science, analytics and software development.

## Selected projects

| Project | What I built |
| --- | --- |
| [**AudioCloud**](https://github.com/AnshikaCreator/AudioCloud) | **Speech AI & full-stack development** · A workspace for searching transcripts, reviewing who spoke when and exporting a speaker’s turns. |
| [Restaurant Intelligence](https://github.com/AnshikaCreator/Restaurant-Intelligence-ML) | **Data science** · Rating prediction, restaurant recommendations and cuisine classification from my Cognifyz internship. |
| [MolecuNet](https://github.com/AnshikaCreator/MolecuNet) | **Graph learning** · A molecular property prediction pipeline that represents atoms and bonds as graphs using RDKit and PyTorch Geometric. |
| [CattleVision AI](https://github.com/AnshikaCreator/CattleVision-AI) | **Computer vision** · A Flask app for exploring the seven output scores of a MobileNetV2 image classifier. |
| [SQL Practice](https://github.com/AnshikaCreator/SQL-Practice-and-Projects) | **Databases** · A collection of SQL exercises, queries and datasets. |

## Inside AudioCloud

**Public repository · In active development** · [Explore the code](https://github.com/AnshikaCreator/AudioCloud)

I built AudioCloud to make recorded conversations easier to review. Follow the transcript alongside the waveform, rename speakers, or export a transcript as TXT or SRT. Audio Lab lets you trim a recording, adjust playback speed and reduce background noise.

The React interface connects to a FastAPI backend. Faster-Whisper generates word timestamps, and the speaker analysis pipeline uses pyannote.audio and SpeechBrain to group speech segments by speaker.

<details>
<summary><strong>Why did three seconds of speech take 17 seconds to play?</strong></summary>

In one test recording, the second speaker spoke for only three seconds. Muting the first speaker kept every timestamp intact but left 14 seconds of silence. AudioCloud now offers two WAV exports.

- **Speech Only** joins the selected speaker’s turns and skips the gaps.
- **Preserve Timeline** keeps the original timing so the audio stays aligned with the transcript.

Both modes use time ranges from the original recording. If two people speak at once, both voices may still be audible.

[See the extraction logic](https://github.com/AnshikaCreator/AudioCloud/blob/main/backend/services/speaker_isolation.py) · [See how both modes are tested](https://github.com/AnshikaCreator/AudioCloud/blob/main/backend/test_local.py)

</details>

## Experiment notes

<details>
<summary><strong>Restaurant ratings · Why I questioned a lower prediction error</strong></summary>

On 1,481 rated test listings, a decision tree using latitude, longitude, price range and votes achieved **0.365 stars RMSE**, compared with **0.556** for a baseline that predicted the training mean.

Adding rating colour and text reduced the error to **0.199**. Both fields gave away the rating band, so the four-feature model gave a more realistic estimate of performance.

[Read the evaluation code](https://github.com/AnshikaCreator/Restaurant-Intelligence-ML/blob/main/evaluate.py) · [Compare all six runs](https://github.com/AnshikaCreator/Restaurant-Intelligence-ML/blob/main/results/ratings.csv)

</details>

<details>
<summary><strong>CattleVision · Why every image returned “uncertain”</strong></summary>

The saved model already applied softmax. Applying it again capped the highest possible score at about **31%**, below the app’s **55%** threshold. The revised demo reads the model output directly.

The original training label order is unverified, so the app displays scores by index. The smoke test checks the upload route and model output shape. Measuring accuracy still requires labelled test images.

[View the smoke test](https://github.com/AnshikaCreator/CattleVision-AI/blob/main/smoke_test.py)

</details>

## Toolkit

- **Data & analytics** · Python, SQL, PostgreSQL, pandas, NumPy, Matplotlib, scikit-learn
- **Deep learning & graph models** · PyTorch, PyTorch Geometric, TensorFlow, Keras, RDKit
- **Speech & audio** · faster-whisper, pyannote.audio, SpeechBrain, librosa, FFmpeg
- **Software development** · FastAPI, Flask, React, TypeScript, Streamlit, Git

[Get in touch](mailto:anshika040505@gmail.com) · [All repositories](https://github.com/AnshikaCreator?tab=repositories)






[Get in touch](mailto:anshika040505@gmail.com) · [All repositories](https://github.com/AnshikaCreator?tab=repositories)
