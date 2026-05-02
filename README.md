# Taskly — Team Task Manager

Taskly is a modern, responsive team task management application built with Vite, React, TanStack Start, and Supabase. 

## Features

- **Task & Status Tracking**: Track to-do, in-progress, and done tasks with priorities and due dates.
- **Role-Based Access Control**: Admins manage projects and members, while members focus on their work.
- **Live Dashboard**: See what's overdue, what's shipped, and what's next at a glance.
- **Supabase Integration**: Fully integrated with Supabase for real-time data, authentication, and database management.

## Tech Stack

- **Frontend**: React, Tailwind CSS, Radix UI components, Framer Motion
- **Routing & SSR**: TanStack Start / Router
- **Backend/BaaS**: Supabase (PostgreSQL, Auth, Edge Functions)
- **Build Tool**: Vite

## Getting Started

### Prerequisites

- Node.js (v18+)
- A Supabase Project

### Installation

1. Clone the repository:
   ```bash
   git clone <your-repo-url>
   cd <your-project-directory>
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Set up environment variables:
   Create a `.env` file in the root directory and add your Supabase credentials:
   ```env
   VITE_SUPABASE_URL="your-supabase-url"
   VITE_SUPABASE_PUBLISHABLE_KEY="your-anon-key"
   VITE_SUPABASE_PROJECT_ID="your-project-id"
   SUPABASE_URL="your-supabase-url"
   SUPABASE_PUBLISHABLE_KEY="your-anon-key"
   ```

4. Run the development server:
   ```bash
   npm run dev
   ```

## Deployment

This project is configured to be deployed easily to platforms like Railway or Vercel. 
Ensure you provide the necessary environment variables in your deployment platform settings.

## License

MIT License.
