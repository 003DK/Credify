# Credify
This project is a web-based credit scoring platform designed to promote financial inclusion by evaluating both banked and unbanked individuals. Traditional credit scoring systems depend heavily on banking history, credit cards, and past loans, which excludes a large population that lacks formal financial records. This system addresses that limitation by incorporating alternative behavioral data to generate a fair, transparent, and explainable credit score.

The platform supports two user categories. For banked users, it analyzes conventional financial indicators such as income, repayment history, and existing credit behavior. For unbanked users, it leverages alternative data sources including mobile usage patterns, bill and utility payment consistency, and basic financial behavior signals. These diverse inputs are processed through a unified scoring mechanism that produces an interpretable credit score along with a corresponding risk category.

A key focus of the system is explainability. Instead of acting as a black-box model, the platform provides clear reasoning behind the generated score, enabling lenders to understand the contributing factors. This transparency supports responsible lending decisions and helps users gain insight into their creditworthiness.

The application is built as a web-based system with a clean and user-friendly interface. The backend is implemented in Python using Flask, ensuring scalability and ease of integration with machine learning models. Data is stored and managed using a MySQL database, and the machine learning layer is developed using Scikit-learn, allowing future enhancements and model upgrades.

Key Features

Hybrid credit scoring for banked and unbanked users

Alternative data-based assessment for individuals without formal credit history

Explainable and interpretable credit score generation

Web-based interface with Python (Flask) backend

MySQL database integration

Extendable machine learning architecture

Impact

Expands access to formal credit

Reduces unfair loan rejections

Supports financial inclusion initiatives

Enables transparent, data-driven, and responsible lending

This project demonstrates how data science and web technologies can be combined to solve real-world financial inclusion challenges.
