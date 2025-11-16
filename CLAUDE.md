# CLAUDE.md - AI Assistant Guide for DARDEV Project

> **Last Updated:** 2025-11-16
> **Project:** DARDEV Corporate Website
> **Framework:** Drupal 10.2+
> **Primary Language:** French (fr)

## Table of Contents

1. [Project Overview](#project-overview)
2. [Architecture & Structure](#architecture--structure)
3. [Development Environment](#development-environment)
4. [Custom Code Organization](#custom-code-organization)
5. [Configuration Management](#configuration-management)
6. [Content Architecture](#content-architecture)
7. [Theming System](#theming-system)
8. [Development Workflows](#development-workflows)
9. [Coding Standards](#coding-standards)
10. [Common Tasks](#common-tasks)
11. [Important File Locations](#important-file-locations)
12. [Git Workflow](#git-workflow)
13. [Best Practices for AI Assistants](#best-practices-for-ai-assistants)

---

## Project Overview

### What is This Project?

DARDEV is a production-ready **Drupal 10 corporate/agency website** built for DARDEV (dardev.maroc@gmail.com). The site features:

- Portfolio showcase capabilities
- Service presentation and marketing
- Team member profiles
- Event management system
- Image galleries
- Newsletter integration (MailChimp)
- Contact forms and quote request system
- News/blog functionality

### Tech Stack

- **CMS:** Drupal 10.2+ (Standard profile)
- **Dependency Manager:** Composer 2.x
- **CLI Tool:** Drush 12.4
- **Default Language:** French (fr)
- **Version Control:** Git
- **Admin Theme:** Claro
- **Frontend Theme:** drdv_subtheme (extends dardev_theme)

### Site Metadata

- **Site Name:** DARDEV
- **Default Email:** dardev.maroc@gmail.com
- **Front Page:** /node/27
- **404 Page:** Default Drupal 404
- **403 Page:** Default Drupal 403

---

## Architecture & Structure

### Directory Structure

```
/home/user/dardev/
├── .editorconfig              # Code style standards
├── .git/                      # Version control
├── .gitattributes             # Git attributes configuration
├── .gitignore                 # Git ignore rules
├── README.md                  # Basic project info
├── composer.json              # PHP dependencies
├── composer.lock              # Locked dependency versions
├── config/
│   └── sync/                  # Configuration files (497 files)
├── vendor/                    # Composer dependencies (gitignored)
└── web/                       # Document root (publicly accessible)
    ├── core/                  # Drupal core (gitignored)
    ├── modules/
    │   ├── contrib/           # Contributed modules (gitignored)
    │   └── custom/            # Custom modules (10 modules) ✓ VERSION CONTROLLED
    ├── themes/
    │   ├── contrib/           # Contributed themes (gitignored)
    │   └── custom/            # Custom themes (2 themes) ✓ VERSION CONTROLLED
    ├── profiles/
    │   └── contrib/           # Contributed profiles (gitignored)
    ├── libraries/             # Third-party libraries (gitignored)
    ├── sites/
    │   └── default/
    │       ├── files/         # User-uploaded files (gitignored)
    │       └── settings.php   # Site settings (gitignored)
    ├── .htaccess              # Apache configuration (gitignored)
    ├── index.php              # Application entry point (gitignored)
    └── robots.txt             # Search engine directives (gitignored)
```

### What Gets Version Controlled

**DO VERSION:**
- `/config/sync/` - All configuration files
- `/web/modules/custom/` - Custom modules
- `/web/themes/custom/` - Custom themes
- `/web/profiles/custom/` - Custom profiles (if any)
- `composer.json` and `composer.lock`
- `.editorconfig`, `.gitignore`, `.gitattributes`
- `README.md` and documentation

**DO NOT VERSION:**
- `/vendor/` - Composer dependencies
- `/web/core/` - Drupal core
- `/web/modules/contrib/` - Contributed modules
- `/web/themes/contrib/` - Contributed themes
- `/web/sites/*/files/` - User uploads
- `/web/sites/*/*settings*.php` - Settings files (contain secrets)
- `/web/sites/*/*services*.yml` - Services files

---

## Development Environment

### Prerequisites

```bash
# Required software (typical versions)
- PHP 8.1+ with extensions:
  - gd, pdo_mysql, xml, mbstring, opcache, curl, zip
- MySQL 5.7+ or MariaDB 10.3+
- Apache 2.4+ or Nginx
- Composer 2.x
- Drush 12.4 (installed via Composer)
```

### Initial Setup

```bash
# 1. Clone the repository
git clone <repository-url> dardev
cd dardev

# 2. Install PHP dependencies
composer install

# 3. Configure database settings
# Copy and edit sites/default/settings.php
# (not in repo - create from settings.php example)

# 4. Import configuration
drush config:import -y

# 5. Clear cache
drush cr

# 6. Login as admin
drush uli
```

### Development Dependencies

Install development tools:

```bash
composer require --dev drush/drush
```

### Common Drush Commands

```bash
# Cache rebuild
drush cr

# Configuration export/import
drush config:export -y
drush config:import -y

# Database updates
drush updatedb -y

# User login link
drush uli

# Module enable/disable
drush en module_name -y
drush pmu module_name -y

# Clear specific cache
drush cc css-js
drush cc render
```

---

## Custom Code Organization

### Custom Modules (10 Total)

Located in: `/web/modules/custom/`

#### 1. **dardev_pagebuilder** (v2.0.1)
- **Purpose:** Visual page builder with drag-and-drop components
- **Dependencies:** IMCE
- **Key Files:**
  - Routing configurations
  - Custom templates
  - Services
  - Vendor libraries
- **Package:** Core DARDEV functionality

#### 2. **dardev_sliderlayer** (v2.0.1)
- **Purpose:** Advanced slider/layer management for hero sections
- **Key Files:**
  - Assets (CSS/JS)
  - Templates
  - Vendor libraries
- **Package:** Core DARDEV functionality

#### 3. **dardev_newsletter**
- **Purpose:** Email collection and newsletter distribution
- **Compatible:** Drupal 8/9/10
- **Structure:**
  - `dardev_newsletter.module` - Hook implementations
  - `dardev_newsletter.routing.yml` - Route definitions
  - `dardev_newsletter.links.menu.yml` - Menu links
  - `dardev_newsletter.install` - Installation hooks
  - `src/` - PHP classes
  - `templates/` - Twig templates
  - `assets/` - CSS/JS/images
  - `config/` - Default configuration
- **Package:** DARDEV

#### 4. **dardev_table**
- **Purpose:** Responsive table module
- **Project:** Originally developed for AUNADOR project
- **Dependencies:** Views, Views UI
- **Package:** INRA

#### 5. **dardev_view** (v2.0.0)
- **Purpose:** Custom view styles and display functionality
- **Dependencies:** Image module
- **Key Features:**
  - Custom display styles (drvowl carousel, drvgrid grid layouts)
  - Responsive configurations

#### 6. **dardevthemer** (v2.0.1)
- **Purpose:** Theme support and helper functions
- **Package:** dardev
- **Role:** Provides backend support for DARDEV themes

#### 7. **drdv_features** (v9.x)
- **Purpose:** Features bundle for DRDV theme
- **Functionality:**
  - Imports content types
  - Field configurations
  - View configurations
- **Dependencies:** Heavy dependencies on most contrib modules
- **Package:** DRDV-specific

#### 8. **drdv_themer** (v9.x)
- **Alternate Name:** dardev_hook_themer
- **Purpose:** Theme hooks and customizations for DRDV
- **Package:** dardev

#### 9. **md_manager**
- **Purpose:** Custom module for general site customizations
- **Compatible:** Drupal 10 only
- **Role:** Site-specific customizations and overrides

#### 10. **md_carousel**
- **Purpose:** Carousel functionality
- **Compatible:** Drupal 10 only
- **Role:** Carousel implementations across the site

### Custom Themes (2 Total)

Located in: `/web/themes/custom/`

#### 1. **dardev_theme** (v2.0.1) - BASE THEME
- **Base Theme:** None (standalone)
- **Package:** dardevthemes
- **Architecture:** Mobile-first, responsive
- **Regions:** 16 custom regions
- **Structure:**
  - `css/` - Stylesheets
  - `js/` - JavaScript files
  - `sass/` - SASS source files
  - `fonts/` - Custom fonts
  - `webfonts/` - Web fonts
  - `templates/` - Twig template overrides
  - `dardev_theme.libraries.yml` - Asset libraries
  - `dardev_theme.theme` - Preprocess functions

#### 2. **drdv_subtheme** (v2.0.0) - ACTIVE THEME ⭐
- **Base Theme:** dardev_theme
- **Package:** dardevthemes
- **Regions:** 17 (inherits 16 + adds "Contact")
- **Structure:**
  - `css/` - Custom stylesheets
  - `js/` - Custom JavaScript
  - `logo.png` - Site logo
  - `logo-white.png` - White variant
  - `screenshot.png` - Theme screenshot
  - `drdv_subtheme.libraries.yml` - Asset libraries
- **Libraries:**
  - `global-styling` - Main stylesheet library

---

## Configuration Management

### Configuration Location

All site configuration is stored in `/config/sync/` (497 files total).

### Configuration Types

1. **Site Configuration**
   - `system.site.yml` - Site metadata
   - `system.theme.yml` - Active themes
   - `system.performance.yml` - Performance settings (gitignored)

2. **Content Type Configuration**
   - `node.type.*.yml` - Content type definitions
   - `field.field.node.*.yml` - Field configurations
   - `field.storage.node.*.yml` - Field storage

3. **View Configuration**
   - `views.view.*.yml` - View definitions

4. **Block Configuration**
   - `block.block.*.yml` - Block placements

5. **Webform Configuration**
   - `webform.webform.*.yml` - Form definitions
   - `webform.webform_options.*.yml` - Form option lists

### Configuration Workflow

```bash
# Export configuration (after making changes in UI)
drush config:export -y

# Review changes
git diff config/sync/

# Commit configuration
git add config/sync/
git commit -m "Update configuration: [description]"

# On other environments, import configuration
drush config:import -y
drush cr
```

### Configuration Best Practices

1. **Always export configuration** after making changes in the UI
2. **Review diffs** before committing configuration changes
3. **Never edit configuration files directly** - use the Drupal UI
4. **Import configuration** before making changes on a new environment
5. **Commit configuration separately** from code changes when possible
6. **system.performance.yml is gitignored** - performance settings vary by environment

---

## Content Architecture

### Content Types (11 Custom Types)

All content types are configured in French and support:
- Main menu availability
- Submission information display
- Preview mode

| Machine Name | Label (French) | Purpose | Revisions |
|-------------|----------------|---------|-----------|
| `article` | Article | Standard blog posts | Default |
| `page` | Page | Basic pages | Default |
| `actualite` | Actualité | News/updates | ✓ Enabled |
| `portfolio` | Portfolio | Portfolio items | Default |
| `service` | Service | Services offered | Default |
| `team` | Team | Team member profiles | Default |
| `event` | Event | Event listings | Default |
| `banner` | Banner | Homepage/section banners | Default |
| `gallery` | Gallery | Photo galleries | Default |
| `location` | Location | Location/address info | Default |
| `testimonial` | Testimonial | Client testimonials | Default |

### Key Fields by Content Type

**Article:**
- `body` - Main content
- `field_post_gallery` - Image gallery
- Reference to taxonomies: category, tags

**Portfolio:**
- `field_portfolio_images` - Portfolio images
- Reference to taxonomy: portfolio_tags

**Service:**
- `body` - Service description
- `field_service_icon` - Service icon/image

**Team:**
- `field_team_image` - Team member photo
- `field_team_google` - Google+ link (legacy)

**Testimonial:**
- `field_testimonial_name` - Client name
- `field_testimonial_job` - Client job title

**Gallery:**
- `field_gallery_image` - Gallery images
- `body` - Gallery description

**Location:**
- `field_location_link` - Map/location link

### Taxonomies (4 Vocabularies)

| Machine Name | Label | Purpose | Weight |
|--------------|-------|---------|--------|
| `catalog` | Catalog | Product catalog | -10 (first) |
| `category` | Catégorie | Article categories | 0 |
| `tags` | Étiquettes | Article tags | 0 |
| `portfolio_tags` | Portfolio Tags | Portfolio categorization | 0 |

### Webforms (2 Forms)

#### 1. Contact Form (`contact`)
- **Title:** Contact Us
- **Status:** Open
- **Fields:**
  - Name (textfield)
  - Email (email)
  - Message (textarea)
- **Styling:** Bootstrap classes
- **Handlers:**
  - Email confirmation to submitter
  - Email notification to admin
- **Confirmation:** Redirect to front page with message
- **Access:** Anonymous + authenticated users

#### 2. Quote Request (`request_call_back`)
- **Title:** Get a free quote
- **Status:** Open
- **Fields:**
  - Your Name (textfield)
  - Your Email (email)
  - Phone Number (tel)
  - Choose Service (select)
- **Service Options:**
  - Website Development
  - Graphic Designing
  - Digital Marketing
  - App Development
- **Confirmation:** Page confirmation
- **Access:** Anonymous + authenticated users

---

## Theming System

### Theme Hierarchy

```
drdv_subtheme (ACTIVE - Frontend)
  ↓ extends
dardev_theme (Base Theme)
  ↓ extends
Stable9 (Drupal Core Base Theme)
```

### Regions (17 Total in drdv_subtheme)

Listed in render order:

1. `offcanvas` - After Offcanvas (mobile menu)
2. `topbar` - Topbar (top utility bar)
3. `language` - Language switcher
4. `quick_side` - Quick Side
5. `search` - Search form
6. `branding` - Site logo and name
7. `header_right` - Header Right
8. `breadcrumbs` - Breadcrumb navigation
9. `help` - Help messages
10. `main_menu` - Main navigation menu
11. `slideshow_content` - Slideshow/Hero
12. `before_content` - Before Content
13. `content_top` - Content Top
14. `content` - Main content (required)
15. `content_bottom` - Content Bottom
16. `sidebar_left` - Left Sidebar
17. `sidebar_right` - Right Sidebar
18. `after_content` - After Content
19. `highlighted` - Highlighted content
20. `footer_first` - Footer First
21. `copyright` - Copyright notice
22. `other` - Other content
23. `contact` - Contact (unique to drdv_subtheme)

### Theme Libraries

**drdv_subtheme/global-styling:**
- Main stylesheet library
- Loaded on all pages
- Located: `drdv_subtheme.libraries.yml`

### Template Override Locations

```
/web/themes/custom/drdv_subtheme/templates/
/web/themes/custom/dardev_theme/templates/
```

### Twig Template Naming Conventions

Follow Drupal standards:
- `page.html.twig` - Page template
- `node--{content-type}.html.twig` - Node type template
- `node--{content-type}--{view-mode}.html.twig` - Specific view mode
- `field--{field-name}.html.twig` - Field template
- `block--{block-id}.html.twig` - Block template

### View Display Modes

Custom display modes beyond default/teaser:
- `teaser_2` - Alternative teaser style
- `teaser_3` - Third teaser variation
- `token` - For token replacement

### Custom View Display Styles

Implemented via `dardev_view` module:

1. **drvowl** - Carousel/slider style
2. **drvgrid** - Grid layout style

Both styles are responsive and configurable.

---

## Development Workflows

### Adding a New Content Type

```bash
# 1. Create content type in UI
# Admin → Structure → Content types → Add content type

# 2. Add fields in UI
# Admin → Structure → Content types → [Type] → Manage fields

# 3. Configure display
# Admin → Structure → Content types → [Type] → Manage display

# 4. Export configuration
drush config:export -y

# 5. Commit changes
git add config/sync/
git commit -m "Add [content-type-name] content type"
```

### Adding a New Custom Module

```bash
# 1. Create module directory
mkdir -p web/modules/custom/my_module

# 2. Create .info.yml file
cat > web/modules/custom/my_module/my_module.info.yml << EOF
name: My Module
type: module
description: 'Description of my module'
core_version_requirement: ^10
package: Custom
EOF

# 3. Create .module file
touch web/modules/custom/my_module/my_module.module

# 4. Enable module
drush en my_module -y

# 5. Export configuration
drush config:export -y

# 6. Commit
git add web/modules/custom/my_module/
git add config/sync/
git commit -m "Add my_module custom module"
```

### Modifying an Existing Module

```bash
# 1. Make code changes in web/modules/custom/[module]/

# 2. Clear cache
drush cr

# 3. Update database if schema changed
drush updatedb -y

# 4. Export configuration if config changed
drush config:export -y

# 5. Test changes

# 6. Commit
git add web/modules/custom/[module]/
git add config/sync/ # if applicable
git commit -m "Update [module]: [description]"
```

### Creating a View

```bash
# 1. Create view in UI
# Admin → Structure → Views → Add view

# 2. Configure displays, fields, filters, sorts

# 3. Save view

# 4. Export configuration
drush config:export -y

# 5. Commit
git add config/sync/views.view.[view-name].yml
git commit -m "Add [view-name] view"
```

### Theming Workflow

```bash
# 1. Make changes in web/themes/custom/drdv_subtheme/
# - Edit CSS files in css/
# - Edit JS files in js/
# - Add/modify templates in templates/

# 2. Clear cache
drush cr

# 3. Test changes in browser

# 4. Commit
git add web/themes/custom/drdv_subtheme/
git commit -m "Theme: [description of changes]"
```

### Adding a Contributed Module

```bash
# 1. Require module via Composer
composer require drupal/module_name

# 2. Enable module
drush en module_name -y

# 3. Configure module (if needed)

# 4. Export configuration
drush config:export -y

# 5. Commit changes
git add composer.json composer.lock
git add config/sync/
git commit -m "Add module_name contrib module"
```

---

## Coding Standards

### EditorConfig Settings

The project uses `.editorconfig` to enforce coding standards:

```ini
root = true

# All files
[*]
end_of_line = LF
indent_style = space
indent_size = 2
charset = utf-8
trim_trailing_whitespace = true
insert_final_newline = true

# Composer files
[composer.{json,lock}]
indent_size = 4
```

### PHP Coding Standards

Follow Drupal Coding Standards:

1. **Indentation:** 2 spaces (not tabs)
2. **Line endings:** LF (Unix style)
3. **Character set:** UTF-8
4. **File ending:** Always include final newline
5. **Trailing whitespace:** Remove all trailing whitespace
6. **Composer files:** 4-space indentation

### File Naming Conventions

**Modules:**
- Machine name: lowercase, underscores
- File names: `{module_name}.{type}.{extension}`
- Examples:
  - `dardev_newsletter.info.yml`
  - `dardev_newsletter.module`
  - `dardev_newsletter.routing.yml`

**Themes:**
- Machine name: lowercase, underscores
- File names: `{theme_name}.{type}.{extension}`
- Examples:
  - `drdv_subtheme.info.yml`
  - `drdv_subtheme.libraries.yml`
  - `drdv_subtheme.theme`

### Class Naming Conventions

Follow PSR-4 autoloading:

```
Module: dardev_newsletter
Namespace: Drupal\dardev_newsletter
Path: web/modules/custom/dardev_newsletter/src/

Example class:
File: src/Form/NewsletterForm.php
Namespace: Drupal\dardev_newsletter\Form
Class: NewsletterForm
```

### Template Naming

- Use hyphens for multi-word separators
- Follow Drupal's template suggestion hierarchy
- Examples:
  - `page--front.html.twig`
  - `node--article--full.html.twig`
  - `field--field-image.html.twig`

---

## Common Tasks

### Clearing Cache

```bash
# Complete cache rebuild
drush cr

# Clear specific caches
drush cc css-js          # CSS and JavaScript
drush cc render          # Render cache
drush cc theme-registry  # Theme registry
```

### Managing Configuration

```bash
# Export all configuration
drush config:export -y

# Import all configuration
drush config:import -y

# Export specific configuration
drush config:get system.site

# Import specific configuration
drush config:set system.site page.front /node/27 -y

# Show configuration differences
drush config:status
```

### User Management

```bash
# Generate one-time login link
drush uli

# Generate login link for specific user
drush uli --name=admin

# Create new user
drush user:create newuser --mail="user@example.com" --password="password"

# Assign role
drush user:role:add "administrator" newuser

# Block user
drush user:block newuser

# Unblock user
drush user:unblock newuser
```

### Content Management

```bash
# Generate test content
drush devel-generate:content 50 --types=article

# Delete content
drush entity:delete node --bundle=article

# View content
drush entity:info node
```

### Module Management

```bash
# Enable module
drush en module_name -y

# Disable module
drush pmu module_name -y

# List enabled modules
drush pm:list --type=module --status=enabled

# Update database (after module update)
drush updatedb -y
```

### Database Operations

```bash
# Export database
drush sql:dump > backup.sql

# Import database
drush sql:cli < backup.sql

# Drop all tables (DANGEROUS)
drush sql:drop

# Run SQL query
drush sql:query "SELECT * FROM users LIMIT 5"
```

### Updating Drupal Core

```bash
# Update core via Composer
composer update drupal/core-recommended --with-dependencies

# Run database updates
drush updatedb -y

# Import configuration
drush config:import -y

# Clear cache
drush cr

# Commit changes
git add composer.json composer.lock
git commit -m "Update Drupal core to [version]"
```

---

## Important File Locations

### Configuration Files

| File | Location | Purpose |
|------|----------|---------|
| Site configuration | `/config/sync/system.site.yml` | Site metadata |
| Theme configuration | `/config/sync/system.theme.yml` | Active themes |
| Content types | `/config/sync/node.type.*.yml` | Content type definitions |
| Views | `/config/sync/views.view.*.yml` | View configurations |
| Webforms | `/config/sync/webform.webform.*.yml` | Form definitions |
| Blocks | `/config/sync/block.block.*.yml` | Block placements |

### Custom Code

| Code Type | Location | Version Controlled |
|-----------|----------|-------------------|
| Custom modules | `/web/modules/custom/` | ✓ Yes |
| Custom themes | `/web/themes/custom/` | ✓ Yes |
| Custom profiles | `/web/profiles/custom/` | ✓ Yes |
| Contrib modules | `/web/modules/contrib/` | ✗ No (Composer) |
| Contrib themes | `/web/themes/contrib/` | ✗ No (Composer) |

### Settings and Services

| File | Location | Version Controlled |
|------|----------|-------------------|
| Site settings | `/web/sites/default/settings.php` | ✗ No (contains secrets) |
| Local settings | `/web/sites/default/settings.local.php` | ✗ No |
| Services | `/web/sites/default/services.yml` | ✗ No |

### User Content

| Content Type | Location | Version Controlled |
|--------------|----------|-------------------|
| Public files | `/web/sites/default/files/` | ✗ No |
| Private files | `/web/sites/default/private/` | ✗ No |
| Temp files | `/web/sites/default/tmp/` | ✗ No |

### Dependencies

| Dependency Type | Location | Version Controlled |
|----------------|----------|-------------------|
| Composer vendor | `/vendor/` | ✗ No (Composer) |
| Drupal core | `/web/core/` | ✗ No (Composer) |
| Libraries | `/web/libraries/` | ✗ No (Composer) |

---

## Git Workflow

### Branching Strategy

This project uses feature branches with the naming convention:
```
claude/claude-md-{session-id}
```

Current branch: `claude/claude-md-mi1mrjfdtheb3klu-01YXRaLzaTxfh7HtpXVhxJEU`

### Commit Message Format

Use clear, descriptive commit messages:

```
[Type]: [Short description]

[Optional longer description]

Examples:
- Feature: Add testimonial content type
- Fix: Correct menu display on mobile
- Config: Update view filters for blog listing
- Theme: Improve responsive layout for tablets
- Module: Add email validation to newsletter form
- Update: Upgrade Drupal core to 10.2.5
```

### What to Commit

**Always commit:**
- Custom module code
- Custom theme code
- Configuration changes (`config/sync/`)
- `composer.json` and `composer.lock`
- Documentation updates

**Never commit:**
- `/vendor/` directory
- `/web/core/` directory
- `/web/modules/contrib/`
- `/web/themes/contrib/`
- User uploads (`/web/sites/*/files/`)
- Settings files (contain database credentials)
- Cache files or temporary files

### Push Workflow

```bash
# 1. Make changes
# ... edit files ...

# 2. Stage changes
git add path/to/changed/files

# 3. Commit with descriptive message
git commit -m "Type: Description"

# 4. Push to remote branch
git push -u origin claude/claude-md-mi1mrjfdtheb3klu-01YXRaLzaTxfh7HtpXVhxJEU
```

**IMPORTANT:** Branch names must:
- Start with `claude/`
- End with the session ID
- Otherwise push will fail with 403 HTTP error

### Retry Logic for Network Operations

For `git push`, `git fetch`, and `git pull`:
- Retry up to 4 times on network failures
- Use exponential backoff: 2s, 4s, 8s, 16s

Example:
```bash
# Try push with retries
git push -u origin [branch-name] || sleep 2 && \
git push -u origin [branch-name] || sleep 4 && \
git push -u origin [branch-name] || sleep 8 && \
git push -u origin [branch-name]
```

---

## Best Practices for AI Assistants

### Before Making Changes

1. **Understand the request fully** - Ask clarifying questions if needed
2. **Check existing code** - Review similar implementations in the codebase
3. **Read configuration** - Import and understand current site configuration
4. **Identify dependencies** - Check what modules/themes are affected

### When Writing Code

1. **Follow Drupal standards** - Use Drupal coding standards and best practices
2. **Use existing patterns** - Match the style of existing custom modules
3. **Leverage Drupal APIs** - Don't reinvent the wheel, use Drupal's APIs
4. **Add comments** - Document complex logic
5. **Handle errors** - Implement proper error handling
6. **Consider security** - Sanitize input, validate data, check permissions

### When Modifying Configuration

1. **Export configuration** - Always export after UI changes
2. **Review diffs** - Check what changed before committing
3. **Test imports** - Ensure configuration imports cleanly
4. **Commit separately** - Keep config commits separate from code when possible

### When Working with Themes

1. **Edit the subtheme** - Make changes in `drdv_subtheme`, not the base theme
2. **Use template suggestions** - Follow Drupal's template naming conventions
3. **Clear cache** - Always clear cache after template changes
4. **Test responsive** - Verify changes work on mobile, tablet, desktop
5. **Maintain regions** - Respect the existing region structure

### When Adding Dependencies

1. **Use Composer** - Always add modules via `composer require`
2. **Check compatibility** - Verify Drupal 10 compatibility
3. **Update lock file** - Commit both `composer.json` and `composer.lock`
4. **Document purpose** - Note why the dependency was added

### Testing Changes

1. **Clear cache** - Always `drush cr` after changes
2. **Test locally** - Verify functionality works as expected
3. **Check errors** - Review logs for errors or warnings
4. **Test permissions** - Verify appropriate role access
5. **Validate forms** - Test form validation and submission

### Git Operations

1. **Descriptive commits** - Write clear commit messages
2. **Atomic commits** - One logical change per commit
3. **Review before push** - Check `git status` and `git diff`
4. **Follow branch naming** - Use the prescribed branch format
5. **Handle conflicts** - Resolve merge conflicts carefully

### Documentation

1. **Update CLAUDE.md** - Keep this file current with significant changes
2. **Add code comments** - Document complex or non-obvious code
3. **Update README** - Keep user-facing documentation current
4. **Document APIs** - Use PHPDoc for functions and classes

### Common Pitfalls to Avoid

1. **Don't edit contrib code** - Never modify files in `/contrib/` directories
2. **Don't commit secrets** - Never commit settings files or credentials
3. **Don't skip exports** - Always export configuration after UI changes
4. **Don't ignore cache** - Clear cache after code/config changes
5. **Don't bypass APIs** - Use Drupal's APIs instead of direct database queries
6. **Don't hardcode** - Use configuration, variables, or constants
7. **Don't forget dependencies** - Update module dependencies when adding features

### File Operation Guidelines

When asked to modify files:

1. **Read first** - Always read a file before editing
2. **Edit existing** - Prefer editing existing files over creating new ones
3. **Match formatting** - Maintain consistent indentation and style
4. **Preserve structure** - Don't reorganize unless specifically asked
5. **Test after changes** - Verify the site still works

### Module Development Guidelines

When creating or modifying custom modules:

1. **Follow PSR-4** - Use correct namespacing and autoloading
2. **Implement hooks** - Use Drupal's hook system appropriately
3. **Use services** - Inject dependencies via dependency injection
4. **Add routing** - Define routes in `{module}.routing.yml`
5. **Define permissions** - Set up proper access control
6. **Create tests** - Add automated tests when possible
7. **Update .info.yml** - Keep module metadata current

### View Development Guidelines

When creating or modifying views:

1. **Use the UI** - Create views through the admin interface
2. **Export configuration** - Always export after creating/modifying
3. **Name descriptively** - Use clear, descriptive view names
4. **Add descriptions** - Document the view's purpose
5. **Optimize queries** - Use filters and relationships efficiently
6. **Consider caching** - Enable appropriate caching
7. **Test performance** - Verify views don't create performance issues

### Security Considerations

1. **Sanitize output** - Use Twig's auto-escaping or `Html::escape()`
2. **Validate input** - Use Form API validation
3. **Check permissions** - Implement proper access controls
4. **Prevent SQL injection** - Use database API, never raw SQL
5. **Avoid XSS** - Don't use `markup` render elements with user input
6. **Use CSRF tokens** - For forms that modify data
7. **Audit file uploads** - Validate file types and scan for malware

---

## Quick Reference

### Most Common Commands

```bash
# Development workflow
drush cr                    # Clear cache
drush config:export -y      # Export configuration
drush config:import -y      # Import configuration
drush uli                   # Get admin login link

# Module operations
drush en [module] -y        # Enable module
drush pmu [module] -y       # Uninstall module
drush pm:list               # List modules

# Content operations
drush devel-generate:content 50  # Generate test content

# Database operations
drush sql:dump > backup.sql      # Backup database
drush sql:cli < backup.sql       # Restore database

# Update operations
composer update drupal/core-recommended --with-dependencies
drush updatedb -y
```

### Key Module Packages

- **DARDEV:** Core custom functionality
- **INRA:** INRA project-specific modules
- **Custom:** General custom modules
- **dardevthemes:** DARDEV theme system

### View Display Styles

- **drvowl:** Carousel/slider
- **drvgrid:** Grid layout

### Critical Directories

- **Config:** `/config/sync/`
- **Custom modules:** `/web/modules/custom/`
- **Custom themes:** `/web/themes/custom/`
- **User files:** `/web/sites/default/files/`

---

## Troubleshooting

### Common Issues

**Cache issues:**
```bash
drush cr
```

**Configuration sync issues:**
```bash
drush config:import -y --partial
```

**Module conflicts:**
```bash
drush pm:list --status=enabled
drush pmu [problematic_module] -y
```

**Permission issues:**
```bash
# Fix file permissions (Linux/Mac)
sudo chown -R www-data:www-data web/sites/default/files
sudo chmod -R 755 web/sites/default/files
```

**Database out of sync:**
```bash
drush updatedb -y
drush cr
```

---

## Additional Resources

### Drupal Documentation

- [Drupal 10 Documentation](https://www.drupal.org/docs/10)
- [Drupal API Reference](https://api.drupal.org/)
- [Drupal Coding Standards](https://www.drupal.org/docs/develop/standards)

### Drush Documentation

- [Drush Commands](https://www.drush.org/latest/commands/)
- [Drush 12 Documentation](https://www.drush.org/12.x/)

### Composer Documentation

- [Composer Documentation](https://getcomposer.org/doc/)
- [Using Composer with Drupal](https://www.drupal.org/docs/develop/using-composer)

---

## Contact & Support

**Project Email:** dardev.maroc@gmail.com

For questions about this documentation or the codebase, refer to:
1. This CLAUDE.md file
2. Drupal.org documentation
3. Module-specific README files in `/web/modules/custom/`

---

**Document Version:** 1.0
**Last Updated:** 2025-11-16
**Maintained By:** AI Assistant Analysis
