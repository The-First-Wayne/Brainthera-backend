# AI Therapy Agent Backend

A comprehensive backend service for an AI-powered therapy application that provides empathetic therapeutic conversations, mood tracking, and activity logging. Built with Node.js, Express, TypeScript, and MongoDB.

## 🚀 Features

- **AI-Powered Therapy Sessions**: Real-time therapeutic conversations using Google's Gemini AI
- **User Authentication**: Secure JWT-based authentication system
- **Mood Tracking**: Track and analyze user emotional states over time
- **Activity Logging**: Monitor user activities and therapeutic progress
- **Session Management**: Persistent chat sessions with conversation history
- **Background Processing**: Inngest integration for async task processing
- **Security**: Helmet.js security headers and CORS protection
- **Logging**: Comprehensive logging with Winston

## 🛠️ Tech Stack

- **Runtime**: Node.js with TypeScript
- **Framework**: Express.js
- **Database**: MongoDB with Mongoose ODM
- **AI**: Google Gemini AI (Gemini 2.0 Flash)
- **Authentication**: JWT with bcryptjs
- **Background Jobs**: Inngest
- **Security**: Helmet.js, CORS
- **Logging**: Winston, Morgan
- **Development**: Nodemon, Jest

## 📋 Prerequisites

- Node.js (v16 or higher)
- MongoDB database
- Google Gemini API key
- Inngest account (for background processing)

## 🚀 Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd ai-therapy-agent-backend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Environment Setup**
   Create a `.env` file in the root directory:
   ```env
   # Server Configuration
   PORT=3001
   NODE_ENV=development
   
   # Database
   MONGODB_URI=mongodb://localhost:27017/ai-therapy-agent
   
   # JWT Secret
   JWT_SECRET=your-super-secret-jwt-key
   
   # Google Gemini AI
   GEMINI_API_KEY=your-gemini-api-key
   
   # Inngest (Optional)
   INNGEST_EVENT_KEY=your-inngest-event-key
   INNGEST_SIGNING_KEY=your-inngest-signing-key
   ```

4. **Build the project**
   ```bash
   npm run build
   ```

5. **Start the server**
   ```bash
   # Development mode
   npm run dev
   
   # Production mode
   npm start
   ```

## 📚 API Documentation

### Authentication Endpoints

#### Register User
```http
POST /auth/register
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "securepassword"
}
```

#### Login User
```http
POST /auth/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "securepassword"
}
```

### Chat Endpoints

#### Create Chat Session
```http
POST /chat/sessions
Authorization: Bearer <jwt-token>
```

#### Send Message
```http
POST /chat/sessions/:sessionId/messages
Authorization: Bearer <jwt-token>
Content-Type: application/json

{
  "message": "I've been feeling anxious lately"
}
```

#### Get Chat History
```http
GET /chat/sessions/:sessionId/history
Authorization: Bearer <jwt-token>
```

#### Get Chat Session
```http
GET /chat/sessions/:sessionId
Authorization: Bearer <jwt-token>
```

### Mood Tracking Endpoints

#### Log Mood Entry
```http
POST /api/mood
Authorization: Bearer <jwt-token>
Content-Type: application/json

{
  "mood": "anxious",
  "intensity": 7,
  "notes": "Feeling overwhelmed with work"
}
```

### Activity Endpoints

#### Log Activity
```http
POST /api/activity
Authorization: Bearer <jwt-token>
Content-Type: application/json

{
  "activity": "meditation",
  "duration": 15,
  "notes": "Morning mindfulness session"
}
```

### Health Check
```http
GET /health
```

## 🔧 Development

### Available Scripts

- `npm run dev` - Start development server with hot reload
- `npm run build` - Build TypeScript to JavaScript
- `npm start` - Start production server
- `npm test` - Run tests

### Project Structure

```
src/
├── controllers/     # Request handlers
├── middleware/      # Express middleware
├── models/         # MongoDB schemas
├── routes/         # API route definitions
├── utils/          # Utility functions
├── inngest/        # Background job functions
└── types/          # TypeScript type definitions
```

### Key Components

- **Chat System**: Real-time AI therapy conversations with session persistence
- **Mood Tracking**: Emotional state monitoring and analysis
- **Activity Logging**: Therapeutic activity tracking
- **Authentication**: Secure user management with JWT
- **Background Processing**: Async task handling with Inngest

## 🔒 Security Features

- JWT-based authentication
- Password hashing with bcryptjs
- Security headers with Helmet.js
- CORS protection
- Input validation and sanitization
- Error handling middleware

## 📊 Monitoring & Logging

- Winston logger for structured logging
- Morgan for HTTP request logging
- Error tracking and monitoring
- Performance metrics

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the ISC License.

## 🆘 Support

For support and questions:
- Create an issue in the repository
- Contact the development team

## 🔮 Future Enhancements

- Real-time notifications
- Advanced analytics dashboard
- Integration with external therapy platforms
- Multi-language support
- Voice-to-text capabilities
- Advanced AI model fine-tuning
