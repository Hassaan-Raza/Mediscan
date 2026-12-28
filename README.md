# MediScan

Upload an X-ray, MRI, CT scan or medical report. MediScan explains what it sees in plain language, draws a body map of the affected area, and makes short videos of exercises that may help.

I built it together with my brother, and it was presented at a Google event in Malaysia.

> **This is a demo, not a medical device.** The AI can be wrong. Always see a qualified doctor before acting on anything it says.

## How it works

1. **Upload:** PNG, JPG, WEBP or PDF. You can add context such as age, symptoms and medical history.
2. **Analysis:** a Gemini vision model reads the file and answers in a fixed JSON format: possible diagnosis, confidence, severity, urgency, affected regions, findings and recommendations.
3. **Body map:** a Gemini image model draws the body with the affected regions marked.
4. **Exercise videos:** Veo 3.1 makes a short video for each of up to four exercises.

The whole app is one Streamlit file, `mediscan_gemini.py`.

## Run it

```bash
git clone https://github.com/Hassaan-Raza/Mediscan
cd Mediscan
pip install streamlit -r requirements.txt
streamlit run mediscan_gemini.py
```

You need your own Gemini API key. Put it in `.streamlit/secrets.toml`:

```toml
GEMINI_API_KEY = "your-key"
```

## Limits

- This repo has no test on a labelled medical dataset, so there is no accuracy number.
- The confidence value comes from the model itself. It is not a measured probability.
