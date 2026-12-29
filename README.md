# AVEMI | A voice assistant for a simulated car

**What happens when a voice assistant misreads your mood?** I built AVEMI to explore how a car assistant could adjust its replies to the way you sound while still following your instructions.

In the simulator, you can speak or type to check fuel levels, change the cabin temperature, play music or ask about a journey. Speech recognition, conversation and voice playback run on the same computer.

![AVEMI dashboard with simulated car controls and the voice assistant](assets/avemi-dashboard.png)

*The dashboard shows the state of the simulated car alongside the conversation. This is a University of Birmingham MSc research prototype.*

## What a driver can try

| Example request | What happens |
| --- | --- |
| “Play some music.” | In emotion-aware mode, the assistant can use the tone of your voice to help choose a music category. |
| “Set the temperature to 22 degrees.” | The simulator applies a fixed rule to the temperature setting. A change in tone cannot override the requested setting. |
| “How much fuel is left?” | The assistant reads the fuel level from the simulated car. |

These examples illustrate the design. The prototype has no connection to a real car.

## What I learned

I compared two versions of the same assistant. One used the words alone for conversation. The other also received an estimate of the speaker’s emotion. This changed some replies and music choices. Whether drivers prefer those changes remains an open question.

| Test | Result | What it tells us |
| --- | --- | --- |
| Recognising supported vehicle requests | **19 of 19** | The assistant identified the intended action in each of these test cases. |
| Handling unsupported operations | **2 of 2** | The assistant declined both requests it could not perform. |
| Estimating emotion from speech | **52.17% accuracy** | On 738 recordings from people excluded from training, the model identified the labelled emotion just over half the time. |

The difference between those results shaped the design. An uncertain estimate can inform a conversational reply. Explicit commands follow separate rules. The interaction tests covered 31 predefined cases in total, with no road testing or formal user study.

## How it works

1. **Listen.** Speech recognition turns a recording into words. A separate model estimates the tone of the voice.
2. **Choose a response.** A local language model handles conversation. For supported vehicle requests, the simulator checks its own settings and applies the relevant rule.
3. **Respond.** The dashboard displays the result and the assistant can read it aloud.

<details>
<summary><strong>Technical notes, model evaluation and architecture</strong></summary>

## Highlights

- Fully local conversational AI using **Qwen3 4B through Ollama**
- **Baseline** and **Emotion-Aware** operating modes for comparison
- Voice input using **Faster-Whisper**
- Voice output using **Piper TTS**
- Six-class speech emotion recognition using a **CNN trained on CREMA-D**
- Log-Mel spectrogram acoustic features
- Deterministic handling of supported vehicle actions and state queries
- Simulated climate, music, navigation and vehicle-state functionality
- Streamlit dashboard with an animated AVEMI HUD
- Separation between generative conversation and vehicle-state control

---

## Architecture

AVEMI separates the system into three principal pathways:

1. **Acoustic pathway** — recorded speech is converted to a standard audio representation and analysed by the speech emotion recognition model.
2. **Conversational pathway** — transcribed or typed requests can be processed by Qwen through Ollama, with estimated emotional context supplied in Emotion-Aware mode.
3. **Deterministic vehicle pathway** — supported vehicle actions and state queries are handled by application logic rather than unrestricted LLM generation.

This separation allows emotional context to influence interaction while preventing an estimated emotion from overriding an explicit vehicle command or allowing the LLM to directly control the simulated vehicle state.

The user interface is also separated by responsibility: Python retains Streamlit control flow and state logic, reusable dashboard markup is stored under `src/ui/templates/`, and styling is maintained in `assets/styles.css`.

---

## Emotion-Aware Interaction

AVEMI supports two configurations:

### Baseline

The assistant processes the interaction without supplying the separately estimated speech-emotion state to the conversational adaptation layer.

### Emotion-Aware

The estimated emotional state can influence conversational style and selected context-sensitive behaviour. For example, a generic music request can select a different music category according to the supplied emotional context while retaining the same underlying `play_music` intent.

AVEMI treats emotion predictions as **uncertain contextual information**, not objective measurements of how a user actually feels.

---

## Speech Emotion Recognition

The SER component was trained on **CREMA-D**, which contains 7,442 recordings from 91 actors. The implementation predicts six classes:

- Angry
- Disgust
- Fear
- Happy
- Neutral
- Sad

Audio is represented as fixed-size log-Mel spectrograms and classified using a convolutional neural network.

### Actor-independent split

| Split | Actors | Samples |
| --- | ---: | ---: |
| Training | 73 | 5,967 |
| Validation | 9 | 737 |
| Test | 9 | 738 |

No actor appears across multiple splits.

### Test performance

| Metric | Result |
| --- | ---: |
| Accuracy | **52.17%** |
| Macro F1 | **0.5082** |
| Weighted F1 | **0.5066** |

The results indicate moderate recognition capability rather than production-grade emotion detection. Performance also varies substantially by emotional class. Detailed evaluation outputs are available under `evaluation/ser/`.

---

## Integrated Evaluation

The complete prototype was evaluated using **31 predefined interaction cases**.

