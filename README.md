 # Resume Category Prediction App

A machine learning web application that predicts the category of a resume based on its content. The application allows users to upload resumes in PDF or DOCX format and instantly classifies them into the most suitable job category.

---

## Features

- Upload PDF or DOCX resumes
- Extracts text automatically
- Cleans and preprocesses resume content
- Predicts the resume category using a trained ML model
- Simple and user-friendly Streamlit interface

---

## Tech Stack

- Python
- Streamlit
- Scikit-learn
- Pandas
- NumPy
- Pickle
- PyPDF2
- python-docx

---

## Project Structure

```
Resume-Category-Prediction-App/
│
├── app.py
├── clf.pkl
├── tfidf.pkl
├── encoder.pkl
├── ResumeScreening.ipynb
├── README.md
└── requirements.txt
```

---

## Dataset

The project uses a resume dataset containing resumes from different job domains. The text is cleaned, transformed using TF-IDF Vectorization, and used to train the classification model.

---

## Workflow

1. Upload a resume.
2. Extract text from the file.
3. Preprocess the text.
4. Convert text into TF-IDF features.
5. Predict the resume category.
6. Display the predicted category.



## Future Improvements

- Display prediction confidence score
- Recommend relevant job roles
- Support more resume formats
- Improve model accuracy using deep learning
- Deploy the application online

