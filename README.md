<p align="center">
  <img src="src/main/resources/icons/roam-icon.ico" width="25%" alt="Logo" />
</p>

<h1 align="center">RoamEdge</h1>

<p align="center">
  <a href="https://github.com/mokaarom/roamedge/blob/main/LICENSE">
    <img src="https://img.shields.io/github/license/mokaarom/roamedge?style=for-the-badge&color=blue" alt="License" />
  </a>
  <img src="https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 21" />
  <img src="https://img.shields.io/badge/JavaFX-21-0078D4?style=for-the-badge&logo=java&logoColor=white" alt="JavaFX 21" />
  <img src="https://img.shields.io/github/repo-size/mokaarom/roamedge?style=for-the-badge" alt="Repo Size" />
  <img src="https://img.shields.io/github/stars/mokaarom/roamedge?style=for-the-badge" alt="Stars" />
  <img src="https://img.shields.io/github/forks/mokaarom/roamedge?style=for-the-badge" alt="Forks" />
</p>

RoamEdge is a high-end, locally-stored productivity application built with **Java 21** and **JavaFX 21**. It integrates a daily journal, a versatile knowledge base (Wiki), a comprehensive task management system, and a modern calendar – all connected by a lightning-fast Lucene-powered search engine.

## 📸 Showcase

<p align="center">
  <img src="src/main/resources/screenshots/screenshot (1).png" width="45%" alt="RoamEdge Dashboard Overview" />
  <img src="src/main/resources/screenshots/screenshot (2).png" width="45%" alt="RoamEdge Calendar View" />
</p>

<p align="center">
  <img src="src/main/resources/screenshots/screenshot (3).png" width="30%" alt="RoamEdge Wiki Editor" />
  <img src="src/main/resources/screenshots/screenshot (4).png" width="30%" alt="RoamEdge Task Manager" />
  <img src="src/main/resources/screenshots/screenshot (5).png" width="30%" alt="RoamEdge Journal Entry" />
</p>

<p align="center">
  <img src="src/main/resources/screenshots/screenshot (6).png" width="45%" alt="RoamEdge Global Search" />
  <img src="src/main/resources/screenshots/screenshot (7).png" width="45%" alt="RoamEdge Settings and Themes" />
</p>

## ✨ Key Features

- 📅 **Integrated Calendar**: Plan your schedule with persistent events and iCal support.
- 📓 **Daily Journaling**: Markdown-powered daily notes with templates and quick look-back features.
- 🧠 **Knowledge Base (Wiki)**: Organize your knowledge with multi-level wikis, Markdown editing, and file attachments.
- ✅ **Task Management**: Advanced task tracking with statuses, priorities, and cross-module filtering.
- 🚀 **Global Search**: Instantly find anything across all modules using the Ctrl+K command palette (powered by Apache Lucene).
- 🎨 **Modern UI**: A premium experience using the AtlantaFX theme, Poppins typography, and smooth micro-animations.
- 🔒 **Security First**: All data is stored locally on your machine. Optional PIN-protected lock screen with BCrypt encryption.

## 🛠️ Technology Stack

- **Frontend**: ![JavaFX](https://img.shields.io/badge/JavaFX-21-43B02A?style=flat-square&logo=java&logoColor=white) ![AtlantaFX](https://img.shields.io/badge/AtlantaFX-Theme-61DAFB?style=flat-square&logo=css3&logoColor=white)
- **Backend**: ![Java](https://img.shields.io/badge/Java-21-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Hibernate](https://img.shields.io/badge/Hibernate-ORM-59666C?style=flat-square&logo=hibernate&logoColor=white)
- **Database**: ![H2](https://img.shields.io/badge/H2-Database-003545?style=flat-square&logo=databricks&logoColor=white) (Local storage)
- **Search**: ![Apache Lucene](https://img.shields.io/badge/Apache-Lucene-D22128?style=flat-square&logo=apache&logoColor=white)
- **Build System**: ![Gradle](https://img.shields.io/badge/Gradle-8.x-02303A?style=flat-square&logo=gradle&logoColor=white)

## 🏗️ Getting Started

### Prerequisites

- **Java Development Kit (JDK) 21** or higher.
- (Optional) **Gradle** (the project includes `gradlew` for local builds).

### Building from Source

1. Clone the repository:

   ```bash
   git clone https://github.com/mokaarom/roamedge.git
   cd roamedge
   ```

2. Run the application locally:

   ```bash
   ./gradlew run
   ```

3. Build a distribution:

   ```bash
   ./gradlew installDist
   ```

## 📂 Project Structure

- `src/main/java`: Core application logic (MVC + Service Layer).
- `src/main/resources`: UI assets, styles (CSS), icons, and fonts.
- `src/test`: Integrated testing suite with JUnit 5 and Mockito.

## 🤝 Contributing

Contributions are welcome! If you'd like to contribute, please fork the repository and use a feature branch. Pull requests are open to everyone.

1. Fork the Project.
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`).
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the Branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

## ⚖️ License

Distributed under the APACHE License. See `LICENSE` for more information.

---
