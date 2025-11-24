# 🎯 Trackify: Your Ultimate Task Management Solution

**Trackify** is a modern, responsive task management application built with React. It provides a seamless and persistent way to organize your daily tasks, track your progress, and manage your task history—all saved directly in your browser.

[![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://reactjs.org/)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Data Storage](https://img.shields.io/badge/Storage-localStorage-D8A31A?style=for-the-badge&logo=appwrite&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)
[![Deployment](https://img.shields.io/badge/Deploy-Netlify-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)](https://www.netlify.com/)
[![License](https://img.shields.io/github/license/imohsinnadaf/Trackify?style=for-the-badge)](LICENSE)

---

## ✨ Features

Trackify is designed for efficiency and persistence, ensuring your focus remains on productivity.

### Core Functionality
* **✅ Dynamic Task Interaction:** Easily add new tasks, toggle their completion status, and remove them from the active list.
* **💾 Persistent Storage:** Tasks are automatically saved using **`localStorage`**, meaning your data remains intact even after closing the browser or refreshing the page.
* **📱 Fully Responsive Design:** A seamless user experience across all devices, from desktop monitors to mobile phones.

### Advanced Management
* **📊 Progress Tracker:** A dynamic visual tracker that instantly shows the percentage of tasks completed, keeping you motivated.
* **🔍 Task Filtering:** Options to filter tasks (e.g., Active, Completed, All) for focused management.
* **🧹 Utility Functions:** Features to clear all tasks at once, ensuring a clean slate when needed.
* **📜 Task History & Control:** View a history of completed tasks with options to restore or permanently delete them.
* **🛡️ Input Validation:** Ensures data integrity by preventing the submission of empty or duplicate task entries.

---

## 🚀 Getting Started

Follow these steps to set up and run Trackify locally on your machine.

### Prerequisites

You need the following software installed on your system:

* [**Node.js**](https://nodejs.org/) (which includes npm)
* [**Git**](https://git-scm.com/)

### Installation

1.  **Clone the Repository:**
    ```bash
    git clone [https://github.com/imohsinnadaf/Trackify.git](https://github.com/imohsinnadaf/Trackify.git)
    cd Trackify
    ```

2.  **Install Dependencies:**
    ```bash
    npm install
    ```

3.  **Run the Application:**
    ```bash
    npm start
    ```
    The application will open in your browser at `http://localhost:3000`.

---

## 🛠️ Technical Stack

| Category | Technology | Description |
| :--- | :--- | :--- |
| **Frontend Framework** | **React.js** | Used for building a component-based, dynamic user interface. |
| **Language** | **JavaScript (ES6+)** | The core programming language for application logic. |
| **Styling** | **CSS** | Used for responsive design and visual presentation. |
| **Data Persistence** | **`localStorage` API** | Client-side storage for persistent task data. |
| **Version Control** | **Git & GitHub** | Used for tracking changes and collaborative development. |

---

## 🌐 Deployment

Trackify is designed for easy deployment. **Update the link below with your live URL once deployed!**

> **[Link to Live App URL (e.g., Netlify or GitHub Pages)]**

### Deployment Instructions (Example: GitHub Pages)

1.  Install the `gh-pages` package:
    ```bash
    npm install gh-pages --save-dev
    ```
2.  Add the `homepage` and deployment scripts to your `package.json`:
    ```json
    // package.json
    "homepage": "https://<your-username>.github.io/<repo-name>",
    "scripts": {
      "predeploy": "npm run build",
      "deploy": "gh-pages -d build",
      // ... other scripts
    }
    ```
3.  Run the deployment command:
    ```bash
    npm run deploy
    ```

---

## 🤝 Contribution

We welcome contributions! If you have suggestions for new features, bug fixes, or improvements, please feel free to open an issue or submit a pull request.

1.  Fork the repository.
2.  Create a new feature branch (`git checkout -b feature/AmazingFeature`).
3.  Commit your changes (`git commit -m 'Add some AmazingFeature'`).
4.  Push to the branch (`git push origin feature/AmazingFeature`).
5.  Open a Pull Request.

---

## 📄 License

This project is licensed under the **MIT License**. See the `LICENSE` file for more details.

---

## 📧 Contact

**Mohsin Nadaf** – [itsmohsinnadaf@gmail.com](mailto:itsmohsinnadaf@gmail.com)

Project Link: [https://github.com/imohsinnadaf/Trackify](https://github.com/imohsinnadaf/Trackify)
