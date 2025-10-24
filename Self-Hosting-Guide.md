# PeerShare - Self-Hosting Guide

## Overview
PeerShare is a decentralized forum application built with Next.js that allows you to create, share, and own your content without depending on a central server. All content is stored locally in your browser, giving you complete control over your data.

## Prerequisites
- Node.js (v18 or higher)
- npm (v8 or higher)

## Getting Started

### 1. Installation
```bash
# Clone or copy the project files
npm install
```

### 2. Environment Variables
For full functionality including AI features, create a `.env.local` file in the project root:

```bash
# Google AI API Key for Genkit integration
# Get your API key from https://aistudio.google.com/
GOOGLE_GENAI_API_KEY=your_google_ai_api_key_here
```

> **Note**: The application will work without this key, but AI features will be disabled.

### 3. Development Server
To run the development server:
```bash
npm run dev
```
The application will be available at `http://localhost:9002`

### 4. Production Build
To build the application for production:
```bash
npm run build
```

### 5. Production Server
To start the production server:
```bash
npm run start
```
The application will be available at `http://localhost:3000`

## Genkit AI Integration
The application uses Genkit with Google's AI (specifically Gemini 2.5 Flash model) for AI features. To set up the Genkit service:

1. Get an API key from [Google AI Studio](https://aistudio.google.com/)
2. Add the `GOOGLE_GENAI_API_KEY` to your environment variables
3. The application is configured to use `googleai/gemini-2.5-flash` as the default model

If you don't have an API key, the AI features will be disabled but the rest of the application will work normally.

## Self-Hosting Options
You can host this application on various platforms:

### Vercel (Recommended)
1. Push your code to a Git repository
2. Connect your repository to [Vercel](https://vercel.com)
3. Add your environment variables in the Vercel dashboard
4. Deploy

### Other Platforms
The application is compatible with any hosting platform that supports Next.js applications:
- Netlify
- AWS (with Amplify or EC2)
- Google Cloud Platform
- Any Node.js server

## Features
- Local-first architecture with data stored in browser's localStorage
- Import/export archives as JSON files
- Markdown editor with real-time preview
- Search functionality
- Multiple archives support
- Privacy-focused (no external servers required for basic functionality)
- AI-powered features (with API key)

## Architecture
- Framework: Next.js (with App Router)
- Language: TypeScript
- UI: React with Tailwind CSS
- Components: shadcn/ui
- Markdown rendering: Marked and DOMPurify
- Icons: Lucide React