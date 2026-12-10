# TIRANA/41

### Find the place. Know the value.

A property-intelligence platform for Tirana designed to make discovering, understanding, and comparing properties easier.

WATCH AT :https://www.youtube.com/watch?v=PHXMBGZ17pw

`Tirana · 41° N`

> **Collaborative project**  
> My contribution: **Front-End Development · UI/UX · Product Identity · Final Integration**
>
> **Data preprocessing and machine-learning model development were handled by other project contributors.**

---

## ✦ What It Does

TIRANA/41 brings property discovery and decision-making tools together in one platform.

Users can:

- Browse and filter property listings
- View detailed property information and photography
- See estimated property values and deal classifications
- Explore properties through an interactive Tirana map
- View market data and analytics
- Save properties and compare different options
- Use buyer-focused tools such as a mortgage calculator
- Interact with an AI assistant for property-related questions

The goal is to go beyond a traditional listings website and help users better understand the properties they are considering.

---

## ✦ My Contribution

My main responsibility in **TIRANA/41** was designing and developing the final user experience.

I focused on transforming the project into a platform that feels **modern, reliable, intuitive, and genuinely usable** — not simply a functional website.

My work included:

- Designing and integrating the final responsive interface
- Creating the **TIRANA/41** name and visual identity
- Redesigning navigation and overall user flow
- Developing the presentation of property listings and detail pages
- Creating the experience around saved properties and comparisons
- Integrating maps and market information into the interface
- Adding buyer-focused experiences such as the mortgage calculator
- Integrating the AI assistant into the wider user experience
- Introducing culturally relevant visual elements
- Bringing the project's different features together into one consistent platform

The goal wasn't simply to make the website look better.

### **It was to make it feel like a real product.**

I wanted users to move naturally from discovering a property to understanding it, comparing it, and making a more informed decision.

---

## ✦ Why TIRANA/41?

I created the name **TIRANA/41** to give the platform an identity connected directly to the city.

**TIRANA** — the city and community the platform is designed around.

**41** — a reference to Tirana's approximate latitude, **41° N**.

**/** — a digital detail that gives the identity a modern, technology-driven character.

Together, the name sits somewhere between a **place, a coordinate, and a digital product**.

---

## ✦ Designing for Community

For the sign-in experience, I chose imagery featuring **women in traditional Albanian clothing**.

The choice was intentional. I wanted creating an account to feel less like entering another website and more like **joining a local community**.

It connects the modern interface with Albanian culture and gives TIRANA/41 a stronger sense of place and identity.

---

## ✦ Tech Stack

### My Main Focus
`HTML` · `CSS` · `JavaScript` · `Jinja` · `Flask`

### Project Technologies
`Python` · `pandas` · `scikit-learn` · `joblib` · `Leaflet` · `Chart.js` · `Google Gemini`

> TIRANA/41 was developed collaboratively. My primary responsibility was the front-end, UI/UX, product identity, and final website integration. Data preprocessing and machine-learning model development were handled by other contributors.

---

## ✦ Run Locally

Requires **Python 3.10+**. For first-time setup on Windows (WSL) or macOS, see the [setup guide](SETUP.md). If you encounter installation or startup errors, see [troubleshooting](TROUBLESHOOTING.md).

### 1. Clone the repository

```bash
git clone https://github.com/elonaelon000/tirana-deal-finder.git
cd tirana-deal-finder
```

### 2. Create and activate a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure the AI assistant (optional)

```bash
cp .env.example .env
```

Add your own Gemini API key to `.env`:

```text
GEMINI_API_KEY=your_api_key_here
```

The listings and analytics features work without an API key. The AI chat assistant requires a Gemini key. Keep your real key in the local `.env` file, which is ignored by Git. Never put it in `.env.example`, a notebook, or a commit.

### 5. Prepare the data and model

The project includes preprocessing and model-training components developed by other contributors. Run the included smoke test to generate the files required by the application:

```bash
python tests/smoke_test.py
```

The smoke test validates the preprocessing output, evaluates the model on a held-out split, trains and saves the final model, reloads it, and checks sample predictions and deal scores. It prints PASS/FAIL counts and exits with a nonzero status if any check fails. Resolve failures before starting the website. Its metrics are a local evaluation, not a guarantee of real-world property valuation accuracy.

### 6. Start the website

```bash
python -m app.app
```

Then open:

```text
http://localhost:5000
```

---

## ✦ My Design Approach

I designed TIRANA/41 around three principles:

**Clarity** — important information should be easy to find and understand.

**Consistency** — listings, maps, tools, and other features should feel like parts of the same platform.

**Identity** — the experience should feel connected to Tirana rather than like a generic real-estate template.

This project strengthened my interest in front-end development because it showed me that good front-end work goes beyond visual styling. It is also about **navigation, interaction, usability, information hierarchy, and product identity**.

---

### Built for Tirana. Designed around people.
