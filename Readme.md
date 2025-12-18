# WasteZero Frontend - React Application

This is the React frontend for the WasteZero waste management application. It has been converted from vanilla HTML/CSS/JavaScript to a modern React application while maintaining all the original functionality and design.

## Features

- **Modern React Architecture**: Built with React 18 and functional components
- **React Router**: Client-side routing for seamless navigation
- **Responsive Design**: Mobile-first design that works on all devices
- **Dark/Light Theme**: Toggle between dark and light themes with persistent storage
- **Form Handling**: React state management for all forms with validation
- **Component-Based**: Modular, reusable components for maintainability

## Pages

1. **Home** (`/`) - Landing page with features and call-to-action
2. **Get Started** (`/get-started`) - Onboarding page with sign-in and create account options
3. **Login** (`/login`) - User authentication form
4. **Profile** (`/profile`) - User profile management with sidebar navigation

## Components

- `Header` - Navigation header with theme toggle
- `Footer` - Site footer with copyright
- `Home` - Landing page component
- `GetStarted` - Onboarding component
- `Login` - Authentication component
- `Profile` - User profile management component

## Getting Started

### Prerequisites

- Node.js (version 14 or higher)
- npm or yarn

### Installation

1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm start
   ```

4. Open [http://localhost:3000](http://localhost:3000) to view it in the browser.

### Building for Production

```bash
npm run build
```

This builds the app for production to the `build` folder.

## Project Structure

```
frontend/
├── public/
│   ├── index.html
│   └── assets/
│       └── Gemini_Generated_Image_jr8ylojr8ylojr8y.png
├── src/
│   ├── components/
│   │   ├── Header.js
│   │   ├── Footer.js
│   │   ├── Home.js
│   │   ├── GetStarted.js
│   │   ├── Login.js
│   │   └── Profile.js
│   ├── App.js
│   ├── index.js
│   ├── styles.css
│   └── profile.css
├── package.json
└── README.md
```

## Key Features Implemented

### State Management
- Theme state with localStorage persistence
- Form state management with React hooks
- User authentication state
- Tab navigation state

### Routing
- React Router DOM for client-side routing
- Protected routes (can be extended)
- Navigation between all pages

### Styling
- CSS custom properties for theming
- Responsive design with mobile-first approach
- Dark/light theme support
- Component-specific styles

### Functionality
- Form validation and submission
- Password visibility toggle
- Theme switching
- User profile management
- Tab navigation
- Search functionality (UI ready)

## Backend Integration

The frontend is designed to work with the existing backend API. The login form simulates API calls and stores user data in localStorage. To integrate with the real backend:

1. Update the API endpoints in the components
2. Replace localStorage with proper authentication tokens
3. Add error handling for API responses
4. Implement proper loading states

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Contributing

1. Follow React best practices
2. Use functional components with hooks
3. Maintain the existing design system
4. Add proper error handling
5. Write clean, readable code

## License

This project is part of the WasteZero application suite.
