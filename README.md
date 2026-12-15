# Speaking Chichewa with AI

A voice chat app that talks with you in Chichewa. Each turn runs three models in a loop:

1. **Listen**: speech-to-text with [`dmatekenya/whisper-large-v3-chichewa`](https://huggingface.co/dmatekenya/whisper-large-v3-chichewa)
2. **Think**: Claude writes a short reply in Chichewa
3. **Speak**: text-to-speech with [`facebook/mms-tts-nya`](https://huggingface.co/facebook/mms-tts-nya) (non-commercial licence)

## Step 1: test speech in Colab (free GPU)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MekiSamuel/speaking-chichewa-with-ai/blob/main/notebooks/chichewa_speech_test.ipynb)

1. Click the badge above. Because this repository is private, Colab will ask you to authorize GitHub and tick **Include private repos**.
2. Choose **Runtime > Change runtime type > T4 GPU**.
3. Run the cells top to bottom: record or upload clips, read the transcripts, and listen to the voice test.
4. Save the results back with **File > Save a copy in GitHub** (to this repo, `notebooks/chichewa_speech_test.ipynb`).

## Roadmap

- [ ] Speech-to-text works well on real Chichewa (try CLEAR Global models if not)
- [ ] Voice sounds natural
- [ ] Chichewa personality prompt for Claude
- [ ] Glue into one app with a Gradio web page
- [ ] WhatsApp voice-note bot
