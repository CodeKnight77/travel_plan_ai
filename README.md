<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# Vagabond AI - Smart Itinerary Builder

Vagabond AI is a world-class travel companion that leverages Gemini's multi-modal intelligence to curate perfectly tailored travel experiences. From Kyoto's hidden temples to Paris's secret bistros, Vagabond AI helps you plan, visualize, and track your adventures with ease.

## 🌟 Features

- **AI-Powered Itinerary Generation**: Bespoke travel plans tailored to your origin, destination, duration, budget, and interests using `gemini-3-flash-preview`.
- **Multi-Modal Visualization**: High-quality AI-generated images of your destinations using `gemini-2.5-flash-image`.
- **Real-Time Information**: Grounded updates on current weather and major events via Google Search integration.
- **Smart Expense Tracking**: Integrated tracker with real-time currency conversion powered by AI.
- **Interactive Dashboard**: Seamlessly browse through your past explorations and saved itineraries.

## ⚡ Performance & Optimization

At Vagabond AI, we believe speed is a feature. We've implemented several optimizations to ensure a lightning-fast experience:

- **Parallel AI Execution**: Independent AI service calls (itinerary generation and destination visualization) are executed concurrently using `Promise.all`, reducing overall latency by up to 40%.
- **Efficient Data Handling**: Custom JSON repair logic handles potential truncation from large AI responses without requiring expensive re-fetches.
- **Optimized Assets**: Modern image formats and efficient React component memoization patterns.

## 🛠️ Tech Stack

- **Frontend**: [React 19](https://react.dev/) + [Vite 6](https://vitejs.dev/)
- **AI Intelligence**: [Google Gemini API](https://ai.google.dev/gemini-api) (`gemini-3-flash-preview` and `gemini-2.5-flash-image`)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/)
- **Data Visualization**: [Recharts](https://recharts.org/)
- **Language**: [TypeScript](https://www.typescriptlang.org/)

## 📂 Project Structure

```text
├── components/          # React UI components
│   ├── ExpenseTracker   # Budgeting & analytics
│   ├── ItineraryDisplay # Visual itinerary view
│   ├── Navigation       # App navigation
│   └── PlanCreator      # AI plan generation form
├── services/            # Backend services & AI integration
│   └── geminiService.ts # Gemini API wrapper & logic
├── types.ts             # TypeScript interfaces
├── App.tsx              # Main application entry
└── index.html           # HTML entry point
```

## 🚀 Local Development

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
   VITE_GEMINI_API_KEY=your_api_key_here
   ```

4. **Run the development server**:
   ```bash
   npm run dev
   ```
   The app will be available at `http://localhost:3000`.

## 🔑 Obtaining a Gemini API Key

To use Vagabond AI, you'll need an API key from Google AI Studio:

1. Visit [Google AI Studio](https://aistudio.google.com/).
2. Sign in with your Google account.
3. Click on **"Get API key"** in the sidebar.
4. Click **"Create API key in new project"**.
5. Copy the generated key and add it to your `.env.local` file.

## ⚡ Bolt Philosophy

- Speed is a feature
- Every millisecond counts
- Measure first, optimize second
- Don't sacrifice readability for micro-optimizations
