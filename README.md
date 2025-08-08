# WillCutAI - AI-Powered Animation Platform

WillCutAI is a comprehensive, multi-page web-based animation platform that enables users to generate high-quality, downloadable, and editable 2D and 3D animations compatible with Adobe After Effects (.aep, .mogrt), DaVinci Resolve (.drp), and 3D formats (GLTF/GLB, FBX, MP4).

## 🚀 Features

### Core Animation Capabilities
- **2D Animations**: Kinetic typography, logo animations, social media content in Iman Gadzhi high-energy style
- **3D Animations**: Camera motion, object animation, lighting, and physics effects
- **AI-Powered Generation**: Advanced AI models for instant animation creation
- **Live Browser Editor**: Real-time editing with Konva.js (2D) and Three.js (3D)

### Export Formats
- Adobe After Effects (.aep, .mogrt)
- DaVinci Resolve (.drp)
- 3D Formats (GLTF/GLB, FBX, MP4)

### Subscription Tiers
- **Free**: Basic subtitle generator, limited templates, watermarked exports
- **Pro ($21/month)**: Full 2D & 3D generation, watermark-free, up to 4K resolution
- **Team ($49/month)**: All Pro features + team collaboration, shared projects

## 🛠 Tech Stack

### Frontend
- **Next.js 14**: React framework with App Router
- **TypeScript**: Type-safe development
- **Tailwind CSS**: Utility-first CSS framework
- **Redux Toolkit**: State management
- **Framer Motion**: Animation library
- **Konva.js**: 2D canvas library
- **Three.js**: 3D graphics library

### Backend
- **Node.js/Express**: API server
- **PostgreSQL**: Primary database
- **Redis**: Caching and session storage
- **Stripe**: Payment processing
- **AWS S3**: File storage

### AI & Rendering
- **AnimateDiff**: AI animation generation
- **Stable Animation**: Stable diffusion for animations
- **Blender Python API**: 3D rendering integration

## 📁 Project Structure

```
willcut-ai/
├── src/
│   ├── app/                    # Next.js App Router pages
│   │   ├── layout.tsx         # Root layout
│   │   ├── page.tsx           # Landing page
│   │   ├── globals.css        # Global styles
│   │   ├── editor/            # Animation editor
│   │   ├── templates/         # Template library
│   │   ├── dashboard/         # User dashboard
│   │   ├── pricing/           # Pricing page
│   │   └── auth/              # Authentication pages
│   ├── components/            # React components
│   │   ├── ui/               # Reusable UI components
│   │   ├── layout/           # Layout components
│   │   ├── landing/          # Landing page components
│   │   ├── editor/           # Editor components
│   │   └── dashboard/        # Dashboard components
│   ├── store/                # Redux store
│   │   ├── store.ts          # Store configuration
│   │   └── slices/           # Redux slices
│   ├── lib/                  # Utility functions
│   ├── types/                # TypeScript types
│   └── hooks/                # Custom React hooks
├── public/                   # Static assets
├── api/                      # API routes
└── docs/                     # Documentation
```

## 🚀 Getting Started

### Prerequisites
- Node.js 18+ 
- npm or yarn
- PostgreSQL
- Redis
- AWS S3 account
- Stripe account

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/willcut-ai.git
   cd willcut-ai
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   ```bash
   cp .env.example .env.local
   ```
   
   Fill in the required environment variables:
   ```env
   # Database
   DATABASE_URL=postgresql://username:password@localhost:5432/willcut_ai
   
   # Redis
   REDIS_URL=redis://localhost:6379
   
   # AWS S3
   AWS_ACCESS_KEY_ID=your_access_key
   AWS_SECRET_ACCESS_KEY=your_secret_key
   AWS_REGION=us-east-1
   AWS_S3_BUCKET=willcut-ai-storage
   
   # Stripe
   STRIPE_SECRET_KEY=sk_test_...
   STRIPE_PUBLISHABLE_KEY=pk_test_...
   STRIPE_WEBHOOK_SECRET=whsec_...
   
   # JWT
   JWT_SECRET=your_jwt_secret
   
   # App
   NEXT_PUBLIC_APP_URL=http://localhost:3000
   ```

4. **Set up the database**
   ```bash
   npm run db:migrate
   npm run db:seed
   ```

5. **Start the development server**
   ```bash
   npm run dev
   ```

6. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000)

## 🎨 Animation Styles

### 2D Animations (Iman Gadzhi Style)
- Kinetic typography synced to audio
- Animated shapes and glitch transitions
- Bold colors and dynamic effects
- Parallax zooms and cinematic cuts
- SFX synchronization

### 3D Animations
- Animated 3D text and logos
- Camera paths and flythroughs
- Physics-based object motion
- Advanced lighting and shadows
- Particle effects (smoke, sparks, rain)

## 🔧 Development

### Available Scripts
```bash
npm run dev          # Start development server
npm run build        # Build for production
npm run start        # Start production server
npm run lint         # Run ESLint
npm run type-check   # Run TypeScript check
npm run test         # Run tests
```

### Code Style
- ESLint configuration for code quality
- Prettier for code formatting
- TypeScript for type safety
- Conventional commits for version control

## 🚀 Deployment

### Production Build
```bash
npm run build
npm run start
```

### Environment Setup
1. Set up PostgreSQL database
2. Configure Redis instance
3. Set up AWS S3 bucket
4. Configure Stripe webhooks
5. Set environment variables

### Recommended Hosting
- **Frontend**: Vercel, Netlify, or AWS Amplify
- **Backend**: AWS EC2, Google Cloud Run, or Railway
- **Database**: AWS RDS or Google Cloud SQL
- **Storage**: AWS S3 or Google Cloud Storage

## 📊 Performance

- **Lighthouse Score**: 95+ across all metrics
- **Core Web Vitals**: Optimized for all metrics
- **Bundle Size**: Optimized with tree shaking
- **Image Optimization**: Next.js Image component
- **Caching**: Redis and CDN caching

## 🔒 Security

- JWT authentication
- HTTPS enforcement
- CSRF protection
- Rate limiting
- Input validation
- SQL injection prevention
- XSS protection

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

- **Documentation**: [docs.willcut.ai](https://docs.willcut.ai)
- **Issues**: [GitHub Issues](https://github.com/your-username/willcut-ai/issues)
- **Discord**: [WillCutAI Community](https://discord.gg/willcut-ai)
- **Email**: support@willcut.ai

## 🙏 Acknowledgments

- Iman Gadzhi for animation style inspiration
- Adobe for After Effects integration
- Blackmagic Design for DaVinci Resolve integration
- Three.js community for 3D graphics
- Konva.js team for 2D canvas library

---

**Built with ❤️ by the WillCutAI Team**
