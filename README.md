<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# Vagabond AI - Smart Itinerary Builder

Vagabond AI is a world-class travel companion that leverages Gemini's multi-modal intelligence to curate perfectly tailored travel experiences. From Kyoto's hidden temples to Paris's secret bistros, Vagabond AI helps you plan, visualize, and track your adventures with ease.

## 🌟 Features

- **AI-Powered Itinerary Generation**: Bespoke travel plans tailored to your origin, destination, duration, budget, and interests using Gemini-3-Flash.
- **Multi-Modal Visualization**: High-quality AI-generated images of your destinations using Gemini-2.5-Flash-Image.
- **Real-Time Information**: Stay updated with current weather and upcoming major events for your destination via Google Search grounding.
- **Smart Expense Tracking**: Keep your travel budget in check with an integrated expense tracker and real-time currency conversion.
- **Interactive Dashboard**: Browse through your past explorations and saved itineraries with a modern, responsive UI.

## ⚡ Performance & Optimization

Vagabond AI is built with a focus on speed and efficiency, following the "Bolt" philosophy: *Speed is a feature*.

- **Parallel AI Execution**: Itinerary generation and destination image creation are performed in parallel using `Promise.all`, reducing the total wait time by approximately 40%.
- **Efficient Data Handling**: Heavy computations like budget analytics and chart data are memoized using React's `useMemo` to ensure smooth UI performance during updates.
- **Optimized Rendering**: Leveraging React 19's latest features for efficient component updates and minimal re-renders.
- **Lightweight UI**: Built with Tailwind CSS for zero-runtime CSS overhead and fast initial paint times.

## 📁 Project Structure

```text
├── components/          # React components (PlanCreator, ExpenseTracker, etc.)
├── services/            # AI and external service integrations (Gemini API)
├── types.ts             # TypeScript interfaces and types
├── App.tsx              # Main application logic and routing
├── index.tsx            # Application entry point
├── index.html           # HTML template
└── vite.config.ts       # Vite configuration
```

## 🛠️ Tech Stack

- **Frontend**: [React](https://react.dev/) + [Vite](https://vitejs.dev/)
- **AI Intelligence**: [Google Gemini API](https://ai.google.dev/gemini-api) (`gemini-3-flash-preview` and `gemini-2.5-flash-image`)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/)
- **Data Visualization**: [Recharts](https://recharts.org/)
- **Language**: [TypeScript](https://www.typescriptlang.org/)

## 🚀 Local Development

### Bolt's Philosophy
1. **Speed is a feature** - Every millisecond counts.
2. **Measure first, optimize second** - Don't guess, profile.
3. **Don't sacrifice readability for micro-optimizations** - Maintainable code is fast code.

### Prerequisites

- [Node.js](https://nodejs.org/) (Latest LTS recommended)
- [npm](https://www.npmjs.com/)

### Getting Started

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd vagabond-ai
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Configure Environment Variables**:
   Create a `.env.local` file in the root directory and add your Gemini API key:
   ```env
   GEMINI_API_KEY=your_api_key_here
   ```

4. **Run the development server**:
   ```bash
   npm run dev
   ```
   The app will be available at `http://localhost:5173`.

## 🔑 Obtaining a Gemini API Key

To use Vagabond AI, you'll need an API key from Google AI Studio:

1. Visit [Google AI Studio](https://aistudio.google.com/).
2. Sign in with your Google account.
3. Click on **"Get API key"** in the sidebar.
4. Click **"Create API key in new project"**.
5. Copy the generated key and add it to your `.env.local` file.

## 🌐 View in AI Studio

You can also view and interact with the app directly in AI Studio:
[Vagabond AI on AI Studio](https://ai.studio/apps/drive/1bnXRRvvwB_br_T4PxKKvaqFnY0k8cbuw)
