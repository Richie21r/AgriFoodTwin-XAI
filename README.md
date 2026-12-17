# 🌱 AgriFoodTwin-XAI
### An Explainable AI Digital Twin for Multi-Objective Optimization of Food Production, Resource Consumption, and Post-Harvest Waste

<p align="center">

**Explainable AI | Agricultural Digital Twins | Machine Learning | Multi-Objective Optimization**

</p>

## 📌 Overview

AgriFoodTwin-XAI is an explainable Artificial Intelligence (XAI)-enabled computational digital twin designed to investigate the trade-offs between agricultural production, water consumption, fertilizer-resource utilization, and post-harvest waste.

The framework integrates historical agricultural data, machine learning-based production prediction, explainable AI techniques, scenario modelling, and multi-objective optimization to support data-driven agricultural decision-making.

The research focuses on groundnut production in Tamil Nadu, India, using district-level agricultural observations and computational what-if scenarios.

Unlike conventional crop prediction systems that primarily focus on maximizing production, AgriFoodTwin-XAI explores multiple competing objectives to identify alternative production scenarios and their associated resource requirements.

## 🎯 Research Objectives

- Develop a computational digital twin for agricultural production analysis.
- Predict district-level agricultural production using machine learning.
- Compare machine learning models against transparent historical baselines.
- Interpret model predictions using Explainable AI techniques.
- Model water, fertilizer-resource and post-harvest loss scenarios.
- Apply NSGA-II for multi-objective optimization.
- Investigate trade-offs between food production and resource consumption.
- Evaluate optimization sensitivity and objective ablation.

## 🏗️ System Architecture

The framework consists of five interconnected layers:

1. **Data Layer:** Historical district-level agricultural observations and derived production features.
2. **Prediction Layer:** Machine learning models for agricultural production estimation.
3. **Explainable AI Layer:** Feature attribution and interpretation using SHAP and permutation importance.
4. **Digital Twin Core:** Scenario-based simulation of agricultural production and resource requirements.
5. **Optimization Layer:** NSGA-II-based multi-objective optimization to identify Pareto-optimal alternatives.

### System Workflow

```text
Historical Agricultural Data
            |
            v
     Data Processing
            |
            v
  Machine Learning Models
            |
            v
   Production Prediction
            |
            +----------> Explainable AI
            |             (SHAP / Permutation
            |              Importance)
            v
    Digital Twin Core
            |
            v
     Scenario Modelling
            |
            v
     NSGA-II Optimizer
            |
            v
      Pareto Solutions
            |
            v
 Multi-Objective Decision Support
```

## ⚙️ Core Components

### 1. Agricultural Production Prediction

The predictive component evaluates multiple regression algorithms:

- Ridge Regression
- Random Forest Regressor
- Extra Trees Regressor
- Histogram-Based Gradient Boosting

The models are compared against two transparent baselines:

- Previous-production persistence.
- Current cultivated area multiplied by previous observed yield.

### 2. Explainable Artificial Intelligence

The framework incorporates:

- **SHAP:** Explains the contribution of input features to model predictions.
- **Permutation Importance:** Evaluates the predictive contribution of individual features.
- **Feature Ablation:** Investigates the effect of removing individual predictive features.

These techniques help interpret the model's behaviour and identify influential agricultural variables.

### 3. Digital Twin and Scenario Modelling

The computational twin represents agricultural production under different decision scenarios.

The decision variables include:

| Variable | Description |
|---|---|
| Area factor | Changes cultivated area |
| Water factor | Represents water availability and water-use scenarios |
| Fertilizer factor | Represents fertilizer-resource intensity |
| Post-harvest control | Represents potential reduction in post-harvest losses |

The scenario models transform predicted production into alternative resource and food-output estimates.

### 4. Multi-Objective Optimization

NSGA-II is used to explore competing agricultural objectives.

The four objectives are:

1. Maximize marketable food production.
2. Minimize water consumption.
3. Minimize fertilizer-resource utilization.
4. Minimize post-harvest waste.

The optimizer generates Pareto-optimal alternatives rather than relying on a single weighted objective.

## 📊 Experimental Results

### Multi-Year Predictive Evaluation

The manuscript reports a district-level agricultural panel covering 1997–98 to 2021–22, with 2022–23 excluded.

| Dataset characteristic | Value |
|---|---:|
| District-year observations | 750 |
| District labels | 43 |
| Historical period | 1997–98 to 2021–22 |
| Forward-time test years | 2018–19 to 2021–22 |
| Pooled test predictions | 126 |

### Model Performance

Reported forward-time predictive results:

| Model | R² | MAE (tonnes) | RMSE (tonnes) |
|---|---:|---:|---:|
| Extra Trees | 0.902 | 6,573 | 12,498 |
| Area × Previous Yield | 0.919 | 6,591 | 11,362 |
| Random Forest | 0.909 | 6,604 | 12,031 |
| Previous Production | 0.904 | 7,460 | 12,340 |
| HistGradientBoosting | 0.894 | 6,972 | 13,004 |
| Ridge | 0.904 | 7,980 | 12,354 |

