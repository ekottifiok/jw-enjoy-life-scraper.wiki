# Architecture & Design

The project is structured into two main projects: **Console** (Presentation Layer) and **Lib** (Core Domain & Infrastructure).

## Core Components

### 1. `ConsoleLogger` (`Console/ConsoleLogger.cs`)
Wraps `Spectre.Console` functionality behind the `ILogger` interface.
* Provides rich terminal prompts (`SelectionPrompt`, `TextPrompt`).
* Automatically escapes raw strings using `Markup.Escape()` to avoid markup parsing errors on scraped media titles.

### 2. `WebScraper` (`Lib/Services/WebScraper.cs`)
Handles all external requests using `ParallelOptions` to concurrently scrape:
1. HTML pages for section JSON endpoints.
2. Section JSON endpoints for media asset metadata.
3. Actual media files based on chosen resolution parameters.

### 3. `CacheService` (`Lib/Services/CacheService.cs`)
Saves JSON API metadata to disk under `.cache/`. Subsequent runs load these files locally, significantly reducing HTTP overhead and preventing rate limiting.

### 4. `ConfigurationService` (`Lib/Services/ConfigurationService.cs`)
Parses `config.json` at launch and constructs templated endpoint URLs for language-specific scraping.

## Flow Diagram