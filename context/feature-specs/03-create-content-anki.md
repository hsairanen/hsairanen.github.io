Read 'AGENTS.md' before starting.

# Feature 03 — Create content for an Anki project

## Objective

Replace the existing RESTful API project card and project detail page (`dist/restful-api.html`) with information about the Anki AI Flashcards add-on.

## Functional Requirements

- Rename `dist/restful-api.html` to `dist/anki-ai-cards.html`. Remove the old URL without adding a redirect or compatibility page.
- Update the replaced card's Read More link in `index.html` to `./dist/anki-ai-cards.html` and update any other internal links to the old page.
- Keep the project in the Software development with AI category. Preserve the detail page's Back link to `../#software-development-with-ai` and its existing compass navigation.
- Add the information given below on the project card and project detail page.

### Project card

- Project name: Anki AI Flashcards 
- Description: An AI-powered Anki add-on that turns any Spanish word into a ready-to-study flashcard.
- A source code link: https://github.com/hsairanen/ankiweb_cards

### Project detail page

Use `Anki AI Flashcards` as the page's main heading and `Anki AI Flashcards` as its document title. Retain the category subheading `SOFTWARE DEVELOPMENT WITH AI`.

Add the following sections:

- Project overview: Having lived in Spain, I developed a love for learning Spanish. To spend less time creating flashcards and more time studying, I built **an AI-powered Anki add-on** that turns a single Spanish word into a ready-to-study flashcard. Using Google Gemini and an external image library, it automatically generates an English translation, a Spanish definition, a natural example sentence, and a relevant image, all directly within Anki.

- Tech stack: 
  - **Python** – Core programming language for the add-on and application logic.
  - **PyQt** – Graphical user interface integrated directly into Anki.
  - **Anki API** – Flashcard creation, deck selection, and media management.
  - **Google Gemini API** – AI-powered generation of translations, definitions, and example sentences.
  - **Image Search API** – Retrieval of relevant images from external image libraries.
  - **Pydantic** – Data validation and structured AI responses.
  - **Keyring** – Secure API key storage using Windows Credential Manager.
  - **REST APIs and JSON** – Communication with external services.

- Architecture: The project follows a **layered architecture** that incorporates the **ports and adapters pattern** to separate the user interface, application logic, and external services. This modular design improves maintainability and makes it easier to support alternative AI models, image providers, and additional languages in the future.

- Key Features:
  - AI-powered vocabulary generation
  - Automatic image retrieval
  - Customizable deck and AI model selection
  - Secure API key management
  - Native integration with Anki

- Technical Challenges and Solutions:
  - **Secure API credential management**  
    To protect users' API keys, I implemented secure credential storage using Python's Keyring library and Windows Credential Manager, avoiding the need to store sensitive information in plain text or configuration files.
  - **AI-generated data validation**  
    AI-generated responses can be inconsistent in structure and format. I used Pydantic to define a structured data model and validate responses before creating flashcards, ensuring that all required fields are present and correctly typed.

- Testing and Quality Assurance:
  - I manually tested the add-on within Anki to verify flashcard generation, API integrations, and the user interface. I also tested the installation on a second laptop to evaluate the first-time user experience and identify potential dependency and configuration issues.

- Future Improvements:
  - Support for additional languages.
  - Integration with alternative AI and image providers.

- Demo and Source code:
  - A source code link: https://github.com/hsairanen/ankiweb_cards

## UI Requirements

- Follow the existing visual theme in `ui-context.md` and `scss/_config.scss`.
- Reuse the existing project card and shared project-page layout. Keep the longer card description, tech-stack and feature lists, and all actions readable and usable across supported screen sizes and orientations, without unintended horizontal scrolling or content clipping.

## Acceptance Criteria

- The replaced homepage card displays `Anki AI Flashcards`, the specified description, and a Source code link to `https://github.com/hsairanen/ankiweb_cards`.
- Clicking the card's Read More link opens `dist/anki-ai-cards.html`. The page displays the specified main heading, document title, and category subheading.
- The detail page contains Project overview, Tech stack, Architecture, and Key Features sections with all supplied content, including all eight tech-stack entries, all five key features, and the indicated bold emphasis.
- The detail page's Source code link points to `https://github.com/hsairanen/ankiweb_cards`.
- The detail page's Back link returns to the Software development with AI homepage section, and its compass navigation retains working destinations.
- `dist/restful-api.html` is removed, with no redirect or compatibility page, and no internal HTML navigation links reference it.
- Verify the affected card and detail page on desktop, tablet, and mobile in portrait and landscape orientations. Text and actions remain readable and usable, with no unintended horizontal scrolling or content clipping.
- Verify locally using a static server serving the repository root, with the homepage at `/` and assets under `/dist/`. Local assets load successfully and the feature introduces no browser JavaScript errors.
