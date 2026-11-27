## Sleep and Stress Analyzer with Sentiment Journal and Weekly Report

A machine learning-based wellness monitoring system that predicts stress levels using sleep patterns and lifestyle data, analyzes emotions through daily journal entries, and generates personalized recommendations and weekly wellness reports.

## About
Sleep and Stress Analyzer with Sentiment Journal and Weekly Report is a project designed to help individuals monitor their sleep patterns, understand their stress levels, and track their emotional well-being. The system uses machine learning techniques, particularly the Random Forest algorithm, to predict stress levels based on user inputs such as age, occupation, sleep duration, sleep quality, and daily physical activity.

Additionally, Natural Language Processing (NLP) techniques using VADER sentiment analysis are implemented to analyze daily journal entries and identify emotional states as Positive, Neutral, or Negative. The system provides personalized wellness recommendations based on the prediction results and generates downloadable weekly wellness reports in PDF format. The application offers a simple and interactive dashboard to support better lifestyle awareness and proactive stress management.

## Features
<!--List the features of the project as shown below-->
- Predicts stress levels using a Random Forest machine learning algorithm.
- Classifies stress into three categories: Low, Medium, and High.
- Analyzes daily journal entries using NLP and VADER sentiment analysis.
- Identifies emotional states as Positive, Neutral, or Negative.
- Provides personalized sleep and stress management recommendations.
- Displays user-friendly stress analysis results through an interactive dashboard.
- Generates downloadable weekly wellness reports in PDF format.
- Provides insights into lifestyle patterns and emotional well-being.
- Supports continuous wellness monitoring through daily records.
  
## Requirements

### Hardware Requirements

- Processor: Intel Core i5 / AMD Ryzen 5.
- RAM: 8 GB minimum.
- Hard Disk: 156 GB.
- Display: Standard Monitor.
- Input Devices: Standard Keyboard and Mouse.
 
### Software Requirements

- Operating System: Windows 10/11 or compatible operating system.
- Programming Language: Python.
- Development Environment: Visual Studio Code.
- Web Framework: Streamlit.
- Machine Learning: Scikit-learn.
- Data Processing: Pandas and NumPy.
- Natural Language Processing: NLTK and VADER Sentiment Analyzer.
- Data Visualization: Matplotlib / visualization libraries used in the application.
- PDF Generation: ReportLab.
- Model Storage: Pickle.
- Version Control: Git.

## System Architecture
<!--Embed the system architecture diagram as shown below-->
### System Architecture of Sleep and Stress Analyzer

<img width="1022" height="631" alt="image" src="https://github.com/user-attachments/assets/dc1e6e36-7dbb-4761-961d-584c63adf78f" />

The system follows a Machine Learning and Natural Language Processing-based architecture. User lifestyle information and journal entries are collected through the web interface. The collected numerical data is preprocessed and passed to the Random Forest model to predict stress levels as Low, Medium, or High.

Simultaneously, journal entries are analyzed using the VADER sentiment analyzer to identify emotional states. The prediction results are then used to generate personalized recommendations and display meaningful insights through the dashboard. Finally, the system generates a downloadable weekly wellness report in PDF format.

## Output

### Output 1 - Complete User Interface Dashboard

<img width="1857" height="983" alt="image" src="https://github.com/user-attachments/assets/87ef5cdb-347b-4bc5-87c6-95b12c51314b" />

The dashboard provides an interactive interface where users can enter their personal information, sleep duration, sleep quality, daily physical activity, and journal entries. It allows users to perform stress prediction and sentiment analysis through a single interface.


### Output 2 - Low Stress Prediction

<img width="1857" height="983" alt="image" src="https://github.com/user-attachments/assets/96db29d6-4eae-440b-889c-dfdfbe883f83" />


The system identifies a low stress level based on the user's sleep patterns and lifestyle information. It displays the prediction result along with suitable recommendations to help maintain healthy daily habits.

### Output 3 - Medium Stress Prediction

<img width="1861" height="977" alt="image" src="https://github.com/user-attachments/assets/9df87747-5c41-4a1f-bcba-c28c4dd67bcd" />

The system detects a medium stress level based on the submitted lifestyle information. It provides relevant suggestions to improve sleep quality, maintain physical activity, and manage everyday stress.

### Output 4 - High Stress Prediction

<img width="1836" height="973" alt="image" src="https://github.com/user-attachments/assets/a9118f0a-2067-4d57-98cc-4cf9795fbd60" />

The system identifies a high stress level based on the user's lifestyle inputs and displays appropriate wellness recommendations, such as relaxation techniques, deep breathing exercises, and improved sleep habits.

### Output 5 – Weekly Wellness Report Generation

<img width="1880" height="908" alt="image" src="https://github.com/user-attachments/assets/66b5147d-471c-41e3-a1b9-5ff2a8773c35" />

The system generates a downloadable weekly wellness report in PDF format containing recorded stress levels, emotional states, and wellness summaries. This report helps users review their progress and understand their stress patterns over time.

## Detection Accuracy / Performance

The system uses a Random Forest classifier with 100 decision trees to predict stress levels. The dataset is divided into 80% training data and 20% testing data to evaluate model performance.

The model evaluates stress classification using the following performance metrics:

- Accuracy
- Precision
- Recall
- F1-score
- Support

<img width="1066" height="497" alt="image" src="https://github.com/user-attachments/assets/462f0478-81c1-4360-9763-de418ff5cf43" />


## Results and Impact 

The Sleep and Stress Analyzer successfully integrates machine learning and natural language processing to provide a comprehensive approach to personal wellness monitoring. By analyzing sleep duration, sleep quality, physical activity, and daily journal entries, the system predicts stress levels and identifies emotional patterns.

The integration of sentiment analysis helps users understand their emotional well-being, while personalized recommendations encourage healthier lifestyle habits. The weekly wellness report provides a convenient way to review stress patterns and monitor progress over time.

The project demonstrates the practical application of machine learning and NLP in wellness monitoring. It can serve as a foundation for future developments in personalized wellness applications and preventive stress management.

## Articles published / References

1. J. Kim, S. Lee, and H. Park, "Analysis of Sleep Duration, Lifestyle Patterns, and Stress Levels Using Machine Learning Techniques," Journal of Medical Systems, vol. 48, no. 3, pp. 215–226, 2024.

2. R. Gupta, A. Sharma, and P. Verma, "Predicting Stress and Mental Well-Being Using Sleep and Physical Activity Data," IEEE Access, vol. 11, pp. 102345–102356, 2023.

3. World Health Organization, "Sleep Health and Its Impact on Mental Well-Being," WHO Technical Report, 2023.

4. M. Patel and K. Joshi, "A Review of Machine Learning Models for Stress Detection Using Physiological and Behavioral Data," International Journal of Healthcare Information Systems, vol. 12, no. 2, pp. 89–101, 2024.

5. S. Ramesh, N. Karthik, and P. Sundar, "Sentiment Analysis of Daily Journals for Mental Health Monitoring," Procedia Computer Science, vol. 218, pp. 1345–1352, 2023.

6. A. Singh and R. Mehta, "Sleep Quality Assessment and Stress Prediction Using Data-Driven Approaches," Biomedical Signal Processing and Control, vol. 85, 104612, 2023.

7. T. Zhao, L. Wang, and Y. Chen, "A Comprehensive Survey on Stress Detection Using Machine Learning and Wearable Sensor Data," Artificial Intelligence in Medicine, vol. 146, 102689, 2024.
