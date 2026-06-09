# 📧 AI-Powered Email Reply Generator

[![Java](https://img.shields.io/badge/Java-17%2B-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5.3-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![React](https://img.shields.io/badge/React-18%2B-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-Fast-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Gemini](https://img.shields.io/badge/Google%20Gemini-API-8E75C2?style=for-the-badge&logo=google&logoColor=white)](https://ai.google.dev/)

An intelligent full-stack application designed to streamline and professionalize email communications. By combining a robust **Spring Boot** backend with a dynamic **React** frontend and the power of the **Google Gemini API**, the app generates context-aware email replies in customizable tones. It also features browser-side **OCR (Optical Character Recognition)** via **Tesseract.js** to instantly extract text from uploaded or pasted email screenshots.

---

## 🌟 Key Features

*   **Intelligent Reply Generation:** Leverage Google's state-of-the-art Gemini LLM to generate highly relevant, professional replies based on the input email.
*   **Customizable Communication Tones:** Match any context by choosing from various tones (e.g., *Formal, Friendly, Concise, Appreciative*).
*   **Integrated Browser-Side OCR:** Simply paste a screenshot or upload an image of an email. Tesseract.js parses the text directly in the browser and auto-fills the input.
*   **One-Click Clipboard Copy:** Instant clipboard integration to copy generated replies for seamless workflow.
*   **Clean and Responsive UI:** Designed with modern CSS for a premium and adaptive visual experience across devices.

---

## 🛠️ Technology Stack

### Backend (Spring Boot)
*   **Java 17** & **Spring Boot 3.5.3**
*   **Spring WebFlux (`WebClient`)** for reactive, non-blocking requests to the Gemini API.
*   **Lombok** for reducing boilerplate code.
*   **Jackson** for high-performance JSON parsing.

### Frontend (React)
*   **React.js** with **Vite** for a fast development loop and optimized builds.
*   **Tesseract.js** for browser-side OCR without backend overhead.
*   **Vanilla CSS** with a modern, responsive design system.

---

## ⚙️ Prerequisites

Before getting started, make sure you have the following installed:
*   [Java Development Kit (JDK) 17](https://adoptium.net/) or higher
*   [Apache Maven](https://maven.apache.org/)
*   [Node.js (LTS)](https://nodejs.org/) & `npm`
*   A **Google Gemini API Key** (Get one from [Google AI Studio](https://aistudio.google.com/))

---

## 🚀 Getting Started & Installation

### 1. Clone the Repository
```bash
git clone https://github.com/Gaps1803/AI-Powered-Email-Generator.git
cd AI-Powered-Email-Generator
```

### 2. Backend Setup (Spring Boot)
1.  Navigate to the backend project directory:
    ```bash
    cd email-generator/email-generator
    ```
2.  Configure your environment. Create or edit `src/main/resources/application.properties` and add your Gemini API Key:
    ```properties
    gemini.api.url=https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateContent?key=
    gemini.api.key=YOUR_GEMINI_API_KEY
    ```
    *(Note: This file is ignored by git to keep your key secure.)*
3.  Build and run the backend:
    ```bash
    mvn clean install
    mvn spring-boot:run
    ```
    The backend server will run at `http://localhost:8080`.

### 3. Frontend Setup (React)
1.  Open a new terminal window and navigate to the frontend directory:
    ```bash
    cd email-generator/email-generator/email-generator-react
    ```
2.  Install dependencies:
    ```bash
    npm install
    ```
3.  Start the development server:
    ```bash
    npm run dev
    ```
    The application will open at `http://localhost:5173`.

---

## 📖 How to Use

1.  Open the web interface at `http://localhost:5173`.
2.  **Input Email:** 
    *   Manually paste the email text into the **Original Email** area.
    *   *Or* upload/paste an image/screenshot of an email. The OCR tool will automatically extract the text.
3.  **Choose Tone:** Select your preferred tone (e.g., *Formal, Friendly*) from the dropdown list.
4.  **Generate:** Click **Generate Reply** to fetch the AI-generated response.
5.  **Copy & Send:** Click **Copy** to save the generated email to your clipboard.

---

## 📂 Project Structure

```plaintext
AI-Powered-Email-Generator/
├── README.md                          # Main repository documentation
└── email-generator/
    └── email-generator/               # Main Spring Boot project root
        ├── pom.xml                    # Maven configuration
        ├── src/                       # Java source code & configuration
        └── email-generator-react/     # React frontend root
            ├── package.json           # Node dependencies
            ├── vite.config.js         # Vite configuration
            └── src/                   # React components & CSS
```

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
