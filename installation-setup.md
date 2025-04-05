# Installation and Setup Guide

This document provides detailed instructions for setting up and running the Civil Rights History Project application.

## System Requirements

Before you begin, ensure your system meets the following requirements:

- **Node.js**: v14.0.0 or higher
- **npm**: v6.0.0 or higher (comes with Node.js) or **yarn**: v1.22.0 or higher
- **Git**: For cloning the repository

## Installation Steps

### 1. Clone the Repository

```bash
git clone https://github.com/jsovelove/civil-rights-history-project.git
cd civil-rights-history-project
```

### 2. Install Dependencies

Using npm:
```bash
npm install
```

Or using yarn:
```bash
yarn
```

### 3. Environment Configuration

Create a `.env` file in the root directory with the following environment variables:

```
# OpenAI API configuration
VITE_OPENAI_API_KEY=your_openai_api_key
```

#### Obtaining API Keys

- **OpenAI API Key**: 
  1. Create an account at [OpenAI](https://platform.openai.com/)
  2. Navigate to the API section
  3. Generate a new API key
  4. Copy the key to your `.env` file

### 4. Start the Development Server

Using npm:
```bash
npm run dev
```

Or using yarn:
```bash
yarn dev
```

The application will be available at [http://localhost:5173](http://localhost:5173) (Vite's default port).

## Firebase Configuration

The application uses Firebase for authentication and data storage. The default configuration connects to the project's shared database, which is already set up and ready to use. No additional Firebase setup is required for basic usage and development.