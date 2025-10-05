# Personal Portfolio - Drupal Backend

## Setup Instructions

1. Clone this repository
2. Install Lando
3. Run `lando start`
4. Import database: `lando db-import drupal-database-backup.sql`
5. Access admin: `lando drush uli`

## API Endpoints

- Pages: `/jsonapi/node/page`
- Projects: `/jsonapi/node/project`  
- Blog Posts: `/jsonapi/node/article`

## Content Types

- **Page**: For static pages (Home, About)
- **Project**: Portfolio projects with fields for title, description, image, URL
- **Blog Post**: Blog entries

## Technologies Used

- Drupal 10
- Lando (local development)
- JSON:API module
- MySQL database