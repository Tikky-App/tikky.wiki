# Tech Stack for Tikky

| Layer            | Technology          | Description |
|------------------|---------------------|-------------|
| **Frontend**     | SvelteKit           | A modern framework for building fast, reactive web applications with a component-based architecture. |
| **Backend**      | Appwrite Cloud      | An open-source backend-as-a-service that provides a suite of features like authentication, database management, and file storage. |
| **Language**     | TypeScript          | A typed superset of JavaScript that provides static typing, enhancing developer productivity and code quality. |
| **Hosting**      | Cloudflare Pages    | A platform for deploying static sites with fast performance and automatic scaling, leveraging Cloudflare's CDN. |
| **Styling**      | Tailwind CSS & DaisyUI | A utility-first CSS framework (Tailwind CSS) combined with a component library (DaisyUI) for building responsive and modern designs quickly. |
| **Build Tool**   | Vite                | A fast development server and build tool that works seamlessly with SvelteKit, enabling rapid development and hot module replacement. |
| **Deployment**   | Cloudflare Pages    | Automatic deployment of the frontend application when changes are pushed to the connected repository, without needing a separate deployment file. |

## Overview of Cloudflare Pages
- **Cloudflare Pages** provides a simple and efficient way to host your static websites or frontend applications. It automatically builds and deploys your project from your GitHub repository, allowing you to focus on development without manual deployment processes.
- **Key Features**:
  - **Automatic Builds**: Every push to your connected repository triggers a new build and deployment, keeping your live site up to date.
  - **Global CDN**: Content is delivered via Cloudflare's global network, ensuring fast load times for users worldwide.
  - **Custom Domains**: Easily configure custom domains with SSL support for secure connections.
