# ChatGPT Clone

This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, clone the repository and install dependencies:

```bash
git clone <repository-url>
cd <project-directory>
npm install
```

### Run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to see your ChatGPT Clone in action.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

### Environment Variables

To set up authentication and API integration, you need to configure the following environment variables in a `.env.local` file:

```env
AUTH_URL=           # The URL for your authentication server
AUTH_SECRET=        # Authentication secret key
AUTH_GOOGLE_ID=     # Google OAuth Client ID
AUTH_GOOGLE_SECRET= # Google OAuth Client Secret
AUTH_GITHUB_ID=     # GitHub OAuth Client ID
AUTH_GITHUB_SECRET= # GitHub OAuth Client Secret
OPENAI_API_KEY=     # Your OpenAI API key for integrating GPT capabilities
FIREBASE_SERVICE_ACCOUNT_KEY= # Firebase Service Account Key
```

### Website Link

The live version of the application will be available at:  
[https://your-chatgpt-clone.vercel.app](https://your-chatgpt-clone.vercel.app)

## Features

- **Real-time Chat:** Leverages OpenAI's API to provide AI-powered conversational capabilities.
- **Authentication:** Supports Google and GitHub login for user authentication.
- **Modern Stack:** Built using Next.js 15 and React 19 for performance and scalability.
- **Responsive Design:** Optimized for all screen sizes with TailwindCSS.

## Learn More

To learn more about the tools and technologies used in this project, check out the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - Learn about Next.js features and API.
- [React Documentation](https://reactjs.org/docs/getting-started.html) - Learn about React and its features.
- [OpenAI API Documentation](https://platform.openai.com/docs/) - Explore OpenAI's API for AI-powered applications.
- [Vercel Deployment](https://vercel.com/docs) - Guide to deploying your Next.js app on Vercel.

## Deploy on Vercel

The easiest way to deploy your ChatGPT Clone is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme).

Check out the [Next.js Deployment Documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.

---

**Happy coding!**
