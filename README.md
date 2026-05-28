# Glimmerwick - 4EMZG9E: The Atlas of Untold Stories

![Glimmerwick Banner](https://via.placeholder.com/1200x300?text=Glimmerwick+-+The+Atlas+of+Untold+Stories)

## Table of Contents
- [✨ About the Project](#-about-the-project)
  - [🌟 Vision & Mission](#-vision--mission)
  - [🤔 Why Glimmerwick?](#-why-glimmerwick)
  - [🚀 What is Glimmerwick - 4EMZG9E?](#-what-is-glimmerwick---4emzg9e)
  - [💡 Core Philosophy](#-core-philosophy)
- [🔑 Key Features](#-key-features)
  - [🗺️ World-Building & Lore Management](#️-world-building--lore-management)
  - [🤝 Collaborative Chronicles](#-collaborative-chronicles)
  - [⏳ Dynamic Timelines & Event Tracking](#-dynamic-timelines--event-tracking)
  - [👤 Denizen & Faction Management](#-denizen--faction-management)
  - [📦 Artifacts, Relics & Custom Schemas](#-artifacts-relics--custom-schemas)
  - [🔍 Semantic Search & Discovery](#-semantic-search--discovery)
  - [🖼️ Rich Media & Attachments](#️-rich-media--attachments)
  - [📈 Version Control & History](#-version-control--history)
  - [⚙️ User Roles & Permissions](#️-user-roles--permissions)
- [🛠️ Technologies Used](#️-technologies-used)
- [🚀 Installation](#-installation)
  - [⚙️ Prerequisites](#️-prerequisites)
  - [🖥️ Step-by-Step Setup](#️-step-by-step-setup)
    - [1. Clone the Repository](#1-clone-the-repository)
    - [2. Install Ruby Dependencies](#2-install-ruby-dependencies)
    - [3. Install JavaScript Dependencies](#3-install-javascript-dependencies)
    - [4. Database Configuration](#4-database-configuration)
    - [5. Environment Variables](#5-environment-variables)
    - [6. Run Database Migrations](#6-run-database-migrations)
    - [7. Seed the Database (Optional)](#7-seed-the-database-optional)
    - [8. Start the Rails Server](#8-start-the-rails-server)
    - [9. Access Glimmerwick](#9-access-glimmerwick)
  - [🐳 Dockerized Development (Optional)](#-dockerized-development-optional)
  - [⚠️ Troubleshooting Common Issues](#️-troubleshooting-common-issues)
- [📝 Usage Guide & Quick Start](#-usage-guide--quick-start)
  - [Creating Your First World](#creating-your-first-world)
  - [Populating Your World](#populating-your-world)
- [🤝 Contributing](#-contributing)
  - [📜 Contribution Guidelines](#-contribution-guidelines)
  - [🐞 Reporting Bugs](#-reporting-bugs)
  - [💡 Suggesting Features](#-suggesting-features)
  - [👨‍💻 Submitting Pull Requests](#-submitting-pull-requests)
  - [✨ Code Style & Quality](#-code-style--quality)
  - [🧪 Running Tests](#-running-tests)
  - [💖 Our Commitment to Contributors](#-our-commitment-to-contributors)
- [🛡️ License](#️-license)
- [🙏 Acknowledgements](#-acknowledgements)
- [📞 Contact](#-contact)

---

## ✨ About the Project

### 🌟 Vision & Mission

Welcome to **Glimmerwick - 4EMZG9E**, your personal and collaborative gateway to crafting, managing, and exploring intricate worlds of lore, narrative, and imagination. In an age where stories often remain fragmented across disparate notes, documents, and digital platforms, Glimmerwick emerges as the ultimate digital crucible, designed to forge your wildest ideas into cohesive, explorable realities. Our mission is to empower creators – be they writers, game designers, role-playing enthusiasts, historians, or educators – with an intuitive, powerful, and beautiful platform to bring their complex narrative universes to life and to share them with their chosen collaborators.

### 🤔 Why Glimmerwick?

The name "Glimmerwick" evokes a sense of ancient, hidden knowledge, of candles flickering in dusty libraries filled with forgotten tomes, or distant lights guiding travelers through unknown landscapes. "4EMZG9E" is our internal project identifier, a nod to the organized, robust engineering backbone that supports this wondrous experience. Together, they represent the blend of magical creativity and methodical structure that defines our platform.

Before Glimmerwick, managing complex narratives often involved:
* **Scattered Information:** Character bios in one file, location descriptions in another, timelines in a spreadsheet.
* **Collaboration Headaches:** Merging edits, tracking changes, ensuring everyone has the latest version.
* **Lack of Interconnectivity:** Difficulty in visualizing the relationships between different narrative elements.
* **Limited Accessibility:** Making your world easily navigable and understandable for new readers or players.

Glimmerwick addresses these challenges by providing a centralized, interconnected, and collaborative ecosystem for all your world-building needs.

### 🚀 What is Glimmerwick - 4EMZG9E?

**Glimmerwick - 4EMZG9E** is a sophisticated, web-based Ruby on Rails application designed from the ground up to be the definitive platform for collaborative lore management and interactive world-building. It acts as a dynamic encyclopedia for your fictional (or factual) universe, allowing you to define, relate, and explore every facet of your creation. From the grand sweep of historical epochs to the minute details of a mystical artifact, Glimmerwick provides the structure to contain your imagination and the tools to unleash it.

### 💡 Core Philosophy

Our core philosophy is built upon three pillars:
1.  **Empowerment through Structure:** Provide robust tools that allow creators to impose order on chaos without stifling creativity.
2.  **Collaboration without Complication:** Facilitate seamless teamwork, making group world-building a joy, not a chore.
3.  **Discovery & Interconnectivity:** Emphasize the relationships between elements, making your world feel alive and explorable.

Join us on a journey to transform your glimmering ideas into a well-wicked, glowing reality!

---

## 🔑 Key Features

Glimmerwick - 4EMZG9E is packed with powerful features meticulously crafted to enhance your world-building experience.

### 🗺️ World-Building & Lore Management
*   **Hierarchical Article System:** Create articles for any topic (locations, concepts, creatures, events) and organize them into categories, subcategories, and parent-child relationships, building a natural content hierarchy.
*   **Rich Text Editor:** Craft compelling narratives and detailed descriptions using a feature-rich WYSIWYG editor that supports Markdown, images, embeds, and internal linking to other Glimmerwick entities.
*   **Tags & Keywords:** Categorize and cross-reference content with custom tags and keywords for improved discoverability and organization.

### 🤝 Collaborative Chronicles
*   **Multi-User Access:** Invite collaborators to your "Worlds" with granular role-based permissions, allowing teams to work on shared projects seamlessly.
*   **Real-time Presence (Future):** See who else is viewing or editing an article (aspirational feature, potentially with ActionCable).
*   **Comment System:** Discuss specific sections, propose changes, and provide feedback directly on articles and entities.

### ⏳ Dynamic Timelines & Event Tracking
*   **Event Creation:** Define specific events within your world, complete with dates (absolute or relative), descriptions, and associated articles (e.g., "The Battle of Whispering Pines" linked to "Whispering Pines Forest" and involved "Faction A").
*   **Interactive Timeline Visualization:** Automatically generate chronological timelines that display events in an engaging, scrollable, or zoomable interface, helping to visualize narrative progression.
*   **Chronological Sorting:** Events can be sorted by various criteria, enabling different perspectives on your world's history.

### 👤 Denizen & Faction Management
*   **Character Profiles:** Create detailed profiles for every character, complete with attributes (species, occupation, alignment), relationships (family, allies, rivals), and narrative arcs.
*   **Faction & Group Entities:** Define organizations, guilds, kingdoms, or other groups, detailing their members, goals, and history.
*   **Relationship Mapping:** Visually map out the intricate web of connections between characters, factions, locations, and events, bringing your world's social dynamics to life.

### 📦 Artifacts, Relics & Custom Schemas
*   **Customizable Entity Types:** Beyond standard articles, characters, and locations, define your own custom "schemas" for unique types of information, such as "Magic Spells," "Technological Devices," "Planetary Systems," or "Deities."
*   **Dynamic Fields:** For each custom schema, define unique fields (e.g., for "Magic Spell": `mana_cost`, `casting_time`, `effect_type`), allowing for highly structured data entry.
*   **Artifact Repository:** A dedicated section to log and detail unique objects, magical items, historical relics, or advanced technologies within your world.

### 🔍 Semantic Search & Discovery
*   **Intelligent Search:** A powerful, indexed search engine allows you to quickly find any piece of information across your entire world.
*   **Internal Linking System:** Easily link one article or entity to another. Glimmerwick can even suggest relevant links as you type, creating an interconnected web of knowledge.
*   **Tag & Keyword Filtering:** Filter and browse content by tags, keywords, categories, or custom fields to drill down to specific information.

### 🖼️ Rich Media & Attachments
*   **Image Uploads:** Embed images directly into articles and entity profiles, supporting visual storytelling.
*   **File Attachments:** Attach any relevant files (PDFs, audio, concept art) to articles, characters, or locations.
*   **Embeds:** Seamlessly embed content from external services (e.g., YouTube, Vimeo for lore videos, SoundCloud for ambient music).

### 📈 Version Control & History
*   **Revision History:** Every change to an article or entity is logged, allowing you to view past versions, compare differences, and revert to previous states if needed.
*   **Activity Feed:** Keep track of recent updates, new content, and collaborator actions across your world.

### ⚙️ User Roles & Permissions
*   **Granular Access Control:** Assign different roles (e.g., Admin, Editor, Contributor, Viewer) to collaborators, each with specific permissions regarding content creation, editing, and deletion.
*   **Private & Public Worlds:** Choose to keep your world entirely private, share it with specific collaborators, or eventually (planned feature) make sections or the whole world publicly viewable.

---

## 🛠️ Technologies Used

Glimmerwick - 4EMZG9E is built on a modern, robust, and scalable technology stack:

*   **Ruby on Rails (v7.x.x):** The powerful web application framework providing our backend, MVC architecture, and API layer.
*   **Ruby (v3.x.x):** The elegant and productive programming language at the heart of Rails.
*   **PostgreSQL:** Our robust and reliable relational database for storing all your precious lore.
*   **StimulusJS:** A modest JavaScript framework by Basecamp, providing just enough client-side interaction without the complexity of larger SPAs.
*   **Tailwind CSS:** A utility-first CSS framework for rapidly building beautiful, responsive, and modern user interfaces.
*   **Sidekiq:** For efficient background job processing, handling tasks like image resizing, complex exports, or notifications.
*   **Active Storage:** Rails' integrated solution for handling file uploads to various cloud storage services (e.g., AWS S3, Google Cloud Storage) or local disk.
*   **RSpec:** Our chosen framework for robust and comprehensive test-driven development.
*   **RuboCop:** A Ruby static code analyzer and code formatter, ensuring consistent code quality and style.
*   **Docker & Docker Compose:** For consistent and isolated development environments, simplifying setup and deployment.
*   **Git:** Our version control system.

---

## 🚀 Installation

Setting up Glimmerwick - 4EMZG9E on your local machine is straightforward. Follow these steps to get your world-building platform up and running.

### ⚙️ Prerequisites

Before you begin, ensure you have the following software installed:

*   **Ruby:** `v3.1.2` or newer (check with `ruby -v`)
*   **Rails:** `v7.0.x` or newer (check with `rails -v`)
*   **Bundler:** Ruby gem manager (`gem install bundler`)
*   **PostgreSQL:** Database server (ensure it's running and you have a user with creation privileges)
*   **Node.js:** `v16.x` or newer (check with `node -v`)
*   **Yarn:** JavaScript package manager (`npm install --global yarn`)
*   **Git:** Version control system

### 🖥️ Step-by-Step Setup

#### 1. Clone the Repository

First, clone the Glimmerwick repository to your local machine:

```bash
git clone https://github.com/your-username/glimmerwick-4emzg9e.git
cd glimmerwick-4emzg9e
```

#### 2. Install Ruby Dependencies

Install all the necessary Ruby gems using Bundler:

```bash
bundle install
```

#### 3. Install JavaScript Dependencies

Install frontend dependencies using Yarn:

```bash
yarn install
```

#### 4. Database Configuration

Glimmerwick uses PostgreSQL. You'll need to configure your database connection.
Open `config/database.yml` and adjust the `username` and `password` for the `development` and `test` environments to match your local PostgreSQL setup.

A typical `database.yml` entry for development might look like this:

```yaml
development:
  adapter: postgresql
  encoding: unicode
  database: glimmerwick_development
  pool: 5
  username: your_postgres_username
  password: your_postgres_password
  host: localhost
```

#### 5. Environment Variables

Glimmerwick requires certain environment variables, especially for `SECRET_KEY_BASE` and potentially for Active Storage services.

Rails 7 uses `config/credentials.yml.enc` for sensitive data. You'll need to set up your `RAILS_MASTER_KEY`.
The simplest way for local development is to generate one if you don't have it:

```bash
EDITOR="nano" bin/rails credentials:edit
```
(Replace `nano` with your preferred text editor, e.g., `code --wait` for VS Code).
This will open the encrypted credentials file. If it's a new project or you cloned it without `config/master.key`, Rails might prompt you to generate a new key. Save the key in `config/master.key` (make sure it's in your `.gitignore` for production, but for local, it's fine).
Add any other credentials needed by your application, such as API keys for external services, directly into this file.

Alternatively, for simple local development, you can use a `.env` file and the `dotenv-rails` gem (if included in the `Gemfile`). Create a `.env` file in the root of your project:

```
# .env
SECRET_KEY_BASE=<generate_a_long_random_string_here>
DATABASE_URL=postgres://your_postgres_username:your_postgres_password@localhost:5432/glimmerwick_development
# Add any other required environment variables, e.g., for Active Storage
```
You can generate a `SECRET_KEY_BASE` using `bin/rails secret`.

#### 6. Run Database Migrations

Create the database and run all pending migrations:

```bash
bin/rails db:create
bin/rails db:migrate
```

#### 7. Seed the Database (Optional)

If you want to populate your database with some initial dummy data for testing or demonstration, you can run the seed file:

```bash
bin/rails db:seed
```

#### 8. Start the Rails Server

Finally, start the Rails development server:

```bash
bin/rails server
```

You can also run Sidekiq in a separate terminal for background jobs:

```bash
bundle exec sidekiq
```

#### 9. Access Glimmerwick

Open your web browser and navigate to `http://localhost:3000`. You should see the Glimmerwick - 4EMZG9E welcome page or login screen.

### 🐳 Dockerized Development (Optional)

For an even more consistent and isolated development environment, Glimmerwick includes `Dockerfile` and `docker-compose.yml` configurations.

1.  **Build Docker Images:**
    ```bash
    docker-compose build
    ```
2.  **Setup Database:**
    ```bash
    docker-compose run web bin/rails db:create
    docker-compose run web bin/rails db:migrate
    docker-compose run web bin/rails db:seed # Optional
    ```
    You might need to adjust `database.yml` and `credentials.yml.enc` to use the Docker service name (`db`) instead of `localhost` for the database host.

3.  **Start Services:**
    ```bash
    docker-compose up
    ```
    This will start the Rails web server and PostgreSQL database. The application will be accessible at `http://localhost:3000`.

### ⚠️ Troubleshooting Common Issues

*   **`PG::ConnectionBad`:** Ensure your PostgreSQL server is running and your `database.yml` credentials (username, password, host) are correct.
*   **`Webpacker::Manifest::MissingEntryError` (or similar JS errors):** Ensure `yarn install` completed successfully and that `bin/rails server` is running `webpack-dev-server` in development (or that assets are precompiled in production).
*   **`ActiveRecord::PendingMigrationError`:** Run `bin/rails db:migrate` to apply any missing database schema changes.
*   **`SECRET_KEY_BASE` error:** Make sure your `config/master.key` is present and correct, or that `SECRET_KEY_BASE` is set in your `.env` file.

---

## 📝 Usage Guide & Quick Start

Once Glimmerwick - 4EMZG9E is running, you'll be prompted to create an account or log in. After successful authentication, you can dive straight into building your worlds.

### Creating Your First World

1.  **Dashboard:** On your dashboard, you'll see an option to "Create New World" or similar.
2.  **World Details:** Provide a captivating name for your world (e.g., "The Verdant Realm of Eldoria," "Neo-Veridia Cyberpunk Dystopia"), a brief description, and choose whether it's initially private or public.
3.  **Enter Your World:** Once created, you'll be transported into your world's dedicated dashboard.

### Populating Your World

Within your world's dashboard, you'll find navigation options to:

*   **Articles:** Start by creating foundational articles about your world's history, cosmology, or governing principles. Use the rich text editor to link these articles together.
*   **Denizens:** Add characters, creatures, or races. Define their attributes, relationships, and backstories.
*   **Locations:** Map out your world's geography. Add cities, forests, dungeons, and specific points of interest.
*   **Events:** Document key historical or future events, anchoring them to your timeline.
*   **Artifacts:** Catalogue unique items, their properties, and their significance.
*   **Custom Schemas:** Define new types of entities specific to your world's genre (e.g., magic spells, technological blueprints).

As you create entities, leverage the internal linking feature (`[[Entity Name]]` in the editor) to automatically create connections and build a deeply interconnected web of lore. Invite collaborators to join your world and contribute to its ever-expanding narrative!

---

## 🤝 Contributing

We welcome and encourage contributions from the community! Glimmerwick - 4EMZG9E is an ambitious project, and your help can make a significant difference in shaping its future. Whether it's reporting bugs, suggesting new features, improving documentation, or submitting code, every contribution is highly valued.

### 📜 Contribution Guidelines

Please take a moment to review these guidelines before contributing. Following them helps ensure a smooth and efficient process for everyone.

### 🐞 Reporting Bugs

If you find a bug, please open an issue on our GitHub repository. When reporting a bug, please include:
*   A clear and concise description of the bug.
*   Steps to reproduce the behavior.
*   Expected behavior.
*   Screenshots or animated GIFs if applicable.
*   Your environment (OS, browser, Ruby/Rails versions).

### 💡 Suggesting Features

We love new ideas! If you have a feature request or a suggestion for improvement, please open an issue. Describe:
*   The feature you'd like to see.
*   Why it would be valuable to Glimmerwick.
*   Any potential design considerations or how you envision it working.

### 👨‍💻 Submitting Pull Requests

For code contributions, please follow this general workflow:

1.  **Fork the Repository:** Start by forking the `glimmerwick-4emzg9e` repository to your GitHub account.
2.  **Create a New Branch:** Create a new branch from `main` for your feature or bug fix. Use a descriptive name (e.g., `feature/add-timeline-view`, `bugfix/article-editor-crash`).
    ```bash
    git checkout main
    git pull origin main
    git checkout -b feature/your-feature-name
    ```
3.  **Make Your Changes:** Implement your feature or fix the bug.
    *   Ensure your code adheres to our [Code Style & Quality](#-code-style--quality) guidelines.
    *   Write tests for your changes. New features should have corresponding tests, and bug fixes should include a test that reproduces the bug and then passes with your fix.
4.  **Run Tests:** Before committing, ensure all tests pass.
    ```bash
    bundle exec rspec
    ```
5.  **Commit Your Changes:** Write clear, concise commit messages. A good commit message explains *what* changed and *why*.
    ```bash
    git commit -am "feat: Add new timeline visualization component"
    ```
6.  **Push Your Branch:** Push your new branch to your forked repository.
    ```bash
    git push origin feature/your-feature-name
    ```
7.  **Open a Pull Request (PR):** Navigate to the original `glimmerwick-4emzg9e` repository on GitHub and open a new Pull Request.
    *   Provide a clear title and description for your PR.
    *   Reference any related issues (e.g., `Fixes #123`, `Closes #456`).
    *   Be responsive to feedback and be prepared to make further changes.

### ✨ Code Style & Quality

*   We use **RuboCop** for Ruby style enforcement. Please ensure your code passes RuboCop checks:
    ```bash
    bundle exec rubocop -a
    ```
*   Follow standard Rails conventions and best practices.
*   Keep your code clean, readable, and well-commented where necessary.

### 🧪 Running Tests

We value robust testing. Please ensure your contributions include appropriate tests and that all existing tests pass.

*   To run all tests:
    ```bash
    bundle exec rspec
    ```
*   To run specific tests:
    ```bash
    bundle exec rspec spec/models/article_spec.rb
    ```

### 💖 Our Commitment to Contributors

Glimmerwick is a community-driven project. We are committed to fostering an open and welcoming environment. We aim to review PRs promptly, provide constructive feedback, and offer guidance to new contributors.

---

## 🛡️ License

Glimmerwick - 4EMZG9E is released under the **MIT License**.

You are free to:
*   Use it commercially
*   Modify it
*   Distribute it
*   Include it in sub-licenses

Under the following conditions:
*   The software is provided "as is", without warranty of any kind.
*   The original copyright and permission notice must be included in all copies or substantial portions of the software.

See the [LICENSE](LICENSE) file for the full text of the license.

---

## 🙏 Acknowledgements

We extend our sincere gratitude to:
*   The entire **Ruby on Rails** community and core team for building such an incredible framework.
*   **PostgreSQL** for being a reliable and powerful database.
*   **StimulusJS** and **Tailwind CSS** for making frontend development a joy.
*   All the creators of open-source libraries and gems that Glimmerwick relies upon.
*   Early testers, collaborators, and dreamers who have inspired Glimmerwick's journey.

---

## 📞 Contact

Have questions, feedback, or just want to chat about Glimmerwick?

*   **Email:** support@glimmerwick.com (placeholder)
*   **GitHub Issues:** [https://github.com/your-username/glimmerwick-4emzg9e/issues](https://github.com/your-username/glimmerwick-4emzg9e/issues)
*   **Project Website:** (Future link if applicable)

Thank you for exploring Glimmerwick - 4EMZG9E. We hope it sparks joy in your creative endeavors!