Extra Trees achieved the lowest MAE among the fitted machine learning models. However, the transparent area × previous-yield baseline achieved better R² and RMSE, demonstrating the importance of evaluating machine learning models against simple predictive baselines.

### Feature Importance

The manuscript identifies the following influential predictive features:

- Cultivated area
- Previous production
- Previous yield
- Lag interval between observations

Cultivated area was the strongest individual predictor in the reported feature-ablation experiment.

### Multi-Objective Optimization Results

The manuscript reports the following balanced scenario against its baseline:

| Objective | Change |
|---|---:|
| Marketable food production | -20.81% |
| Water consumption | -21.23% |
| Fertilizer-resource index | -15.81% |
| Post-harvest waste | -60.60% |

These are model-based scenario results, not measured field improvements. The reductions depend on the response assumptions and optimization bounds.

## 🧪 Experimental Notebooks

The repository contains three Google Colab notebooks.

| Notebook | Purpose |
|---|---|
| `AgriFoodTwin_XAI_MultiYear_Rebuild_Colab.ipynb` | Multi-year dataset reconstruction, predictive modelling and evaluation |
| `AgriFoodTwin_XAI_MultiYear_Baselines_Ablation_Colab.ipynb` | Baseline comparison and predictive feature ablation |
| `AgriFoodTwin_XAI_V2_2_MultiSeed_Objective_Ablation_Colab.ipynb` | Updated experimental pipeline, repeated evaluation and multi-objective ablation |

The notebooks represent distinct experimental tracks and should not be interpreted as one identical evaluation pipeline.

## 🛠️ Technologies and Tools

- **Programming:** Python
- **Data Processing:** NumPy, Pandas
- **Machine Learning:** Scikit-learn
- **Explainable AI:** SHAP, Permutation Importance
- **Optimization:** NSGA-II
- **Visualization:** Matplotlib
- **Geospatial Utilities:** GeoPy
- **Weather Data:** NASA POWER API
- **Research Environment:** Google Colab
- **Documentation:** Microsoft Word, Jupyter Notebook

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Richie21r/AgriFoodTwin-XAI.git
```

### 2. Navigate to the repository

```bash
cd AgriFoodTwin-XAI
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the notebooks

The experimental notebooks are designed for Google Colab.

1. Open the required notebook.
2. Upload or provide the required agricultural dataset and supporting source files.
3. Execute the notebook cells sequentially.
4. Review generated evaluation metrics, figures and experimental outputs.

**Note:** The notebooks use Google Colab-specific file upload functionality. A local Jupyter environment may require adapting those upload cells.

## 📚 Dataset and Data Sources

The research uses agricultural statistics from the Government of Tamil Nadu Department of Economics and Statistics.

Additional parameterization references include:

- NASA POWER for meteorological data.
- Food and Agriculture Organization (FAO) crop-water response literature.
- Agricultural post-harvest loss studies and ICAR-CIAE benchmarks.

Official data source:

https://www.des.tn.gov.in/

Dataset provenance and crop-category verification should be checked against the original source files before treating all historical records as independently verified groundnut observations.

## 🔬 Research Contributions

The project investigates the integration of:

- Multi-year agricultural production modelling.
- Transparent predictive baselines.
- Explainable machine learning.
- Scenario-refreshable agricultural digital twins.
- Four-objective Pareto optimization.
- Feature and objective ablation.
- Sensitivity and uncertainty analysis.

The framework provides a computational approach to studying agricultural production and resource trade-offs.

## ⚠️ Limitations

- The digital twin is computational and scenario-refreshable, not continuously synchronized with a physical farm.
- Historical observations are annual and district-level.
- District boundaries and administrative labels vary across historical periods.
- Water, fertilizer and post-harvest response functions are model-based and require field calibration.
- Predictive feature importance does not establish causal relationships.
- Optimization outputs represent counterfactual scenarios rather than measured agricultural outcomes.

The framework is intended for research and decision-support exploration, not direct agronomic prescriptions.

## 🌍 Sustainable Development Goals

**SDG 2 – Zero Hunger**

Supporting research into food production and agricultural productivity.

**SDG 6 – Clean Water and Sanitation**

Investigating agricultural water consumption and resource efficiency.

**SDG 12 – Responsible Consumption and Production**

Exploring post-harvest waste reduction and resource optimization.

## 👨‍💻 Authors

**Arshed Ayoob P P**  
School of Computer Science and Engineering  
Vellore Institute of Technology, Vellore, India

**Yoganand S**  
Centre for Artificial Intelligence and Research (CFAIR)  
Vellore Institute of Technology, Vellore, India

**Arun Pandian J**  
Centre for Artificial Intelligence and Research (CFAIR)  
Vellore Institute of Technology, Vellore, India

## 📄 Publication

**AgriFoodTwin-XAI: An Explainable AI Digital Twin for Multi-Objective Optimization of Food Production, Resource Consumption, and Post-Harvest Waste**

*AgriFoodTwin-XAI — Explainable intelligence for sustainable agricultural decision support.*
