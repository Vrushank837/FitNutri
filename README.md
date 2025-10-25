# FitNutri - Comprehensive Fitness & Nutrition Platform

A modern web application built with React, TypeScript, and Tailwind CSS that provides AI-powered food recognition, personalized calculators, and Indian diet plans.

## Features

- 🤖 **AI Food Recognition** - Powered by OpenAI GPT-4 Vision for accurate nutritional analysis
- 📊 **Health Calculators** - BMI and TDEE calculators with personalized recommendations
- 💪 **Workout Plans** - Customized exercise routines based on goals and fitness level
- 🏥 **Injury Rehabilitation** - Specialized recovery programs for common injuries
- 🍛 **Indian Diet Plans** - Regional meal plans with authentic recipes
- 📈 **Personal Dashboard** - Track progress and achievements

## Technologies Used

- **React 18** with **TypeScript**
- **Vite** - Fast build tool and development server
- **Tailwind CSS** - Utility-first CSS framework
- **OpenAI API** - GPT-4 Vision for food recognition
- **Lucide React** - Beautiful icons

## Setup Instructions

### 1. Clone and Install
```bash
git clone <repository-url>
cd fitnutri
npm install
```

### 2. Configure OpenAI API
1. Get an API key from [OpenAI Platform](https://platform.openai.com/api-keys)
2. Create a `.env` file in the root directory:
```env
VITE_OPENAI_API_KEY=your_openai_api_key_here
```

### 3. Run Development Server
```bash
npm run dev
```

## OpenAI Integration

The application uses OpenAI's GPT-4 Vision model for accurate food recognition:

- **Real-time Analysis**: Upload food images for instant nutritional breakdown
- **Indian Cuisine Focus**: Specialized recognition for Indian dishes and ingredients
- **Detailed Insights**: Calories, macros, ingredients, and health recommendations
- **High Accuracy**: Leverages advanced computer vision and nutrition databases

### API Features:
- Food image analysis with confidence scores
- Nutritional information extraction
- Ingredient identification
- Health recommendations
- Recipe suggestions based on ingredients

## Security Note

⚠️ **Important**: The current implementation includes the API key in the frontend for demonstration purposes. In a production environment:

1. Move API calls to a secure backend server
2. Never expose API keys in client-side code
3. Implement proper authentication and rate limiting
4. Use environment variables on the server side

## Project Structure

```
src/
├── components/           # React components
│   ├── Navigation.tsx   # Main navigation
│   ├── Hero.tsx        # Landing page
│   ├── FoodRecognition.tsx  # AI food analysis
│   ├── CalculatorSection.tsx # Health calculators
│   ├── WorkoutRecommendations.tsx # Exercise plans
│   ├── RehabWorkouts.tsx # Injury rehabilitation
│   ├── IndianDietPlans.tsx # Regional diet plans
│   └── Dashboard.tsx   # User dashboard
├── services/
│   └── openai.ts       # OpenAI API integration
├── App.tsx             # Main app component
└── main.tsx           # App entry point
```

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

## Deployment

The application is deployed on Netlify and can be accessed at: [https://jyothyproject.netlify.app/]

## Future Enhancements

- User authentication and data persistence
- Integration with fitness trackers
- Meal planning and shopping lists
- Social features and community challenges
- Mobile app development
- Advanced analytics and insights

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

This project is licensed under the MIT License.