- **19/19 tested vehicle-related intents** were correctly identified.
- **2/2 tested unsupported vehicle operations** were correctly rejected.
- Emotion-aware context produced observable changes in selected conversational responses and context-sensitive behaviour.

These figures describe the defined evaluation set only. They are **not evidence of universal reliability, real-vehicle safety, or statistically validated improvements in perceived interaction quality**. The project did not include a formal human-participant study.

---

## Simulated Vehicle Functionality

The prototype maintains state for representative in-vehicle functions including:

- Cabin temperature
- Fuel level
- Music playback and category
- Navigation status
- Destination

Explicit supported operations are routed through deterministic application logic. Open-ended conversation is handled separately by the local language model.

---

</details>

## Technology Stack

- Python
- HTML
- CSS
- Streamlit
- Qwen3 4B
- Ollama
- Faster-Whisper
- Piper TTS
- TensorFlow / Keras
- Librosa
- NumPy
- Pandas
- scikit-learn
- Matplotlib
- SoundFile
- streamlit-mic-recorder
- FFmpeg

---

## Project Structure

```text
AVEMI/
├── app.py
├── requirements.txt
├── README.md
├── assets/
│   ├── avemi-dashboard.png
│   └── styles.css
├── data/
│   ├── crema_metadata.csv
│   ├── emotion_profiles.json
│   └── README.md
├── models/
│   ├── speech_emotion_cnn.keras
│   ├── speech_emotion_config.json
│   └── piper/                     # created locally by setup script
├── src/
│   ├── emotion/
│   ├── intents/
│   ├── llm/
│   ├── speech/
│   ├── ui/
│   │   └── templates/
│   └── vehicle/
├── scripts/
│   ├── setup_piper_voice.py
│   └── ...
└── evaluation/
    └── ser/
```

The raw CREMA-D media files and Piper voice model binaries are intentionally not committed to the repository.

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/HyperSonicSam/AVEMI.git
cd AVEMI
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

On macOS/Linux:

```bash
source .venv/bin/activate
```

### 3. Install Python dependencies

```bash
pip install -r requirements.txt
```

This installs the Piper runtime as well as the Python packages required by AVEMI. The separate Piper voice model is downloaded in the next step.

### 4. Download the Piper voice

AVEMI uses the `en_GB-jenny_dioco-medium` Piper voice. Download and verify it with:

```bash
python scripts/setup_piper_voice.py
```

The script retrieves the model and configuration from the official `rhasspy/piper-voices` repository on Hugging Face, verifies their checksums, and stores them under:

```text
models/piper/
```

The voice files are runtime assets and remain excluded from Git. If you prefer to use another compatible Piper model, set the `PIPER_MODEL_PATH` environment variable to its `.onnx` file.

### 5. Install external components

AVEMI also requires:

- **FFmpeg**, available from the command line
- **Ollama**, running locally with the required Qwen3 4B model

Verify FFmpeg with:

```bash
ffmpeg -version
```

The Jenny voice model card identifies the voice as English (`en_GB`), single-speaker, medium quality, 22.05 kHz, and points to the Jenny TTS dataset for dataset-specific licensing information. Review the upstream model card and dataset licence before redistributing voice files.

---

## Dataset Setup

The raw **CREMA-D** dataset is not redistributed in this repository.

The project uses its `AudioWAV` recordings. Dataset metadata and the fixed actor-independent train/validation/test split are retained in:

```text
data/crema_metadata.csv
```

The local dataset location can be configured using the `CREMA_ROOT` environment variable. See `data/README.md` for the project-specific setup.

---

## Running AVEMI

With the dependencies and local models configured:

```bash
streamlit run app.py
```

The Streamlit interface will then open in the browser.

If voice output is enabled but the Piper model is missing, AVEMI will now show a direct setup instruction telling you to run:

```bash
python scripts/setup_piper_voice.py
```

---

## Evaluating the SER Model

The trained speech emotion recognition model can be evaluated independently with:

```bash
python scripts/evaluate_speech_emotion.py
```

Evaluation outputs are stored under:

```text
evaluation/ser/
```

---

## Scope and Limitations

AVEMI is **multimodal at the interaction level**: it supports text and speech interaction alongside simulated vehicle context. The implemented automatic emotion-recognition component itself is currently **speech-only**; it does not fuse facial, physiological or other affective modalities.

Important limitations include:

- Moderate SER accuracy and class-dependent performance
- Training/evaluation on acted emotional speech rather than natural in-vehicle recordings
- Simulated rather than physical vehicle functionality
- Limited predefined system-level evaluation cases
- No formal human-participant evaluation of perceived empathy or appropriateness

Future work could investigate naturalistic in-vehicle speech, multimodal affect recognition, calibrated uncertainty handling, human evaluation and integration with a driving simulator or appropriately controlled vehicle interface.

---

## Academic Context

AVEMI was developed as an MSc Artificial Intelligence and Machine Learning project at the **University of Birmingham**.

The repository is maintained as a portfolio and research implementation of the prototype. The original academic evaluation and conclusions should be interpreted within the experimental scope and limitations described above.

---

## Author

**Samik Bhatia**

MSc Artificial Intelligence and Machine Learning  
University of Birmingham
