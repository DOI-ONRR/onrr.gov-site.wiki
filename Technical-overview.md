# Description 
 
This document provides a high level overview of the various technologies we use to implement our solution for the Office of Natural Resources and Revenue. 
 
# Architecture 
 
We use [Directus](https://directus.io/), [VueJs](https://vuejs.org/), [PostgreSQL](https://www.postgresql.org/), and [Cloud.gov](https://cloud.gov/) as our architectural design framework. This provide us the ability to use a very modular approach to achieving some of our design goals such as: 
 
- Easily update content via CMS 
- Security 
- Performance 
 
## Development environment 
 
- [VueJs](https://vuejs.org/) - Static site generator and our development environment setup 
- [PostgreSQL](https://www.postgresql.org/) - Provides the backend database that the CMS connects to 
- [GitHub Actions](https://github.com/features/actions) - CI/CD (Continuous Integration and Continuous Deployment) tool built into GitHub. It allows us to automate tasks, such as building, testing, and deploying your website, directly from our repository
- [Directus](https://directus.io/) - Open source headless CMS 
 
## Frontend overview 
 
- [VueJs](https://vuejs.org/) - Frontend of application 
- [VuetifyJs](https://vuetifyjs.com/en/) - UI Library with beautifully handcrafted Material Components 
- [Apollo Client](https://www.apollographql.com/docs/react/) - Connect to our backend graphql server 
- [Sass](https://sass-lang.com/) - CSS with super powers
 
## API/Backend overview 
 
- [Directus](https://directus.io/) - Provides Out of the box and custom API endpoints 
- [PostgresSql](https://www.postgresql.org/) - Database 
- [Cloud.gov](https://cloud.gov/) - Hosting solution 
 
## Development tool kit
 
- [VS Code](https://code.visualstudio.com/) - Open source code editor 
- [Node.js](https://nodejs.org/en/) - open-source, cross-platform JavaScript runtime environment 
- [NPM](https://www.npmjs.com/) - node package manager 
- [Git](https://git-scm.com/) - Open source version control 
- [Docker](https://www.docker.com/) - Platform designed to help developers build, share, and run modern applications 
- [Cloud Foundry CLI]() - Utility for managing cloud.gov apps and services
