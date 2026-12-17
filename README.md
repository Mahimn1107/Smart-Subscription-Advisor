# SUBSIGHT | Smart Subscription Advisor

A Python-based decision-support application that uses **Mamdani Fuzzy Logic** to help users understand, evaluate, and manage their recurring subscription expenses.

SUBSIGHT compares fuzzy logic recommendations with a traditional weighted-score approach to support better subscription decisions.

## Project Highlights

- Analyze recurring subscription expenses.
- Evaluate subscription value using fuzzy logic.
- Compare fuzzy recommendations with a baseline scoring model.
- Estimate potential savings.
- Explore different subscription scenarios.
- View interactive results through a Streamlit dashboard.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming |
| Streamlit | Interactive web application |
| Scikit-Fuzzy | Fuzzy inference system |
| Pandas | Data handling |
| NumPy | Numerical calculations |
| Plotly | Interactive visualizations |
| Pytest | Automated testing |

## How It Works

The application evaluates subscription information using factors such as:

- Monthly-equivalent cost
- Usage frequency
- Subscription importance
- Availability of cheaper alternatives
- Cancellation fees

The Mamdani Fuzzy Logic system processes these inputs through membership functions and fuzzy rules. Centroid defuzzification produces a retention suitability score.

The application also calculates a traditional weighted-score baseline for comparison.

## Available Recommendations

| Recommendation | Meaning |
|---|---|
| Keep | Continue the subscription |
| Review | Reconsider its usefulness |
| Downgrade | Explore a cheaper plan |
| Cancel | Consider ending the subscription |

## Experimental Results

The application was evaluated using 20 predefined test scenarios.

| Evaluation Metric | Result |
|---|---:|
| Fuzzy Logic Agreement | 80% |
| Baseline Agreement | 75% |
| Agreement Between Both Methods | 85% |
| Automated Tests Passed | 20/20 |

*These results represent agreement with predefined design expectations, not real-world predictive accuracy. The sample subscription data is fictional.*

## Project Structure

```text
Smart-Subscription-Advisor/
│
├── app.py
├── baseline.py
├── data_manager.py
├── fuzzy_engine.py
├── generate_dataset.py
├── savings.py
├── test_decision_system.py
│
├── data/
│   ├── subscriptions.csv
│   └── test_scenarios.csv
│
├── requirements.txt
├── requirements-lock.txt
└── README.md
```

## Installation & Setup

**1. Clone the repository**

```bash
git clone https://github.com/Mahimn1107/Smart-Subscription-Advisor.git
cd Smart-Subscription-Advisor
```

**2. Create a virtual environment**

```bash
python -m venv .venv
```

**3. Activate the environment**

macOS:

```bash
source .venv/bin/activate
```

Windows:

```bash
.venv\Scripts\activate
```

**4. Install dependencies**

```bash
pip install -r requirements.txt
```

**5. Run the application**

```bash
streamlit run app.py
```

## Run Tests

```bash
python -m pytest test_decision_system.py -v
```

## Limitations

- Uses fictional sample subscription data.
- Fuzzy rules and weights are based on initial design choices.
- Savings estimates depend on the provided inputs.
- Recommendations are decision-support suggestions, not automatic financial actions.

## Author

**Mahimn Trivedi**

B.Tech – Computer Science Engineering (AI & ML)  
Adani University

**GitHub:** [Mahimn1107](https://github.com/Mahimn1107)

## Academic Information

- **Project:** Smart Subscription Decision Advisor Using Fuzzy Logic
- **Application:** SUBSIGHT
- **Course:** Soft Computing
- **Program:** B.Tech CSE (AI/ML)
- **University:** Adani University

---

**Repository:** [Smart Subscription Advisor](https://github.com/Mahimn1107/Smart-Subscription-Advisor)