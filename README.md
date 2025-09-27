# Crime Prediction & IPC Section Predictor

A machine learning-powered web application that predicts Indian Penal Code (IPC) sections and legal punishments based on crime characteristics. This project uses supervised learning algorithms to assist law enforcement, legal professionals, and policymakers with data-driven insights.

## 🎯 Project Overview

This system analyzes crime details including category, severity, weapon usage, and offender history to predict the appropriate IPC section and corresponding legal punishment. The project is built using Flask for the web interface and scikit-learn for machine learning models.

## 🚀 Features

- **Crime Prediction**: Predicts IPC sections based on crime characteristics
- **Interactive Web Interface**: User-friendly form for inputting crime details
- **Multiple ML Models**: Trained and evaluated using various algorithms
- **Real-time Predictions**: Instant results through Flask web application
- **Comprehensive Analysis**: Includes data preprocessing, model training, and evaluation

## 📊 Supported Crime Categories

- **Theft** → IPC 379 (Up to 3 years imprisonment)
- **Murder** → IPC 302 (Life imprisonment)
- **Assault** → IPC 324 (Up to 3 years imprisonment)
- **Fraud** → IPC 420 (Up to 7 years imprisonment)

## 🛠️ Tech Stack

- **Backend**: Flask (Python web framework)
- **Machine Learning**: scikit-learn, pandas, numpy
- **Frontend**: HTML5, CSS3, Bootstrap 5
- **Model Persistence**: joblib
- **Data Processing**: pandas, numpy
- **Visualization**: matplotlib, seaborn (in notebooks)

## 📁 Project Structure

```
Crime_prediction/
├── App/
│   ├── app.py                      # Main Flask application
│   ├── model/
│   │   ├── model.pkl              # Trained Random Forest model
│   │   └── label_encoder.pkl      # Label encoder for target variables
│   ├── templates/
│   │   └── index.html             # Web interface template
│   ├── static/
│   │   ├── style.css              # Custom CSS styles
│   │   ├── javascript.js          # Client-side JavaScript
│   │   └── ipc.jpg               # Hero section image
│   └── routes/
│       └── _init_.py              # Route initialization
├── Data/
│   ├── dataset.csv                # Raw generated dataset
│   ├── preprocessed_crime_dataset.csv  # Processed dataset
│   ├── raw.py                     # Dataset generation script
│   └── your_dataset.*             # Alternative data formats
├── Training/
│   ├── training_notebook.ipynb    # Model training experiments
│   └── preprocess_data.ipynb      # Data preprocessing pipeline
├── Evaluation/
│   ├── evaluation_and_tuning.ipynb    # Model evaluation & hyperparameter tuning
│   └── best_model_saving.ipynb        # Final model selection and saving
├── requirements.txt               # Python dependencies
├── dir.py                        # Project structure generator
└── README.md                     # Project documentation
```

## 🔧 Installation & Setup

### Prerequisites
- Python 3.7 or higher
- pip package manager

### Installation Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/akshaykumar9510/Crime_prediction.git
   cd Crime_prediction
   ```

2. **Create virtual environment** (recommended)
   ```bash
   python -m venv crime_env
   crime_env\Scripts\activate  # Windows
   # source crime_env/bin/activate  # Linux/Mac
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the application**
   ```bash
   cd App
   python app.py
   ```

5. **Access the application**
   Open your browser and navigate to `http://localhost:5000`

## 📋 Usage

### Web Interface
1. Open the application in your browser
2. Fill in the crime details form:
   - **Crime Category**: Select from Theft, Murder, Assault, or Fraud
   - **Crime Severity Level**: Choose Minor, Moderate, or Severe
   - **Use of Weapon**: Yes (1) or No (0)
   - **Repeat Offender**: Yes (1) or No (0)
   - **Severity Weapon Flag**: Combined severity and weapon indicator
3. Click "Predict" to get the IPC section and punishment prediction

### Model Training
To retrain the models with new data:

1. **Generate/Update Dataset**
   ```bash
   cd Data
   python raw.py
   ```

2. **Preprocess Data**
   Open `Training/preprocess_data.ipynb` in Jupyter and run all cells

3. **Train Models**
   Open `Training/training_notebook.ipynb` and execute the training pipeline

4. **Evaluate and Save Best Model**
   Run `Evaluation/evaluation_and_tuning.ipynb` and `Evaluation/best_model_saving.ipynb`

## 🧠 Machine Learning Pipeline

### Data Generation
- Synthetic dataset with 3000 samples
- Balanced distribution across crime categories
- Features: Crime category, severity, weapon use, repeat offender status

### Preprocessing
- Label encoding for categorical variables
- Feature engineering (severity-weapon interaction)
- Data cleaning and validation

### Model Training
The system evaluates multiple algorithms:
- **Logistic Regression**
- **Support Vector Machine (SVM)**
- **Random Forest** (Best performing)
- **AdaBoost**
- **Gradient Boosting**

### Model Selection
Random Forest was selected as the final model based on:
- Highest accuracy score
- Good generalization capability
- Robust handling of categorical features

## 📈 Model Performance

The Random Forest model achieves optimal performance with the following characteristics:
- **Accuracy**: High prediction accuracy on test data
- **Robustness**: Handles various crime combinations effectively
- **Interpretability**: Feature importance provides insights into decision factors

## 🔍 Input Parameters

| Parameter | Description | Values |
|-----------|-------------|---------|
| Crime Category | Type of crime committed | 0=Theft, 1=Murder, 2=Assault, 3=Fraud |
| Crime Severity Level | Severity of the offense | 0=Minor, 1=Moderate, 2=Severe |
| Use of Weapon | Whether weapon was involved | 0=No, 1=Yes |
| Repeat Offender | Offender's criminal history | 0=No, 1=Yes |
| Severity Weapon Flag | Combined severity-weapon indicator | 0=No, 1=Yes |

## 🎨 Frontend Features

- **Responsive Design**: Bootstrap-based responsive layout
- **Interactive Form**: User-friendly input validation
- **Real-time Results**: Instant prediction display
- **Input Guidance**: Helpful explanations for each parameter
- **Professional UI**: Clean, modern interface design

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push to the branch (`git push origin feature/improvement`)
5. Create a Pull Request

## 📝 Dependencies

```
flask>=2.0.0
scikit-learn>=1.0.0
numpy>=1.21.0
pandas>=1.3.0
joblib>=1.1.0
```

## ⚖️ Legal Disclaimer

This tool is for educational and research purposes only. Predictions should not be used as the sole basis for legal decisions. Always consult with legal professionals and refer to actual legal statutes and precedents.

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👥 Author

**Akshay Kumar**
- GitHub: [@akshaykumar9510](https://github.com/akshaykumar9510)

## 🙏 Acknowledgments

- Indian Penal Code sections and legal framework
- scikit-learn community for machine learning tools
- Flask framework for web development
- Bootstrap for responsive design components

---

**Note**: This is a demonstration project for educational purposes. The dataset is synthetically generated and may not reflect real-world crime patterns accurately.