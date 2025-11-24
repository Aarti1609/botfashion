# 🌤👕 Fashion Weather Assistant

A modern AI-powered web application that combines real-time weather data with intelligent outfit recommendations using voice and text input. Built with React, TypeScript, and powered by Google's Gemini AI.

![Fashion Weather Assistant](https://img.shields.io/badge/Status-Live-brightgreen)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat&logo=vercel&logoColor=white)

## 🎯 *Aim & Purpose*

The Fashion Weather Assistant aims to solve the daily dilemma of "What should I wear today?" by combining:
- *Real-time weather data* from any location worldwide
- *AI-powered outfit recommendations* tailored to current conditions
- *Multi-language voice input* (English, Japanese, Korean, Chinese)
- *Intelligent conversation capabilities* for personalized fashion advice

## ✨ *Key Features*

### 🎤 *Advanced Voice Recognition*
- *Multi-language Support*: English, Japanese (日本語), Korean (한국어), Chinese (中文)
- *Real-time Transcription*: See your words as you speak
- *Confidence Scoring*: Audio quality feedback
- *Production-ready*: Works on HTTPS deployments

### 🌍 *Weather Integration*
- *Global Coverage*: Weather data for any city worldwide
- *Real-time Updates*: Current conditions, temperature, humidity, wind speed
- *Smart Debouncing*: Efficient API calls with 800ms debouncing
- *Visual Weather Icons*: Intuitive weather representation

### 🤖 *AI-Powered Recommendations*
- *Gemini AI Integration*: Google's latest AI for intelligent responses
- *Contextual Suggestions*: Considers weather, temperature, and user preferences
- *Conversational Interface*: Natural language processing for personalized advice
- *Smart Memory*: Maintains conversation context

### 💬 *Intelligent Chat System*
- *Dual Input Methods*: Voice + Text input
- *Conversation History*: Persistent chat sessions
- *Smart Error Handling*: Graceful fallbacks and user feedback
- *Real-time Processing*: Instant responses and suggestions

## 🛠 *Tech Stack*

### *Frontend Framework*
- *React 18* with TypeScript for type safety
- *Vite* for fast development and optimized builds
- *Tailwind CSS* for modern, responsive styling

### *APIs & Services*
- *OpenWeather API* - Real-time weather data
- *Google Gemini AI* - Intelligent outfit recommendations
- *Supabase Edge Functions* - Serverless backend processing
- *Web Speech API* - Browser-native voice recognition

### *State Management & Optimization*
- *React Hooks* (useState, useEffect, useCallback, useRef)
- *Custom Hooks* for speech recognition logic
- *Debouncing* for efficient API calls
- *Error Boundaries* for robust error handling

### *Deployment & Infrastructure*
- *Vercel* for hosting and deployment
- *HTTPS* secure connections for voice input
- *Edge Functions* for low-latency processing
- *TypeScript* for enhanced developer experience

## 🏗 *Architecture Overview*


┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   React App     │    │  Supabase Edge   │    │   External APIs │
│                 │    │   Functions      │    │                 │
│ ┌─────────────┐ │    │                  │    │ ┌─────────────┐ │
│ │ Voice Input │ │───▶│  Fashion         │───▶│ │ Gemini AI   │ │
│ └─────────────┘ │    │  Assistant       │    │ └─────────────┘ │
│ ┌─────────────┐ │    │  Function        │    │ ┌─────────────┐ │
│ │ Weather UI  │ │◄───│                  │◄───│ │OpenWeather  │ │
│ └─────────────┘ │    │                  │    │ │     API     │ │
│ ┌─────────────┐ │    └──────────────────┘    │ └─────────────┘ │
│ │ Chat System │ │                             └─────────────────┘
│ └─────────────┘ │
└─────────────────┘


## 🚀 *Getting Started*

### *Prerequisites*
- Node.js 18+ 
- npm or yarn
- OpenWeather API key
- Google Gemini API key
- Supabase account

### *Installation*

1. *Clone the repository*
bash
git clone https://github.com/yourusername/fashion-weather-assistant.git
cd fashion-weather-assistant


2. *Install dependencies*
bash
npm install
# or
yarn install


3. *Environment Setup*
Create a .env.local file:
env
# OpenWeather API
VITE_OPENWEATHER_API_KEY=your_openweather_api_key

# Supabase Configuration
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key

# Gemini AI (configured in Supabase Edge Function)
GEMINI_API_KEY=your_gemini_api_key


4. *Supabase Edge Function Setup*
sql
-- Create the edge function
supabase functions new fashion-assistant

-- Deploy the function
supabase functions deploy fashion-assistant --project-ref your-project-ref


5. *Start Development Server*
bash
npm run dev
# or
yarn dev


6. *Build for Production*
bash
npm run build
# or
yarn build


## 🎯 *API Integration Details*

### *OpenWeather API Implementation*
- *Endpoint*: Current Weather Data API
- *Features*: Temperature, humidity, wind speed, weather descriptions
- *Optimization*: Debounced location changes (800ms delay)
- *Error Handling*: Graceful fallbacks for invalid locations

### *Google Gemini AI Integration*
- *Model*: Gemini-1.5-Flash for fast responses
- *Features*: Context-aware outfit recommendations
- *Prompting*: Optimized prompts for fashion advice
- *Safety*: Built-in content filtering and safety measures

### *Web Speech API Usage*
- *Browser Support*: Chrome, Edge, Safari (production HTTPS required)
- *Languages*: Multi-language support with auto-detection
- *Configuration*: Optimized for accuracy with interimResults and maxAlternatives

## 📱 *Features in Detail*

### *Voice Input System*
typescript
// Multi-language support
recognition.lang = navigator.language || 'en-US';

// Optimized settings
recognition.continuous = false;
recognition.interimResults = true;
recognition.maxAlternatives = 3;


### *Smart Debouncing*
typescript
// Location changes debounced for efficiency
useEffect(() => {
  const timer = setTimeout(() => {
    setDebouncedLocation(location);
  }, 800);
  return () => clearTimeout(timer);
}, [location]);


### *Error Handling*
- Network failure recovery
- Invalid location fallbacks
- Voice recognition error management
- API rate limit handling

## 🌐 *Browser Compatibility*

| Feature | Chrome | Edge | Safari | Firefox |
|---------|--------|------|--------|---------|
| Voice Input | ✅ | ✅ | ✅ | ❌ |
| Weather Display | ✅ | ✅ | ✅ | ✅ |
| Chat Interface | ✅ | ✅ | ✅ | ✅ |
| HTTPS Required | ✅ | ✅ | ✅ | N/A |

## 🚀 *Deployment*

### *Vercel Deployment*
bash
# Install Vercel CLI
npm i -g vercel

# Deploy to Vercel
vercel --prod


### *Important Production Notes*
- *HTTPS Required*: Voice input only works on HTTPS in production
- *Environment Variables*: Ensure all API keys are configured
- *Supabase Functions*: Deploy edge functions before main app
- *Browser Permissions*: Users must grant microphone access

## 🔧 *Configuration*

### *Supabase Edge Function*
typescript
// fashion-assistant function
export default async function handler(req: Request) {
  const { userQuery, location, mode } = await req.json();
  
  // Weather data fetching
  const weatherResponse = await fetch(`https://api.openweathermap.org/data/2.5/weather?q=${location}&appid=${OPENWEATHER_API_KEY}&units=metric`);
  
  // Gemini AI processing
  const aiResponse = await generateContent({
    contents: [{ parts: [{ text: prompt }] }]
  });
  
  return new Response(JSON.stringify(result));
}


### *TypeScript Configuration*
- Strict type checking enabled
- Custom interfaces for Weather and Speech Recognition APIs
- Comprehensive error type definitions

## 📊 *Performance Optimizations*

- *Debounced API Calls*: Reduces unnecessary weather API requests
- *Lazy Loading*: Components loaded on demand
- *Memoized Callbacks*: Prevents unnecessary re-renders
- *Error Boundaries*: Graceful error handling
- *Code Splitting*: Optimized bundle sizes
