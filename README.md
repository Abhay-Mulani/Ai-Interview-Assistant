# AI-Powered Interview Assistant

A modern, intelligent interview platform that leverages AI to conduct, evaluate, and analyze technical interviews. Built with React, TypeScript, and Google's Gemini AI, this application provides both candidates and interviewers with a seamless interview experience.

## 🚀 Features

### For Candidates (Interviewee View)
- **Resume Upload & Parsing**: Upload resumes in PDF or DOCX format with automatic text extraction
- **AI-Generated Questions**: Dynamic question generation based on resume content and job requirements
- **Real-time Chat Interface**: Interactive conversation with AI interviewer
- **Timed Responses**: Built-in timer for each question with auto-submission
- **Progress Tracking**: Visual progress indicators throughout the interview
- **Session Persistence**: Ability to pause and resume interviews

### For Interviewers (Interviewer View)
- **Candidate Dashboard**: Overview of all interviewed candidates with search and filtering
- **Scoring System**: AI-powered evaluation with detailed scoring and feedback
- **Interview Analytics**: Comprehensive analysis of candidate responses
- **Export Functionality**: Generate reports and export candidate data
- **Real-time Monitoring**: Track ongoing interviews and candidate progress

### AI Integration
- **Google Gemini AI**: Advanced natural language processing for question generation and evaluation
- **Intelligent Scoring**: Automated assessment based on response quality, relevance, and technical accuracy
- **Contextual Follow-ups**: Dynamic question generation based on previous responses
- **Performance Analytics**: AI-driven insights into candidate strengths and areas for improvement

## 🛠️ Tech Stack

- **Frontend**: React 19, TypeScript
- **State Management**: Redux Toolkit with Redux Persist
- **UI Framework**: Ant Design (antd)
- **AI/ML**: Google Generative AI (Gemini)
- **Build Tool**: Vite
- **Styling**: CSS Modules
- **Document Processing**: Mammoth.js (DOCX), PDF.js (PDF)
- **Date Handling**: Day.js

## 📋 Prerequisites

Before running this application, make sure you have:

- **Node.js** (version 18 or higher)
- **npm** or **yarn**
- **Google Gemini AI API Key** (for AI functionality)

## ⚙️ Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd ai-powered-interview-assistant
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Environment Setup**
   Create a `.env` file in the root directory:
   ```env
   VITE_GEMINI_API_KEY=your_google_gemini_api_key_here
   ```

4. **Start the development server**
   ```bash
   npm run dev
   ```

5. **Open your browser**
   Navigate to `http://localhost:5173`

## 🏗️ Project Structure

```
src/
├── app/                    # Redux store configuration
│   ├── hooks.ts           # Typed Redux hooks
│   └── store.ts           # Store setup with persistence
├── components/            # Reusable UI components
│   ├── ChatMessages.tsx   # Chat interface component
│   ├── QuestionTimer.tsx  # Timer component for questions
│   ├── ResumeUploadCard.tsx # Resume upload interface
│   └── WelcomeBackCard.tsx # Session restoration modal
├── features/              # Feature-based modules
│   ├── candidates/        # Candidate management
│   │   ├── candidatesSlice.ts # Redux slice for candidates
│   │   ├── selectors.ts   # Redux selectors
│   │   └── thunks.ts      # Async actions
│   ├── interviewee/       # Candidate-facing interface
│   │   └── IntervieweeView.tsx
│   ├── interviewer/       # Interviewer dashboard
│   │   └── InterviewerView.tsx
│   └── ui/                # UI state management
│       └── uiSlice.ts
├── services/              # External service integrations
│   ├── gemini.ts          # Google Gemini AI service
│   └── openai.ts          # OpenAI service (alternative)
├── types/                 # TypeScript type definitions
│   └── index.ts
├── utils/                 # Utility functions
│   ├── questionBank.ts    # Question templates and generation
│   ├── resumeParser.ts    # Resume parsing utilities
│   └── scoring.ts         # Scoring algorithms
└── App.tsx               # Main application component
```

## 🔧 Configuration

### Gemini AI Setup
1. Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Generate an API key
3. Add it to your `.env` file as `VITE_GEMINI_API_KEY`

### Build Configuration
The project uses Vite with TypeScript. Configuration files:
- `vite.config.ts` - Vite configuration with path aliases
- `tsconfig.json` - TypeScript configuration
- `tsconfig.app.json` - App-specific TypeScript settings

## 🚀 Available Scripts

- **`npm run dev`** - Start development server
- **`npm run build`** - Build for production
- **`npm run preview`** - Preview production build
- **`npm run lint`** - Run ESLint

## 🔍 Key Features Explained

### Resume Processing
The application can process both PDF and DOCX files:
- **PDF**: Uses PDF.js for text extraction
- **DOCX**: Uses Mammoth.js for document parsing
- **Text Analysis**: Extracts key information like skills, experience, education

### AI Question Generation
Questions are generated based on:
- Resume content analysis
- Job role requirements
- Difficulty progression
- Previous response quality

### Scoring Algorithm
The AI evaluates responses on:
- **Technical Accuracy**: Correctness of the answer
- **Completeness**: How well the question is addressed
- **Communication**: Clarity and structure of response
- **Relevance**: Alignment with the question asked

### State Persistence
Using Redux Persist, the application maintains:
- Interview progress across browser sessions
- Candidate profiles and responses
- UI preferences and settings

## 🎯 Usage Guide

### For Candidates
1. **Start Interview**: Upload your resume to begin
2. **Answer Questions**: Respond to AI-generated questions within the time limit
3. **Review Progress**: Track your interview progress in real-time
4. **Pause/Resume**: Take breaks and continue later if needed

### For Interviewers
1. **View Dashboard**: Access the interviewer tab to see all candidates
2. **Review Responses**: Analyze candidate answers and AI-generated scores
3. **Filter & Search**: Find specific candidates using search and filter options
4. **Export Data**: Generate reports for further analysis

## 🔒 Security & Privacy

- **Local Storage**: All data is stored locally in the browser
- **API Security**: Secure communication with Google Gemini AI
- **Data Privacy**: No personal data is transmitted to external servers (except AI API)

## 🐛 Troubleshooting

### Common Issues

1. **AI API Errors**
   - Verify your Gemini API key is correct
   - Check internet connectivity
   - Ensure API quota is not exceeded

2. **Resume Upload Issues**
   - Supported formats: PDF, DOCX
   - Maximum file size: 10MB
   - Ensure file is not corrupted

3. **Performance Issues**
   - Clear browser cache
   - Restart development server
   - Check console for error messages

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [Google Gemini AI](https://ai.google.dev/) for powerful AI capabilities
- [Ant Design](https://ant.design/) for beautiful UI components
- [Redux Toolkit](https://redux-toolkit.js.org/) for state management
- [Vite](https://vitejs.dev/) for fast build tooling

## 📞 Support

For support, questions, or feature requests, please open an issue on GitHub.

---

**Built with ❤️ using React, TypeScript**