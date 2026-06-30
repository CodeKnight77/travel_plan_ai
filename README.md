<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# ⚡ Vagabond AI - Smart Itinerary Builder

Vagabond AI is a world-class travel companion that leverages Gemini's multi-modal intelligence to curate perfectly tailored travel experiences. From Kyoto's hidden temples to Paris's secret bistros, Vagabond AI helps you plan, visualize, and track your adventures with ease.

## 🌟 Features

- **AI-Powered Itinerary Generation**: Bespoke travel plans tailored to your origin, destination, duration, budget, and interests.
- **Multi-Modal Visualization**: High-quality AI-generated images of your destinations to inspire your journey.
- **Real-Time Information**: Stay updated with current weather and upcoming major events for your destination.
- **Smart Expense Tracking**: Keep your travel budget in check with an integrated expense tracker and real-time currency conversion.
- **Interactive Dashboard**: Browse through your past explorations and saved itineraries.

## ⚡ Performance & Optimization

Vagabond AI is built with a focus on speed and efficiency. Key optimizations include:

- **Parallel AI Execution**: Independent AI service calls (itinerary generation and destination visualization) are executed in parallel using `Promise.all`, reducing user wait time by approximately 40%.
- **Gemini Flash Models**: Utilizes `gemini-3-flash-preview` and `gemini-2.5-flash-image` for high-speed, low-latency intelligence.
- **Efficient Data Handling**: Custom JSON repair logic ensures robust handling of AI-generated content even under token limits.
- **Optimized Re-renders**: Strategic component design and state management to ensure a smooth, high-performance user experience.

## 📁 Project Structure

```text
├── components/          # React components (ExpenseTracker, ItineraryDisplay, etc.)
├── services/            # AI and API services (Gemini integration)
├── types.ts             # TypeScript interface definitions
├── App.tsx              # Main application entry point and routing
├── index.tsx            # React DOM mounting
├── index.html           # HTML template
├── vite.config.ts       # Vite configuration and build settings
└── README.md            # You are here!
```

## 🛠️ Tech Stack

- **Frontend**: [React](https://react.dev/) + [Vite](https://vitejs.dev/)
- **AI Intelligence**: [Google Gemini API](https://ai.google.dev/gemini-api) (`gemini-3-flash-preview` and `gemini-2.5-flash-image`)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/)
- **Data Visualization**: [Recharts](https://recharts.org/)
- **Language**: [TypeScript](https://www.typescriptlang.org/)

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
   GEMINI_API_KEY=your_api_key_here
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

---
*⚡ Bolt Philosophy: Speed is a feature. Every millisecond counts. Measure first, optimize second.*
