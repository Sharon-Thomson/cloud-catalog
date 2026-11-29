# Enterprise Cloud Service Catalog

## Developer Details
- Name: Sharon Susan Thomson
- Register Number: 2648053

## Project Description
A cloud service catalog built using Node.js and Express.js.

## Technologies Used
- HTML
- Node.js
- Express.js
- Vercel
- GitHub

## Local Port vs Cloud Port

During local development, the application uses port 8080 because the server defines process.env.PORT || 8080. When no PORT environment variable is provided, Node.js selects 8080, and the application can be accessed through http://localhost:8080. This makes testing predictable on a developer's computer. In production, Vercel manages the deployment environment and provides the port through its environment configuration when required. The same application reads that assigned value instead of forcing port 8080. This allows the Express application to run within Vercel's cloud infrastructure without a fixed local port. Therefore, one codebase supports both local development and cloud deployment automatically and consistently there.

## GitHub Repository
(https://github.com/Sharon-Thomson/cloud-catalog)

## Live Deployment
https://cloud-catalog-zeta.vercel.app/
