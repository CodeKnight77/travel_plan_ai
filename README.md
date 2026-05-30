<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# ⚡ Vagabond AI - Smart Itinerary Builder

Vagabond AI is a high-performance travel companion that leverages Gemini's multi-modal intelligence to curate perfectly tailored travel experiences. From Kyoto's hidden temples to Paris's secret bistros, Vagabond AI helps you plan, visualize, and track your adventures with lightning speed.

## 🌟 Features

- ⚡ **Instant Itinerary Generation**: Bespoke travel plans tailored to your origin, destination, duration, budget, and interests using Gemini-3-flash.
- 🖼️ **Multi-Modal Visualization**: High-quality AI-generated images of your destinations using Gemini-2.5-flash-image to inspire your journey.
- 🌐 **Real-Time Grounding**: Stay updated with current weather and upcoming major events for your destination.
- 📊 **Smart Expense Tracking**: Keep your travel budget in check with an integrated expense tracker and real-time currency conversion.
- 📂 **Interactive Dashboard**: Browse through your past explorations and saved itineraries in a sleek, responsive interface.

## 🚀 Performance & Optimization

Vagabond AI is built with a "Performance First" mindset:

- **Parallel AI Execution**: Itinerary generation and destination image synthesis are executed concurrently using `Promise.all`, reducing total latency by up to 50%.
- **Efficient Data Handling**: Expensive analytics and budget visualizations are memoized using `useMemo` to ensure smooth UI interactions even with large datasets.
- **Optimized Rendering**: Constants are lifted outside component render cycles to minimize memory allocation and GC pressure.
- **Async Resource Fetching**: Real-time information and exchange rates are fetched asynchronously to keep the main thread unblocked.

## 🛠️ Tech Stack

- **Frontend**: [React 19](https://react.dev/) + [Vite](https://vitejs.dev/) for ultra-fast builds and HMR.
- **AI Intelligence**: [Google Gemini API](https://ai.google.dev/gemini-api) (`gemini-3-flash-preview` and `gemini-2.5-flash-image`).
- **Styling**: [Tailwind CSS](https://tailwindcss.com/) for a utility-first, performant UI.
- **Data Visualization**: [Recharts](https://recharts.org/) for responsive, hardware-accelerated charts.
- **Language**: [TypeScript](https://www.typescriptlang.org/) for robust, type-safe development.

## 📂 Project Structure

- `/components`: Modular UI components (Navigation, PlanCreator, ItineraryDisplay, ExpenseTracker).
- `/services`: Core service layer for Gemini API integration and utility functions.
- `/types.ts`: Centralized TypeScript interfaces and types.
- `App.tsx`: Main application controller and routing logic.
- `index.tsx`: Application entry point.

## ⚡ Bolt Philosophy

> "Speed is a feature. Every millisecond counts. Measure first, optimize second."

Vagabond AI follows the Bolt philosophy of maintaining a lean, fast, and responsive codebase without sacrificing readability or maintainability.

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
