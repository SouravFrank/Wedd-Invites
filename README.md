# Wedd-Invites 💍

A beautiful, customizable digital wedding invitation website with RSVP management, guest tracking, and elegant designs. Built for couples who want a modern, paperless way to invite guests to their special day.

## Features

- 🎨 **Elegant Templates** - Multiple beautiful, responsive designs to match your wedding theme
- 📱 **Mobile-First** - Looks perfect on any device - phones, tablets, desktops
- ✉️ **RSVP Management** - Guests can RSVP online with meal preferences, plus-ones, and special requests
- 👥 **Guest Tracking** - Dashboard to track responses, send reminders, and manage your guest list
- 🔗 **Shareable Links** - Unique invitation links for each guest or family
- 🎵 **Multimedia Support** - Add photos, videos, music, and your love story timeline
- 📍 **Event Details** - Venue maps, accommodation info, registry links, and schedule
- 🌐 **Multi-language** - Support for multiple languages for international guests
- 🔒 **Privacy-First** - Secure, private invitations with optional password protection

## Tech Stack

- **Frontend**: React + TypeScript + Tailwind CSS
- **Backend**: Node.js + Express
- **Database**: PostgreSQL
- **Auth**: JWT-based authentication
- **Deployment**: Vercel / Netlify

## Getting Started

### Prerequisites

- Node.js 18+
- PostgreSQL 14+
- npm or yarn

### Installation

```bash
# Clone the repository
git clone https://github.com/SouravFrank/Wedd-Invites.git
cd Wedd-Invites

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env
# Edit .env with your configuration

# Set up the database
npm run db:migrate
npm run db:seed

# Start development server
npm run dev
```

## Project Structure

```
Wedd-Invites/
├── client/                 # React frontend
│   ├── src/
│   │   ├── components/    # Reusable UI components
│   │   ├── pages/         # Page components
│   │   ├── hooks/         # Custom React hooks
│   │   ├── utils/         # Utility functions
│   │   └── styles/        # Global styles & Tailwind config
│   └── public/            # Static assets
├── server/                 # Express backend
│   ├── src/
│   │   ├── routes/        # API routes
│   │   ├── controllers/   # Route controllers
│   │   ├── models/        # Database models
│   │   ├── middleware/    # Custom middleware
│   │   └── utils/         # Utility functions
│   └── prisma/            # Database schema & migrations
└── shared/                 # Shared types & utilities
```

## Deployment

### Vercel (Frontend) + Railway/Render (Backend)

1. Push to GitHub
2. Connect repository to Vercel for frontend
3. Connect repository to Railway/Render for backend
4. Configure environment variables
5. Deploy!

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
3. Push to the branch (`git push origin feature/AmazingFeature`)
4. Open a Pull Request

## License

Distributed under the MIT License. See `LICENSE` for more information.

## Contact

Sourav Frank - [@SouravFrank](https://github.com/SouravFrank)

Project Link: [https://github.com/SouravFrank/Wedd-Invites](https://github.com/SouravFrank/Wedd-Invites)

---

Made with ❤️ for couples everywhere