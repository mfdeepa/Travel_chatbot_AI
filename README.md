
# Travel Planner AI

An AI-powered Travel Planner Chatbot that recommends hotels and generates personalized travel itineraries using OpenAI GPT models, Function Calling concepts, deterministic recommendation logic, and structured data processing.

---

## Project Overview

Travel Planner AI is designed to simplify the travel planning experience by helping users:
- Discover hotels within their budget
- Generate personalized day-wise travel itineraries
- Explore destinations across cities in the Netherlands
- Interact naturally through conversational AI

The chatbot combines conversational intelligence with structured recommendation logic to deliver accurate, explainable, and user-friendly travel suggestions.

---

## Features

- AI-powered conversational chatbot
- Budget-aware hotel recommendations
- Personalized day-wise itinerary generation
- Function Calling-based workflow handling
- OpenAI Moderation API for safety checks
- Structured + conversational hybrid interaction
- Deterministic hotel ranking system
- Dataset-backed recommendations
- Clean and responsive Gradio UI

---

## Tech Stack

| Technology | Purpose |
|-----------|---------|
| Python | Core backend logic |
| OpenAI GPT Models | Conversational reasoning |
| Function Calling | Structured task execution |
| OpenAI Moderation API | Input validation & safety |
| Pandas | Data preprocessing |
| Gradio | Interactive chatbot interface |
| Google Colab | Development & execution environment |

---

## System Workflow

User → Gradio UI  
↓  
Input Validation & Safety Check  
↓  
Intent & Entity Extraction  
↓  
Hotel Recommendation Engine  
↓  
Itinerary Generator  
↓  
Deterministic Response Builder  
↓  
Chatbot Output  

---

## Dataset Processing

The hotel dataset is cleaned and normalized using:
- Missing value handling
- Price cleaning and normalization
- Rating normalization
- Numeric conversion
- City and country standardization
- Invalid data removal

---

## Recommendation Logic

Hotels are ranked based on:
- User budget
- Hotel ratings
- City-based filtering
- Deterministic scoring logic

The itinerary generator creates:
- Day-wise travel plans
- Interest-based activities
- City-aware recommendations
- Cultural and leisure suggestions

---

## Safety & Validation

The chatbot includes:
- OpenAI Moderation API checks
- Input validation
- Structured response handling
- Dataset-only recommendation constraints
- Prevention of hallucinated hotel information

---

## Challenges Faced

- Incorrect city mapping in early stages
- Currency hallucination by AI models
- Gradio version compatibility issues
- Balancing conversational flexibility with deterministic outputs

---

## Learnings

- Deterministic logic is important for numerical recommendations.
- AI safety validation should be integrated early.
- Hybrid UI improves usability.
- Structured workflows improve chatbot reliability.

---

## Future Scope

- Multi-city trip planning
- Live map integration
- Advanced budget planning
- Autonomous AI agent workflows
- Real-time travel API integration

---

## Conclusion

Travel Planner AI demonstrates how conversational AI, deterministic recommendation systems, structured workflows, and safety-focused design can be combined to build a scalable and reliable travel planning assistant.
