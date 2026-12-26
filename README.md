# Logistic Regression — Student Placement Prediction
A machine learning project that builds and evaluates a Logistic Regression model in Google Colab to predict student placement outcomes (`placement_status`) based on academic and lifestyle factors.

## Repository Contents
- `Logistic_Regression.ipynb` — Google Colab notebook containing data loading, preprocessing, exploratory analysis, model training, and evaluation.
- `student_dataset_10000_rows.csv` — Dataset containing 10,000 student records across 8 features.

## Dataset Features
- `study_hours` — Daily study hours
- `attendance` — Attendance percentage
- `sleep_hours` — Daily sleep duration
- `internet_usage` — Daily internet usage hours
- `assignments_completed` — Number of completed assignments
- `previous_score` — Prior academic score
- `exam_score` — Current exam score
- `placement_status` — Target variable (`Placed` / `Not Placed`)

## Tools & Libraries
- **Python 3** (Google Colab)
- **Pandas** & **NumPy** — Data manipulation and numerical computing
- **Matplotlib** & **Seaborn** — Data visualization
- **Scikit-learn** — Train-test split, Logistic Regression modeling, and evaluation metrics

## Key Steps Performed
1. **Data Loading & Inspection** — Loaded `student_dataset_10000_rows.csv` and inspected dataset dimensions (`10000 × 8`) and sample records.
2. **Preprocessing & Encoding** — Prepared features and encoded the target variable (`placement_status`).
3. **Model Training** — Split the data into training and testing sets and trained a Logistic Regression classifier.
4. **Evaluation** — Evaluated model performance using accuracy, confusion matrix, and classification metrics.

## How to Run
1. Open `Logistic_Regression.ipynb` using the **Open in Colab** badge.
2. Upload `student_dataset_10000_rows.csv` when prompted by the file upload cell.
3. Run all cells sequentially (`Runtime → Run all`).
