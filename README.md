# Ixigo Flights Automation Framework 🚀

This repository contains a **custom Java-based automation testing framework** developed for Ixigo’s Flights application.  
The framework is built with **TestNG** and follows the **Page Object Model (POM)** design pattern, ensuring scalability, maintainability, and reusability.  
It is fully integrated with **Jenkins CI/CD pipelines** for continuous testing and **Allure Reports** for test result visualization.

---

## 🔑 Key Features
- **Custom Automation Framework** – Built from scratch in **Java + TestNG** with modular design.  
- **Page Object Model (POM)** – Structured page classes for better maintainability and scalability.  
- **Extensive Test Coverage** – 190+ automated test cases covering end-to-end flows:  
  - Homepage  
  - Flight Search & Filters  
  - Booking Process  
  - Payment Flow  
- **CI/CD Integration** – Seamless execution via **Jenkins pipelines**.  
- **Allure Reporting** – Rich, interactive reports with execution history, screenshots, and failure tracking.  

---

## 📈 Impact
- Reduced regression testing cycle from **9 days to 1 day** (88.9% improvement).  
- Achieved **99.6% pass rate** on critical P0/P1 cases.  
- Prevented production defects with faster and more reliable validation.  

---

## ⚙️ Tech Stack
- **Language:** Java  
- **Testing Framework:** TestNG  
- **Design Pattern:** Page Object Model (POM)  
- **Build Tool:** Maven/Gradle  
- **CI/CD:** Jenkins  
- **Reporting:** Allure Reports  

---

## 🚀 Getting Started

### Prerequisites
- Install **Java JDK 8+**  
- Install **Maven/Gradle**  
- Install **TestNG plugin** (if using IntelliJ/Eclipse)  
- Jenkins (optional, for CI/CD setup)  

### Setup & Execution
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/ixigo-automation-framework.git

2. Navigate to the project directory:

cd ixigo-automation-framework


3. Run tests with Maven:

mvn clean test


4. Generate Allure Report:

mvn allure:serve

5. 📊 Sample Reports

Allure reports include:

Test execution summary

Pass/fail trends

Detailed failure stack traces

Screenshots (if configured)

🔮 Future Improvements

Extend framework to cover Hotels & Trains modules.

Add Dockerized test execution for containerized CI pipelines.

Integrate with cloud-based device/browser farms for cross-platform testing.

🤝 Contribution

Contributions are welcome! Fork the repo and create a PR for enhancements, bug fixes, or new features.
